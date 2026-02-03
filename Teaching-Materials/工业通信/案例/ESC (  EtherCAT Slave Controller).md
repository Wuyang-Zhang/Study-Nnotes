## ESC (  EtherCAT Slave Controller)

 **它是从站里专门“干 EtherCAT 这件事”的硬件核心**; **负责：帧解析、PDO 搬运、SM、DC、状态机**; **它不是 MCU，也不是 CPU，而是“EtherCAT 专用控制器”**.

EtherCAT 世界里的网卡 + DMA + 同步逻辑 + 状态机的集合体”

### EtherCAT 从站的典型结构

```
Ethernet PHY
     │
     ▼
┌─────────────────────────┐
│   ESC (EtherCAT Slave   │  ← 主角
│        Controller)      │
│ ┌───────────────┐       │
│ │  EtherCAT FSM │       │
│ │  SM (0~n)     │       │
│ │  DC (Sync0/1) │       │
│ │  DPRAM        │◄──────┼── PDO / Mailbox
│ └───────────────┘       │
└───────────┬─────────────┘
            │
            ▼
      MCU / DSP / FPGA
      （控制算法 / 驱动）

```

####  ESC 做的事

| 功能               | 说明                       |
| ------------------ | -------------------------- |
| EtherCAT 帧解析    | 实时解析 passing-by 帧     |
| PDO 数据搬运       | 帧 ⇄ DPRAM                 |
| SM（Sync Manager） | 决定 **什么时候 PDO 生效** |
| DC（分布式时钟）   | Sync0 / Sync1 事件         |
| 从站状态机         | INIT / PREOP / SAFEOP / OP |
| Mailbox 支持       | SDO / CoE / FoE            |

SM / Event / DC / SafeOP / OP全！都！在 ESC 里

ESC = EtherCAT 的“神经接口 MCU = 从站的“大脑

```
主站
 ↓ EtherCAT
ESC：把 PDO 写进 DPRAM
 ↓
MCU：从 DPRAM 读目标 → 算法 → 写回 DPRAM
 ↓
ESC：再把 TxPDO 发回主站

```

####  SM 是谁实现的？

> **SM 是 ESC 的功能模块**

- SM0 / SM1 → Mailbox
- SM2 / SM3 → PDO

**不是主站的配置，也不是 MCU 的功能**

#### Event 从哪来？

> **Event = ESC 内部的“触发信号”**

最常见的是：

- DC Sync0 / Sync1（ESC 内部定时器）

所以我们之前一直说：

> **Event ≈ DC（在工程上）**

##### DC 只解决“什么时候执行”， 但主站仍然决定“执行什么数据”

解决问题（既然 DC Sync0 / Sync1 是 ESC 内部的硬件定时器，那为什么还要关心主站发得稳不稳定？不是已经“脱钩”了吗？）

**DC 解决的是：执行时刻的确定性** **主站周期影响的是：数据是否“新鲜、完整、按期到达”**。两者作用在不同链路上，所以不是重复，而是互补。

在 DC 模式下，系统里**同时存在两条“时间链路”**：

```
时间链路 A：通信链路（主站 → ESC）
时间链路 B：执行链路（ESC → 应用层 / 电机）
```

DC 只“锁住”了 **B**， **A 仍然依赖主站调度**。

1️⃣ 执行链路（DC 控制的）

```
ESC 内部 DC
  └─ Sync0 / Sync1
        └─ 硬件中断
              └─ latch PDO
              └─ 执行控制
```

特点：

- ✔ 硬件定时
- ✔ 周期固定
- ✔ 抖动极小
- ✔ 与主站 OS 无关

👉 **这就是 DC 的核心价值**

2️⃣ 通信链路（仍由主站决定）

```
主站任务调度
   └─ send_processdata()
         └─ EtherCAT 帧
               └─ ESC 收到并写入 DPRAM
```

特点：

- ❌ 受 OS 影响
- ❌ 受调度抖动影响
- ❌ 可能早 / 晚 / 抖

**DC 并不会“魔法般”帮你把数据送进来**

**主站周期不稳，会“破坏 DC 的效果”**

情况 1：主站**稍微抖动**（还能接受）

主站发帧：   |   | |    |   |
DC Sync0：   |   |   |   |   |

- 帧在 Sync0 之前到达
- ESC buffer 里有**最新 PDO**
- Sync0 一到 → 正常 latch

👉 **DC 完全发挥作用**

情况 2：主站**明显滞后**（开始出问题）

