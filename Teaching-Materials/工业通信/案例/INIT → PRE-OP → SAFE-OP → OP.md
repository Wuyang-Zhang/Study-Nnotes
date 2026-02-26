```
INIT  →  PRE-OP  →  SAFE-OP  →  OP
 ↑        ↑          ↑          │
 └────────┴──────────┴──────────┘（错误 / Watchdog / 复位）

```

> **INIT**：刚通电，什么都不能干
>  **PRE-OP**：能“说话”（SDO），不能“动”
>  **SAFE-OP**：能“收发 PDO”，但不能“动”
>  **OP**：既能“收发 PDO”，也能“动”

这 4 个状态，本质是对 **“谁能访问 DPRAM 的哪一块”** 的逐级开放。

------

### 1 NIT —— “刚上电，只认网线”

INIT 是什么状态？

> **EtherCAT 的“冷启动态”**

INIT 能做什么？

| 能力          | 是否允许 |
| ------------- | -------- |
| EtherCAT 通信 | 是       |
| Mailbox       | 否       |
| SDO           | 否       |
| PDO           | 否       |
| SM            | 否       |
| DC            | 否       |
| MCU 应用      | 否       |

从站里发生了什么？

- ESC 上电
- 识别 PHY / 链路
- 初始化内部寄存器
- **DPRAM 还没开放**

**这是“硬件存在态”，不是“工作态”**   **INIT = 我是谁、我连上没？**

------

### 2 PRE-OP —— “能配置，不能动”

PRE-OP 是什么？

> **配置态（Configuration State）**

PRE-OP 能做什么？

| 能力        | 是否允许       |
| ----------- | -------------- |
| Mailbox     | ✅              |
| SDO         | ✅              |
| PDO         | ❌              |
| SM2/3       | ❌              |
| DC          | 可配置但不运行 |
| 电机 / 执行 | ❌              |

DPRAM 在 PRE-OP 里的样子

```
✔ Mailbox 区开放
✘ RxPDO / TxPDO 区未激活
```

**在 PRE-OP 里通常做什么？**

- 读对象字典
- 写控制模式（0x6060）
- 设置 FreeRun / DC
- 配置 PDO Mapping
- 设限位 / 参数

 **所有 `sdo_write()`，都应该在 PRE-OP 完成**

> **PRE-OP = 你想让我怎么工作？**

------

### 3 SAFE-OP —— “数据通了，但不执行”

SAFE-OP 是什么？

> **安全准备态（Data Exchange without Action）**

**SAFE-OP 能做什么？**

| 能力     | 是否允许    |
| -------- | ----------- |
| Mailbox  | Y           |
| SDO      | !（尽量少） |
| PDO      | Y           |
| RxPDO    | Y（可接收） |
| TxPDO    | Y（可发送） |
| 电机执行 | F           |
| 输出     | 强制安全值  |

DPRAM 在 SAFE-OP 里的样子

```
✔ RxPDO BUF / ACTIVE
✔ TxPDO ACTIVE / BUF
✘ 执行逻辑被屏蔽
```

为什么要有 SAFE-OP？

因为：

> **“能收数据” ≠ “就该动”**

SAFE-OP 用来验证：

- PDO Mapping 正不正确
- 数据长度对不对
- 通信是否稳定
- Watchdog 是否触发

------

**关键的工程点**

> **SAFE-OP 能收 PDO，但 MCU 不能用它来动电机**

如果在 SAFE-OP 里看到：

- ActualPos 在变
- TargetPos 在更新
- 但执行器不动

 **这是完全正确的行为**

> **SAFE-OP = 我能听懂你说什么，但我还不敢动**

------

**在 SAFE-OP 状态下：**

- 主站写入的 RxPDO 会进入 ESC 的 PDO buffer 
- 从站 MCU 可以读取这些 RxPDO（取决于驱动设计）
- 从站 MCU 可以写 TxPDO 到 ESC buffer 
- 主站可以读取 TxPDO 
- 但驱动通常不会“执行会导致运动的输出” 

PDO 通信是通的，但执行链路被驱动应用层逻辑阻止。

从站内部实际上有三个层级：