```
主站发帧：   |     |        |
DC Sync0：   |   |   |   |   |
```

- 某个 Sync0 到来时：
  - 新 PDO **还没到**
- ESC 只能：
  - 重复使用 **上一周期的数据**

结果：

- ✔ 执行时刻准
- ❌ 执行内容“滞后一拍”

👉 **这就是为什么你会看到“抖 / 迟钝 / 不跟手”**

情况 3：主站严重不稳（最糟糕）

```
主站发帧：   |         |
DC Sync0：   |   |   |   |
```



- 连续多个 Sync0
- 数据都没更新
- ESC watchdog / SM timeout 触发

结果：

- ❌ 掉 SafeOP / OP
- ❌ 报 Sync Error
- ❌ Motion fault

DC ≠ 不需要稳定主站

**DC 保证的是： 执行 = f(时间)**

**主站周期保证的是： 执行 = f(正确的数据)**必须同时满足这两个条件。

典型工程约束：

```
主站周期 ≤ DC 周期
且抖动 < DC 周期的 10%
```

否则就会：

- 数据来不及
- 或频繁踩边界
- 系统“看似能跑，但不可靠”

***

检查主站周期是否稳定

> **为了保证：
>  在每一次 Sync0 到来之前，
>  新一帧 PDO 一定已经写进 ESC。**

工程上检查的是：

- 平均周期
- 最大抖动
- 最坏延迟（worst-case latency）

DC 不是用来“拯救不稳定主站”的， 而是用来“释放稳定主站潜力”的。

##### 值得上 DC 的前提

- RT Linux / Xenomai / TwinCAT RT
- 主站周期抖动 < 10%
- 多轴严格同步
- 插补 / 力控 / 高频环

#### 为什么“主站发帧 ≠ Event”？

因为：

- 帧到达 → ESC DMA
- Event → ESC 决定 *什么时候* 把数据给应用层

这两步在 **ESC 内部是解耦的**。

#### 常见 ESC 芯片

独立 ESC 芯片（最常见）

| 芯片    | 厂商      | 特点           |
| ------- | --------- | -------------- |
| ET1100  | Beckhoff  | 标准参考设计   |
| LAN9252 | Microchip | MCU 外挂，常见 |
| AX58100 | ASIX      | 成本低         |
| LAN9255 | Microchip | 双核 Cortex-M  |

SoC 内置 ESC（高端 / 一体化）



| SoC               | 说明              |
| ----------------- | ----------------- |
| TI AM335x         | PRU-ICSS 实现 ESC |
| Xilinx Zynq       | FPGA 逻辑         |
| STM32H7 + LAN9252 | 工业常见          |

### EtherCAT FSM（Finite State Machine）

EtherCAT FSM = 运行在 ESC 里的“从站控制状态机”

👉 决定从站**现在允许做什么、不允许做什么**
 👉 统一管理 **SM、DPRAM、DC、Mailbox、PDO、Watchdog**
 👉 **不是主站的状态机，而是从站的“门禁系统”**

```
主站(请求状态)
   ↓ AL Control
┌──────────────────────────┐
│  ESC (EtherCAT Slave)    │
│  ┌────────────────────┐ │
│  │  AL FSM  ★★★       │ │  ← EtherCAT FSM
│  └────────────────────┘ │
│     │   │   │            │
│     ▼   ▼   ▼            │
│   SM   DPRAM  DC         │
│   权限   开关   同步      │
└─────────┬────────────────┘
          ▼
       MCU / FPGA（应用）

```

- **FSM 在 ESC 内部**（硬件或硬件+微码）
- **主站只能“请求”状态**（AL Control）
- **最终是否通过，由 FSM 判定**

#### FSM 管的不是“名字”，而是**权限**

 FSM 的**权限表**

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

FSM 的本质是：**在不同状态下，给不同模块“上锁/解锁”**。

| 模块            | INIT | PRE-OP | SAFE-OP | OP   |
| --------------- | ---- | ------ | ------- | ---- |
| Mailbox (SM0/1) | ✘    | ✔      | ✔       | ✔(*) |
| PDO (SM2/3)     | ✘    | ✘      | ✔       | ✔    |
| 执行/IO         | ✘    | ✘      | ✘       | ✔    |
| DC Sync         | ✘    | 配置   | 检查    | 运行 |
| Watchdog        | ✘    | ✘      | ✔       | ✔    |

FSM = 权限仲裁器

------

#### FSM 的四个核心状态

##### 1️⃣ INIT — 硬件存在态

- 只确认：**链路/PHY/ESC 自身**
- DPRAM 未开放
- 不能配置、不能通信业务

**FSM做的事**：初始化寄存器，等待主站。

------

##### 2️⃣ PRE-OP — 配置态

- 打开 **Mailbox（SM0/1）**
- 允许 **SDO/CoE**
- **PDO 仍被禁止**

**FSM做的事**：

> 允许你“改结构”（PDO 映射、模式、DC 参数），但不让你“用数据”。

------

##### 3️⃣ SAFE-OP — 数据验证态

- 打开 **PDO 通道（SM2/3）**
- **执行被硬性屏蔽**
- Watchdog 开始工作

**FSM做的事**：

> 验证“数据能否稳定来回”，但仍不放行物理动作。

------

##### 4️⃣ OP — 运行态

- 允许 **PDO → 执行**
- DC/Sync 生效
- Watchdog 严格监控

**FSM做的事**：

> 全权放行，但**任何违规立刻回退**。

------

#### FSM 的“跳转”在检查什么

这一步**最重要**，也是你排障的抓手。

##### **PRE-OP → SAFE-OP（最常见卡点之一）**

FSM 检查：

- PDO Mapping 是否完整/合法

- SM2/3 是否配置完成

- DPRAM 区域是否一致（FSM 做的不是 看 PDO 数据对不对，看数值合不合理，FSM 真正在检查的是：我能不能把 PDO 映射成一个，确定、无歧义、可运行的 DPRAM 布局”）

  - ✅ 条件 1：PDO Mapping 能“算出确定长度”

    FSM 会做的第一件事：

    ```
    遍历 0x1600 / 0x1A00
    → 累加每个映射对象的 bit length
    → 计算 RxPDO / TxPDO 总长度
    
    ```

    必须满足：

    - 每个对象：

      - 索引合法
      - 子索引存在
      - bit length > 0

    - 总长度：

      - > 0

      - ≤ ESC 支持的 PDO 区大小

      - 字节对齐（多数 ESC 要求 8bit 对齐）

    👉 **否则：FSM 不知道 DPRAM 要切多大一块**

  - ✅ 条件 2：SM2 / SM3 的地址 + 长度 = 合法 DPRAM 区间

    FSM 会检查：

    ```
    SM2（RxPDO）：
      Start Address
      Length
    
    SM3（TxPDO）：
      Start Address
      Length
    
    ```

    必须满足：

    - 地址在 DPRAM 范围内
    - Length 与 PDO Mapping 计算值一致
    - 不越界
    - 不重叠

    📌 典型错误：

    - PDO Mapping 改了
       👉 但 SM length 还是旧的
    - 或主站/ESI 算错了地址

    👉 **这就叫：DPRAM 区域不一致**

  - ✅ 条件 3：SM 方向与 PDO 类型一致

    FSM 会核对：

    | SM   | 方向          | 应该承载 |
    | ---- | ------------- | -------- |
    | SM2  | Outputs (M→S) | RxPDO    |
    | SM3  | Inputs (S→M)  | TxPDO    |

    如果出现：

    - RxPDO 映射到了 SM3
    - 或 TxPDO 映射到了 SM2

    👉 **FSM 直接拒绝进入 SAFE-OP**

    因为：

    > **DPRAM 逻辑结构已经自相矛盾**

  - ✅ 条件 4：DPRAM 区域“连续、可被原子访问”

    这是最容易被忽略、但最“底层”的一条。

    FSM 会隐含假设：

    - RxPDO ACTIVE 是一整块连续内存
    - TxPDO ACTIVE 是一整块连续内存
    - ESC 可以一次性 latch / copy

    如果出现：

    - 奇怪的 bit-level 跨界
    - 非对齐映射
    - 中间夹杂非法对象

    👉 **ESC 无法保证 latch 的一致性**

    这在工程上就被定义为：

    > **DPRAM 区域不一致**

**失败表现**：卡在 PRE-OP。FSM 在 PRE-OP → SAFE-OP 时，其实是在问自己一句话：

> **“如果下一步我打开 SM2 / SM3，
>  我能不能在 DPRAM 里
>  确定无歧义地收发一整帧 PDO？”**

- 如果答案是 **YES** → 进入 SAFE-OP
- 如果答案是 **NO** → 卡住

###### 具体地排查

**PDO Mapping**

- RxPDO 总 bit 数？
- TxPDO 总 bit 数？

**SM2 / SM3**

- Start Address
- Length
- Direction

**是否满足**

```
SM Length == PDO Mapping Length
```