```
主站
 │
 │ EtherCAT frame
 ▼
ESC (EtherCAT Slave Controller)
 │
 │ DPRAM
 │ ├── RxPDO buffer
 │ └── TxPDO buffer
 │
 ▼
MCU / DSP / FPGA（驱动应用层）
 │
 ▼
电机控制器
```

关键理解：

- ESC 负责 EtherCAT 通信
- MCU 负责电机控制
- ESC 和 MCU 通过 DPRAM 共享 PDO buffer

ESC 不控制电机。

MCU 才控制电机。

SAFE-OP 状态下的数据流（完整真实流程）

主站 → 从站（RxPDO）

```
master.send_processdata()
```

ESC 会：

```
收到 EtherCAT frame
↓
解析属于自己的 PDO 数据
↓
写入 RxPDO buffer
```

这一步： 永远会发生（SAFE-OP 已允许 PDO）

MCU 会：读取 RxPDO buffer

但 MCU 通常会检查：

```
if (state != OP)
{
    ignore motion commands
}
```

也就是说：RxPDO 被接收，但不用于运动。

从站 → 主站（TxPDO）

SAFE-OP 下，从站仍然可以写 TxPDO。

流程：

```
while(true)
{
    read sensors();
    update statusword;
    update position;

    write TxPDO buffer;
}
```

ESC 会：

```
从 TxPDO buffer 读取数据
↓
装入 EtherCAT frame
↓
返回主站
```

所以：主站可以读取 TxPDO

SAFE-OP 下位置会不会变化取决于电机是否真的在运动。

分两种情况：

情况 A：电机静止（最常见）

TxPDO position：

```
100000
100000
100000
100000
```

不会变化。因为：电机没动，编码器没变，MCU 写入 TxPDO 的位置没变

情况 B：电机被外力推动（手动转动）

TxPDO position：

```
100000
100020
100050
100080

```

会变化。

因为：

编码器变了
 MCU 写入 TxPDO buffer 的位置变了

SAFE-OP 不禁止“读取传感器”。SAFE-OP 只禁止“执行输出动作”。

SAFE-OP 状态下 TxPDO 的真实内容来源

TxPDO 数据来自：

```
MCU → ESC DPRAM → EtherCAT → 主站
```

MCU 完全可以更新 TxPDO。ESC 不会阻止 TxPDO 更新。ESC 只是阻止 unsafe 输出生效。

AFE-OP 下仍然允许 TxPDO，是 EtherCAT 设计的安全策略，目的：允许主站：读取状态、验证通信、检查设备、确认同步；但不允许：运动输出。

| 行为                    | SAFE-OP      |
| ----------------------- | ------------ |
| 主站写 RxPDO            | 允许         |
| ESC 写 RxPDO buffer     | 允许         |
| MCU 读取 RxPDO          | 允许         |
| MCU 使用 RxPDO 控制电机 | 通常禁止     |
| MCU 写 TxPDO            | 允许         |
| ESC 返回 TxPDO          | 允许         |
| 主站读取 TxPDO          | 允许         |
| 电机运动                | 禁止（通常） |

```
for _ in range(100):
    master.send_processdata()
    master.receive_processdata(2000)

    pos = read_position_from_txpdo()

    print(pos)

    time.sleep(0.01)
```

用手转动电机轴。

```
100000
100020
100060
100090
```

变化。证明：TxPDO 正在被 MCU 更新。ESC 正在返回。

 SAFE-OP 下 RxPDO 不 apply，关键不是 ESC 阻止，而是 MCU 逻辑阻止。典型驱动内部逻辑：

```
if (ethercat_state == OP && drive_enabled)
{
    apply_target_position();
}
else
{
    ignore_target_position();
}
```

ESC 已经完成通信任务。驱动应用层决定是否执行。

SAFE-OP 是：通信 fully active，控制 execution blocked，

PDO communication = active，Motion execution = blocked；

### 4 OP —— “真正干活的状态”

**OP 是什么？**

> **全功能运行态（Operational State）**

**OP 能做什么？**

| 能力      | 是否允许        |
| --------- | --------------- |
| Mailbox   | !（不建议频繁） |
| SDO       | !               |
| PDO       | Y               |
| DC / Sync | Y               |
| 电机执行  | Y               |
| 输出      | 按 PDO 执行     |