**是否对齐**

- 是否 8bit / 16bit 对齐（看 ESC 要求）

###### 必须在 SAFE-OP 之前完成

因为：

- SAFE-OP 会真的打开 SM2 / SM3
- ESC 会开始 DMA / latch
- 如果 DPRAM 布局是“歪的”
  - 就不是“不动”
  - 而是**不可预测的危险行为**

👉 **所以 FSM 宁愿卡死，也不让进 SAFE-OP**

PRE-OP 卡住，
 不是因为“数据不对”，
 而是因为：
 ESC 还没看懂你打算怎么用 DPRAM

------

##### **SAFE-OP → OP（最常见卡点）**

FSM 检查：

- RxPDO 是否按期到达
- TxPDO 是否被更新
- Watchdog 是否被喂
- DC（若启用）是否锁定

**失败表现**：

- 卡在 SAFE-OP
- 或瞬间进 OP 又掉回 SAFE-OP

------

##### **OP → SAFE-OP / PRE-OP（回退）**

触发条件：

- Watchdog 超时
- DC 同步丢失
- PDO 长度/内容异常
- 主站停止发送

**FSM动作**：

> **立即回退**（安全优先）。

------

#### FSM 与前面学的概念对齐

- **SM**：FSM 在不同状态下启/停不同 SM
- **DPRAM**：FSM 决定哪块内存“可见/可用”
- **DC/Event**：FSM 决定是否启用同步与检查
- **Mailbox**：FSM 在 PRE-OP 开放，在 OP 限制
- **PDO**：FSM 在 SAFE-OP 验证，在 OP 执行

> **FSM 是“总闸门”，其他模块都是“被管对象”**

------

#### 工程调试：该如何“读 FSM 的脸色”

##### 1️⃣ 看 AL Status / AL Control

- 主站请求了什么？
- 从站给了什么状态？

##### 2️⃣ SAFE-OP 卡住？

- 先看 **RxPDO 是否在变**
- 再看 **TxPDO 是否在更新**
- 然后看 **Watchdog**

##### 3️⃣ OP 一闪而过？

- 99% 是 **Watchdog 或 DC**
- 或 MCU 没及时写 TxPDO

> **EtherCAT 的 FSM 不是流程图，
> 而是一套“逐级解锁资源的安全策略”。**
>
> **INIT 看硬件
> PRE-OP 看配置
> SAFE-OP 看通信
> OP 看执行**

###  DPRAM  

DPRAM = Dual-Port RAM（双口 RAM）

👉 **它是 ESC 和 MCU / FPGA 之间的“共享内存桥梁”**
 👉 **一边给 ESC 用，一边给应用处理器用**
 👉 **所有 PDO / Mailbox 数据，最终都“躺”在 DPRAM 里**

**Event、FreeRun、DC、数据延迟、旧数据重复执行**——
 **90% 都发生在 DPRAM 这个位置**。

#### EtherCAT 从站内部：DPRAM 在哪？

```
EtherCAT 帧
   ↓
ESC (EtherCAT Slave Controller)
   ├─ 帧解析
   ├─ SM / DC / 状态机
   ├─ ★ DPRAM ★  ← 你问的核心
   ↓
MCU / DSP / FPGA
   └─ 控制算法 / 执行逻辑
```

设计核心：DPRAM

问题本质：

> **ESC 和 MCU 是两个“时钟域完全不同”的世界**

| 模块 | 时钟               | 特点   |
| ---- | ------------------ | ------ |
| ESC  | EtherCAT / DC 时钟 | 硬实时 |
| MCU  | CPU 时钟 / OS      | 不确定 |

必须通过一个 **安全、可并发访问的缓冲区**DPRAM。

#### 核心特性

**1️⃣ 双端口（Dual-Port）**

- **端口 A：ESC**
- **端口 B：MCU / FPGA**

两边可以：

- 同时访问
- 不互相阻塞
- 不需要锁（或极少）

👉 **这就是 EtherCAT 能这么快的原因之一**

------

**2️⃣ 硬件直连（不是普通内存）**

- DPRAM **通常就在 ESC 芯片内部**
- 或通过并行总线 / SPI 映射

它不是：

- malloc 出来的
- OS 管理的
- cache 的

👉 **是真·硬件共享内存**

**3️⃣ 所有 EtherCAT 数据都“落地”在 DPRAM**

| 数据类型   | DPRAM 中的位置    |
| ---------- | ----------------- |
| RxPDO      | 输出区（主 → 从） |
| TxPDO      | 输入区（从 → 主） |
| Mailbox    | SDO / CoE / FoE   |
| 状态寄存器 | SM / AL 状态      |

#### PDO 数据是怎么“流经 DPRAM”

**情况 A：SM = FreeRun**

```
① EtherCAT 帧到达
② ESC 解析 PDO
③ 写入 DPRAM（RxPDO 区）
④ MCU 随时可读
```

👉 **帧到 ≈ 数据可用**

**情况 B：SM = Event / DC**

```
① 帧到达 → 写入 DPRAM buffer
② 等待 Event（Sync0）
③ Event 触发 → latch 到应用可见区
④ MCU 读取

```

 **DPRAM 里有“缓冲区”和“生效区”之分**

主站发了，但执行的是旧数据新数据在 DPRAM，但还没被 latch 到“生效区”

**DPRAM ≠ FIFO**

| 对比     | FIFO | DPRAM    |
| -------- | ---- | -------- |
| 访问方式 | 顺序 | 随机     |
| 典型用途 | 串流 | 状态共享 |
| EtherCAT | ❌    | ✅        |

 **DPRAM 是“状态快照”，不是“消息队列”**

***

DC / Event 会“放大问题”

因为 DC：

- 固定了 **“什么时候从 DPRAM 取数据”**
- 但没保证 **“数据什么时候写进来”**

所以：

- 主站慢 → DPRAM 里还是旧数据
- Sync0 到 → 旧数据被再次执行

👉 **DPRAM 成了“时间错配的放大器”**

DPRAM 是 EtherCAT 从站的“真正在交换数据的地方”

***

#### “从站视角”的 DPRAM 结构总览

```
┌────────────────────────────────────────┐
│                DPRAM                   │  ← ESC & MCU 共享
│                                        │
│  ┌───────────────┐                     │
│  │  Mailbox OUT  │  ← SDO / CoE (M→S)  │
│  ├───────────────┤                     │
│  │  Mailbox IN   │  ← SDO / CoE (S→M)  │
│  ├───────────────┤                     │
│  │               │                     │
│  │   RxPDO BUF   │  ← 新帧先写这里     │
│  │ (ESC 写)      │                     │
│  ├───────────────┤                     │
│  │   ★ RxPDO     │  ← MCU 实际读取区  │
│  │   (Latched)   │                     │
│  ├───────────────┤                     │
│  │   ★ TxPDO     │  ← MCU 写这里       │
│  │   (Latched)   │                     │
│  ├───────────────┤                     │
│  │   TxPDO BUF   │  ← ESC 从这里发帧  │
│  └───────────────┘                     │
└────────────────────────────────────────┘

```

“BUF 区”和“Latched 区”是你理解 DC / Event 的分水岭

#### DPRAM 里几类区域

**功能** 

##### 1️⃣ Mailbox 区

```
Mailbox OUT  主站 → 从站（SDO 请求）
Mailbox IN   从站 → 主站（SDO 应答）

```

- 走 SM0 / SM1
- 非实时
- 不参与 DC / Event

##### 2️⃣ RxPDO 区（主站 → 从站，重点）

在 DPRAM 里，RxPDO **不是一块，而是两层**

```
RxPDO BUF     ← ESC 写（帧一到就写）
RxPDO ACTIVE  ← MCU 读（真正“生效”的数据）
```

##### 3️⃣ TxPDO 区（从站 → 主站，对称结构）

```
TxPDO ACTIVE  ← MCU 写（当前状态）
TxPDO BUF     ← ESC 读（发帧时用）
```

####  **FreeRun / Event / DC**

##### 情况一：SM = FreeRun

数据路径是 **“直通的”**

```
帧到达
 ↓
ESC 写 RxPDO BUF
 ↓（几乎同时）
RxPDO BUF == RxPDO ACTIVE
 ↓
MCU 读到最新数据
```

> **BUF 和 ACTIVE 在 FreeRun 下几乎是“同一个东西”**

所以你会觉得：

> “主站一发，从站就能读到”

✔ 完全正确

------

##### 情况二：SM = Event / DC（重点来了）

数据路径被**人为分成了两步**

```
① 帧到达
   ↓
   ESC 写 RxPDO BUF
   （注意：此时 MCU 还读不到）

② DC Sync0 / Event 到来
   ↓
   ESC 执行一次 “latch”
   RxPDO BUF  →  RxPDO ACTIVE
   ↓
   MCU 在这一刻读到新数据
```

👉 **DC 固定的，就是第 ② 步发生的时刻**