DPRAM 在 OP 里的样子

```
✔ RxPDO → 执行
✔ 执行结果 → TxPDO
✔ DC / SM 生效
```

OP 的工程前提条件

进入 OP 前，ESC 会检查：

- PDO 是否已经通信
- Watchdog 是否正常
- SM 状态是否 OK
- DC（若启用）是否锁定

 **任何一项不满足，都会卡在 SAFE-OP**

> **OP = 我完全信任你，现在开始实时干活**

------

### 把 4 个状态和前面学的东西对齐

| 概念    | INIT | PRE-OP | SAFE-OP  | OP   |
| ------- | ---- | ------ | -------- | ---- |
| Mailbox | ❌    | ✅      | ✅        | ⚠️    |
| SDO     | ❌    | ✅      | ⚠️        | ⚠️    |
| PDO     | ❌    | ❌      | ✅        | ✅    |
| SM0/1   | ❌    | ✅      | ✅        | ✅    |
| SM2/3   | ❌    | ❌      | ✅        | ✅    |
| DC      | ❌    | 配置   | 同步检查 | 运行 |
| 执行器  | ❌    | ❌      | ❌        | ✅    |

------

### 卡在 SAFE-OP / 掉 OP原因

常见只有这几类：

1. **PDO Mapping 错**
2. **主站周期不稳（Watchdog）**
3. **DC 没锁定**
4. **SM/Event 配置不匹配**
5. **MCU 没及时更新 TxPDO**

 **这些“错误”，都是 OP 的准入条件**

> **INIT 看硬件
> PRE-OP 看配置
> SAFE-OP 看通信
> OP 看控制**

### 状态变化 × DPRAM 区域 × SM」的工程矩阵图

**横轴 = EtherCAT 状态**
 **纵轴 = DPRAM 区域（由 SM 管理）**
 **单元格 = 该状态下“是否开放 + 用来干什么”**

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                     状态变化 × DPRAM 区域 × SM 矩阵                          │
├───────────────────┬──────────┬──────────┬──────────┬──────────┬──────────┤
│                   │   INIT   │  PRE-OP  │ SAFE-OP  │    OP    │  说明    │
├───────────────────┼──────────┼──────────┼──────────┼──────────┼──────────┤
│ SM0 Mailbox OUT   │    ✘     │    ✔     │    ✔     │   ✔(*)   │ SDO请求  │
│ (主→从)           │          │          │          │          │          │
├───────────────────┼──────────┼──────────┼──────────┼──────────┼──────────┤
│ SM1 Mailbox IN    │    ✘     │    ✔     │    ✔     │   ✔(*)   │ SDO应答  │
│ (从→主)           │          │          │          │          │          │
├───────────────────┼──────────┼──────────┼──────────┼──────────┼──────────┤
│ SM2 RxPDO BUF     │    ✘     │    ✘     │    ✔     │    ✔     │ 帧写入   │
│ (ESC 写)          │          │          │          │          │          │
├───────────────────┼──────────┼──────────┼──────────┼──────────┼──────────┤
│ SM2 RxPDO ACTIVE  │    ✘     │    ✘     │    ✔     │    ✔     │ MCU读取  │
│ (Latched)         │          │          │          │          │          │
├───────────────────┼──────────┼──────────┼──────────┼──────────┼──────────┤
│ SM3 TxPDO ACTIVE  │    ✘     │    ✘     │    ✔     │    ✔     │ MCU写入  │
│ (Latched)         │          │          │          │          │          │
├───────────────────┼──────────┼──────────┼──────────┼──────────┼──────────┤
│ SM3 TxPDO BUF     │    ✘     │    ✘     │    ✔     │    ✔     │ 帧读取   │
│ (ESC 读)          │          │          │          │          │          │
├───────────────────┼──────────┼──────────┼──────────┼──────────┼──────────┤
│ 执行逻辑 / IO     │    ✘     │    ✘     │    ✘     │    ✔     │ 真正动作 │
└───────────────────┴──────────┴──────────┴──────────┴──────────┴──────────┘

```