**DC 不是“从 DPRAM 里随便读数据”**

**DC 做的是： 在固定时刻，把 BUF 拷贝到 ACTIVE**

而主站的责任是：在这个时刻之前，把正确的数据写进 BUF

| 现象         | DPRAM 层解释             |
| ------------ | ------------------------ |
| 执行慢一拍   | latch 时 BUF 还是旧数据  |
| 抖动         | latch 前后主站到达不稳定 |
| 掉 SafeOP    | 多次 latch 未更新        |
| FreeRun 很稳 | BUF = ACTIVE             |

> **FreeRun：
>  BUF ≈ ACTIVE，谁快谁说了算**

> **DC / Event：
>  ACTIVE = 在 Event 那一刻
>  从 BUF 拷过来的快照**

###  Mailbox

Mailbox = EtherCAT 从站里的一条“非实时消息通道”

- 用来传 **SDO / CoE / FoE / EoE 等“配置类、管理类”数据**
- *不参与实时控制**
-  **底层依然走 DPRAM + SM0 / SM1**

“EtherCAT 的控制面（Control Plane）”而 PDO 是 **数据面（Data Plane）**

#### 从站内部整体视图

```
EtherCAT Frame
   ↓
ESC
 ├─ SM0 / SM1  ← ★ Mailbox ★
 │    │
 │    └─ DPRAM (Mailbox 区)
 │
 ├─ SM2 / SM3  ← PDO
 │    │
 │    └─ DPRAM (RxPDO / TxPDO)
 │
 └─ DC / 状态机

```

Mailbox 里**从来不放 PDO**

| 协议          | 用途                       |
| ------------- | -------------------------- |
| **SDO / CoE** | 读写对象字典（参数、模式） |
| **FoE**       | 文件传输（固件升级）       |
| **EoE**       | 以太网隧道（极少用）       |
| **SoE**       | 伺服专用（部分厂商）       |

凡是“不是每周期都要发的”，都走 Mailbox

Mailbox 和 PDO 的 **设计目标完全相反**

**PDO 的目标**

- 固定长度
- 固定周期
- 硬实时
- 丢一帧都不行

**Mailbox 的目标**

- 变长
- 有应答
- 可以慢
- 允许重试

两种需求不可能混在一起

#### Mailbox 在 DPRAM 里的结构

```
DPRAM
 ┌────────────────────┐
 │ Mailbox OUT (M→S)  │  ← 主站写
 ├────────────────────┤
 │ Mailbox IN  (S→M)  │  ← 从站写
 └────────────────────┘

```

- OUT：主站 → 从站（SDO 请求）
- IN ：从站 → 主站（SDO 应答）

👉 **一问一答，像“信箱”一样**
 这也是 Mailbox 这个名字的来源。

#### Mailbox 工作

##### Step 1：主站发 SDO 请求

```
主站
 └─ CoE/SDO
     ↓
EtherCAT 帧
     ↓
ESC → 写 Mailbox OUT
```

------

##### Step 2：从站 MCU 轮询 / 中断检测 Mailbox

```
MCU 发现 Mailbox OUT 非空
  ↓
解析 SDO 请求
```

------

##### Step 3：MCU 访问对象字典

```
读取 / 写入对象字典
```

------

##### Step 4：MCU 写 SDO 应答到 Mailbox IN

```
写 Mailbox IN
```

------

##### Step 5：ESC 把应答发回主站

```
ESC → EtherCAT 帧 → 主站
```

👉 **完整的一次“信件往返”**

#### Mailbox 和 SM 的关系

| SM      | 用途        |
| ------- | ----------- |
| **SM0** | Mailbox OUT |
| **SM1** | Mailbox IN  |
| **SM2** | RxPDO       |
| **SM3** | TxPDO       |

在 ESI 里总能看到：
 SM0/1 + SM2/3

Mailbox 完全不参与 DC / Event

- Mailbox 是非实时
- DC 是硬实时
- 二者设计目标冲突

所以：

- SM0 / SM1 **没有 DC / Event**
- 只可能是 FreeRun / Handshake

##### 非常常见、但致命的错误

❌ **在实时循环里用 SDO**

```
while True:
    slave.sdo_write(0x607A, 0, target)

```

为什么危险？

- SDO = Mailbox
- 有应答
- 阻塞
- 破坏 EtherCAT 周期
- 容易掉 SafeOP

> **Mailbox：
>  “你要我怎么工作？”**（配置、参数）

> **PDO：
>  “现在立刻这样动！”**（实时控制）