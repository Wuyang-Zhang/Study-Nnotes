```
EtherCAT 帧
   ↓
ESC (EtherCAT Slave Controller)
   ├─ 帧解析
   ├─ SM / DC / 状态机
   ├─ ★ DPRAM ★ 
   ↓
MCU / DSP / FPGA
   └─ 控制算法 / 执行逻辑
```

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



***

| SM                     | 拷贝方向    | 从哪里           | 到哪里           |
| ---------------------- | ----------- | ---------------- | ---------------- |
| SM2（Outputs / RxPDO） | 主站 → 从站 | ESC RxPDO buffer | 从站应用变量     |
| SM3（Inputs / TxPDO）  | 从站 → 主站 | 从站应用变量     | ESC TxPDO buffer |

| 触发方式     | 含义             |
| ------------ | ---------------- |
| **SM-Event** | 每收到一帧就拷贝 |
| **FreeRun**  | MCU 自己随便拷   |
| **DC Sync0** | 硬件定时点拷     |
| **DC Sync1** | 第二个时钟边沿   |

 **SM 不是“自动拷贝”**它是：**等一个“合法触发信号”**

| 模块              | 负责什么         |
| ----------------- | ---------------- |
| **SM**            | 数据缓冲 + 拷贝  |
| **0x1C32 / 1C33** | 选择拷贝触发源   |
| **DC**            | 提供精准时间触发 |

 **DC 从不拷贝数据**  **SM 从不产生时间**

***

## 0x1C12 & 0x1C13

```xml
<Object>
<Index>#x1C12</Index>
<Name>SyncManager 2 assignment</Name>
<Type>DT1C12</Type>
<BitSize>32</BitSize>
<Info>
<SubItem>
<Name>SubIndex 000</Name>
<Info>
<DefaultData>01</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>SubIndex 001</Name>
<Info>
<DefaultData>0016</DefaultData>
</Info>
</SubItem>
</Info>
</Object>
<Object>
<Index>#x1C13</Index>
<Name>SyncManager 3 assignment</Name>
<Type>DT1C13</Type>
<BitSize>32</BitSize>
<Info>
<SubItem>
<Name>SubIndex 000</Name>
<Info>
<DefaultData>01</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>SubIndex 001</Name>
<Info>
<DefaultData>001A</DefaultData>
</Info>
</SubItem>
</Info>
</Object>
```

0x1C12 / 0x1C13 不决定“怎么拷贝”，只决定“SM 里挂的是哪一个 PDO Mapping”

**不管周期、不管 DC、不管时钟**， 它们只是一个——**“接线板”**

① 0x1C12 —— SyncManager 2 assignment（RxPDO）

```xml
<Index>#x1C12</Index>
<Name>SyncManager 2 assignment</Name>

SubIndex 000 = 01
SubIndex 001 = 0016

```

🔹 SubIndex 000 = 01  :SM2 上 **只挂 1 个 PDO**;

🔹 SubIndex 001 = 0x0016 :0x0016 = PDO Mapping 对象 0x1600

SM2（RxPDO） ←→ 使用 0x1600 这个 PDO 映射

② 0x1C13 —— SyncManager 3 assignment（TxPDO）

```
<Index>#x1C13</Index>
<Name>SyncManager 3 assignment</Name>

SubIndex 000 = 01
SubIndex 001 = 001A

```

### 🔹 SubIndex 000 = 01

👉 SM3 上也只挂 **1 个 PDO**

### 🔹 SubIndex 001 = 0x001A

👉 **0x001A = PDO Mapping 对象 0x1A00**

SM3（TxPDO） ←→ 使用 0x1A00 这个 PDO 映射

```
主站
  ↓
SM2 (RxPDO)
  ↓
0x1600 → 0x7000 (ControlWord / TargetPosX / Z)

```

```
从站应用
  ↓
SM3 (TxPDO)
  ↓
0x1A00 → 0x6000 (StatusWord / ActualPosX / Z)
  ↓
主站

```

| 对象                | 干什么的               |
| ------------------- | ---------------------- |
| **0x1C12 / 0x1C13** | “SM 上挂哪个 PDO”      |
| **0x1C32 / 0x1C33** | “SM 什么时候拷贝”      |
| **DC / OpMode**     | “给 SM 一个时间触发源” |

***

##  0x1C32 &  0x1C32

```xml
<Object>
<Index>#x1C32</Index>
<Name>SM output parameter</Name>
<Type>DT1C32</Type>
<BitSize>488</BitSize>
<Info>
<SubItem>
<Name>SubIndex 000</Name>
<Info>
<DefaultData>20</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>Synchronization Type</Name>
<Info>
<DefaultData>0100</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>Synchronization Types supported</Name>
<Info>
<DefaultData>0780</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>Minimum Cycle Time</Name>
<Info>
<DefaultData>E0790000</DefaultData>
</Info>
```

###  0x1C32

1️⃣ SubIndex 000 = 0x20

👉 这是“对象头”，不用管

- 表示后面有多少字节/结构
- **和 OP 失败无关**

✔ 直接忽略

------

2️⃣ SubIndex 001 = **Synchronization Type = 0x0100**

这是**核心字段**。

0x0100 的真实含义是：

> **SM 同步方式 = SM-Event（基于 SM 事件）**

也就是：

- **主站一写完 RxPDO**
- **ESC 立刻触发一次 SM2 拷贝**
- **不依赖 DC 时钟**

👉 用一句工程话说：

> **“只要有 EtherCAT 帧到，我就拷一次数据”**

------

3️⃣ SubIndex 004 = Synchronization Types supported = 0x0780

这是**能力声明**，不是当前配置。

含义是：

> 这个从站 **支持多种同步方式**（包括 DC / Sync0 / Sync1）

⚠️ 关键点：

- **支持 ≠ 正在用**
- 真正用的是 **SubIndex 001**

------

4️⃣ SubIndex 005 = Minimum Cycle Time = 0xE0790000

- 这是硬件/固件给出的 **最小允许周期**
- 主站不能设得比它更快
- **不会直接导致 OP 失败**

✔ 可忽略（除非你主站设了极端周期）

从站当前工作模式是： SM-event 模式（非 DC）,SM 拷贝靠 **EtherCAT 帧事件**,**不等 Sync0 / Sync1**,**DC 不是必需条件**.

容易出现的冲突：

主站“以为”你在用 DC， 但你 XML 明确说：我用的是 SM-event

举一个**典型冲突场景**

1️⃣ 从站 XML（你现在的）

```
0x1C32.SynchronizationType = 0x0100  （SM-event）
```

2️⃣ 主站（TwinCAT / IGH）干了这件事：

- 勾选 **DC**
- 配置 **Sync0**
- 但 **没改 0x1C32**

3️⃣ 结果发生什么？

- 主站：

  > “我等 Sync0 再发 OP”

- 从站：

  > “我根本不等 Sync0，我等 SM-event”

- **SM 没触发**

- **Sync Error / OP 超时**

- ❌ 进不了 OP

SM 同步方式（0x1C32 / 1C33）， 与主站实际使用的触发源， 不一致

而不是：

- XML 写错
- PDO 写错
- 1C12 / 1C13 写错

✅ 情况 A（最稳，推荐先跑通）

- 0x1C32 = SM-event
- 主站 **不开 DC**
- 直接进 OP
   ✔ **100% 应该能进**

------

⚠️ 情况 B（要非常一致）

- 0x1C32 = DC / Sync0
- 主站 **开启 DC**
- 设置 Sync0 周期 ≠ 0
   ✔ 才能进 OP

------

❌ 情况 C（必炸）

- 0x1C32 = SM-event
- 主站强行启 DC
   ❌ **必然进不了 OP**

🔹 **XML 本身是“健康的”**
 🔹 **它明确表达：我不用 DC**
 🔹 **如果进不了 OP，80% 是主站侧“多做了 DC 的事”**

***

###  0x1C33

1️⃣ SubIndex 001 = **Synchronization Type = 0x2200**

这是**核心中的核心**。

0x2200 的真实含义是：

> **SM3（TxPDO）使用 DC 同步方式（Sync0 / Sync1 相关）**

和你前面那个 **0x1C32 = 0x0100（SM-event）** 对比一下：

| 对象                      | 同步方式     |
| ------------------------- | ------------ |
| **0x1C32（SM2 / RxPDO）** | **SM-event** |
| **0x1C33（SM3 / TxPDO）** | **DC 同步**  |

⚠️ **这就是“打架”的根源。**

------

2️⃣ SubIndex 004 = 0x0780（支持的同步类型）

这只是能力声明：

> “我这个从站 **能** 支持 SM-event / DC / Sync0 / Sync1 ……”

❗ **不代表现在用哪个**
 真正用的是 **SubIndex 001**

------

3️⃣ SubIndex 005 = Minimum Cycle Time

- 还是老样子
- **不决定 OP 成败**
- 忽略即可

------

现在把 0x1C32 + 0x1C33 放在一起看（非常关键）

当前 XML 的“真实配置状态”是：

| 方向                 | SM   | 同步方式     |
| -------------------- | ---- | ------------ |
| **RxPDO（主 → 从）** | SM2  | **SM-event** |
| **TxPDO（从 → 主）** | SM3  | **DC 同步**  |

👉 **这在规范里是“允许描述的”**
 👉 但在 **工程上是极其危险的**

------

为什么这会导致“进不了 OP”？（本质原因）

EtherCAT 状态机的一个铁律

> **进入 OP 之前：
>  RxPDO 和 TxPDO
>  都必须能“按预期方式稳定工作”**

而你现在的情况是：

------

🔴 SM2（RxPDO）

- 不等 DC
- 只要主站写数据就触发

🔴 SM3（TxPDO）

- **等 DC 触发**
- **但 DC 是否真的跑起来，取决于主站**

------

**典型失败场景（非常常见）**

场景 A（现在 80% 在这里）

1. 从站 XML：

   - SM3 = DC 同步（0x2200）

2. 主站：

   - **没真正启用 DC**
   - 或 Sync0 周期 = 0

3. 结果：

   - SM3 **永远等不到触发**

   - TxPDO **没有有效数据**

   - 从站认为：

     > “同步失败 / DC 没来”

   - ❌ **SafeOP → OP 失败**

------

**场景 B（另一种炸法）**

1. 主站启用 DC

2. 但：

   - Sync0 / Sync1 周期和从站不一致Sync0 / Sync1 的“周期”， 不要求主站和从站“数值完全一样”， 但要求：从站能在该周期下“稳定完成一次 PDO 处理”。**不是“必须数值相等”** **而是“必须能力兼容、时序自洽”**主站设的 Sync 周期
      ≥ 从站声明的 Minimum Cycle Time；

     ```
     0x1C32 / 0x1C33
     Minimum Cycle Time = 0xE0790000
     ```

     从站告诉主站： 我最快只能这么快完成一次 SM 处理 + 应用计算

     Sync0 / Sync1 是“统一敲钟”， 告诉所有从站：现在这一拍开始干活。

      weeding_arm 从站里，DC 的作用是： **硬件级的确定性时间链**

     ```
     Sync0 上升沿
        ↓
     SM2 拷贝 RxPDO
        ↓
     从站应用计算
        ↓
     SM3 拷贝 TxPDO
     
     ```

     会炸的不是“数值不同”，而是这几种情况

      情况 1：主站周期 < 从站最小周期

     主站 Sync0 = 500 µs
     从站 Minimum = 1  从站直接说：“我来不及算”

     结果：SM-Event Missed，Sync Error， SafeOP → OP 失败

     情况 2：Sync0 / Sync1 设置了，但从站没用 DC

     SM2 = SM-event

     SM3 = DC

     👉 时序链断裂
     👉 OP 不成立

     情况 3：Sync0 / Sync1 配置了，但周期 = 0

     这个是 新手最容易踩的雷

     周期 = 0

     从站等“永远不会来的时钟”

     ❌ OP 卡死

3. 结果：

   - **Sync Error**
   - ❌ OP 超时

------

这个 XML 的工程级诊断结论是：

> ❌ **0x1C32 和 0x1C33 的同步策略不一致**
>  ❌ **TxPDO 被配置成“依赖 DC”，但 DC 未必真的存在**
>  ✅ **这是“进不了 OP”的高概率直接原因**

------

修正原则

原则一句话版

> **RxPDO 和 TxPDO 的同步策略，
>  在没有 DC 的情况下，必须一致。**

------

✅ 方案 1（最稳，强烈推荐）

**全部用 SM-event**

```
0x1C32.SynchronizationType = 0x0100
0x1C33.SynchronizationType = 0x0100
```

- 主站不开 DC
- 直接跑周期任务
- ✔ 99% 能进 OP

👉 **这是调试期 / 单从站 / 功能验证的黄金配置**

------

⚠️ 方案 2（你真要用 DC）

那就 **必须三件事同时成立**：

1. `0x1C32 = DC`
2. `0x1C33 = DC`
3. 主站：
   - 启用 DC
   - Sync0 周期 ≠ 0
   - 周期 ≥ Minimum Cycle Time

否则 **必炸**

## OpMode

```xml
<Dc>
  <OpMode>
    <Name>Synchron</Name>
    <Desc>SM-Synchron</Desc>
    <AssignActivate>#x0</AssignActivate>
  </OpMode>

  <OpMode>
    <Name>DC</Name>
    <Desc>DC-Synchron</Desc>
    <AssignActivate>#x300</AssignActivate>
    <CycleTimeSync0 Factor="1">0</CycleTimeSync0>
    <CycleTimeSync1 Factor="1">0</CycleTimeSync1>
  </OpMode>
</Dc>

```

这段 **不是“当前配置”**，而是：

> **“从站能力声明 + 可选运行模式列表”**

如果 AssignActivate ≠ 0，Event 基本是 **DC 驱动**；如果 AssignActivate = 0；Event 多半只是“可选模式”；

### 1️⃣ `SM-Synchron`（AssignActivate = `0x000`）

```xml
<Name>Synchron</Name>
<Desc>SM-Synchron</Desc>
<AssignActivate>#x0</AssignActivate>
```

本从站 **支持不使用 DC 的同步方式**,即 **SM-event / SM 同步**;

和在 **0x1C32 = 0x0100（SM-event）**

### 2️⃣ `DC-Synchron`（AssignActivate = `0x300`）

```xml
<Name>DC</Name>
<Desc>DC-Synchron</Desc>
<AssignActivate>#x300</AssignActivate>
```

本从站 **具备 DC 硬件能力**,如果主站选择 DC，可以用 Sync0 / Sync1

⚠️ **注意**：

> “具备能力” ≠ “正在使用”

`CycleTimeSync0 = 0` / `CycleTimeSync1 = 0` 到底是什么意思

```xml
<CycleTimeSync0>0</CycleTimeSync0>
<CycleTimeSync1>0</CycleTimeSync1>
```

工程级解释是：

> **“从站不在 XML 里强制指定 DC 周期，
>  周期必须由主站来写。”**

也就是说：

- `0` **不是**“不开 DC”

- 而是：

  > **“我等主站告诉我用多少周期”**

只有在**同时满足这 3 个条件**时：

1. 主站选择 **DC OpMode（AssignActivate = 0x300）**
2. 主站写入 **Sync0 / Sync1 周期（≠ 0）**
3. **0x1C32 / 0x1C33 的 Synchronization Type 选择了 DC**

👉 这时 DC 才“真的跑起来”

| 模块                | 配置                    |
| ------------------- | ----------------------- |
| **Dc OpMode**       | 同时声明支持 SM 和 DC   |
| **0x1C32（RxPDO）** | `0x0100` → **SM-event** |
| **0x1C33（TxPDO）** | `0x2200` → **DC Sync0** |
| **Sync0 周期**      | `0`（主站未写）         |

> **从站一边说：
>  “RxPDO 我用 SM-event”
>  另一边说：
>  “TxPDO 我等 DC Sync0”
>
> 但 DC 的钟：
>  “现在还没敲”**

➡️ **TxPDO 永远等不到触发**
 ➡️ **SafeOP → OP 极易失败**

`<Dc>` 只是“我能不能用 DC”，
 真正“用不用 DC”，
 100% 由 0x1C32 / 0x1C33 + 主站决定。

## Application Object  0x6000 & 0x7000

```xml
<Object>
<Index>#x6000</Index>
<Name>Obj0x6000</Name>
<Type>DT6000</Type>
<BitSize>112</BitSize>
<Info>
<SubItem>
<Name>SubIndex 000</Name>
<Info>
<DefaultData>04</DefaultData>
</Info>
</SubItem>
</Info>
</Object>
<Object>
<Index>#x7000</Index>
<Name>Obj0x7000</Name>
<Type>DT7000</Type>
<BitSize>112</BitSize>
<Info>
<SubItem>
<Name>SubIndex 000</Name>
<Info>
<DefaultData>04</DefaultData>
</Info>
</SubItem>
</Info>
</Object>
```

### 0x6000

> ****
>
> **`0x6000` 是一个“应用对象（Application Object）”，
>  用来承载从站“状态/反馈类变量”，
>  本身不控制通信、不决定同步。**

它只是**被 PDO 映射来用的数据容器**。

0x6000 在 EtherCAT / CoE 里的角色

在 CoE（CANopen over EtherCAT）对象字典里，有一个约定俗成的分区习惯：

| 索引区间        | 典型含义                    |
| --------------- | --------------------------- |
| `0x1000–0x1FFF` | 通用 / 通信 / 同步对象      |
| `0x6000–0x6FFF` | **输入对象（从站 → 主站）** |
| `0x7000–0x7FFF` | **输出对象（主站 → 从站）** |

所以只看索引你就能判断：

> **`0x6000` = 从站发给主站的“输入数据”**

 `<Index>#x6000</Index>`

- 对象索引 = `0x6000`
- 是一个**自定义输入对象**

 `<Type>DT6000</Type>`

- 这不是内置类型
- 而是你前面定义的一个**结构体类型**

`0x6000` 是一个“状态 + 实际位置”的结构体

`<BitSize>112</BitSize>`

112 bit = 14 byte

| 字段       | 位宽        |
| ---------- | ----------- |
| StatusMode | 16          |
| StatusWord | 16          |
| ActualPosX | 32          |
| ActualPosZ | 32          |
| **合计**   | **112 bit** |

```
<SubItem>
  <Name>SubIndex 000</Name>
  <Info>
    <DefaultData>04</DefaultData>
  </Info>
</SubItem>
```

这是 CoE 的**固定语义**

> **SubIndex 0 = “有多少个子对象”**

`DefaultData = 04` 的意思是：

> **这个对象下面有 4 个有效 SubIndex（1–4）**

它**不是一个真实变量**，
 只是对象字典的“目录”。

```
从站应用 (MCU/DSP)
   ↓  更新
0x6000:01 StatusMode
0x6000:02 StatusWord
0x6000:03 ActualPosX
0x6000:04 ActualPosZ
   ↓
TxPDO (0x1A00)
   ↓
SM3
   ↓
EtherCAT 帧
   ↓
主站

```

**`0x6000` 只是“装数据的箱子”**

- 不决定：
  - SM-event / DC
  - OP / SafeOP
  - 同步方式
- 只负责：
  - 提供被 PDO 映射的变量

0x6000 出问题，几乎不会导致“进不了 OP”
✅ OP 问题 99% 出在：

- SM

- 同步方式

- DC / Watchdog

- 主站行为

### 0x7000

`0x7000` 是“主站 → 从站”的控制对象（Output Object）。

它只是**装控制命令的数据容器** 本身不决定 SM / DC / OP。

在 CoE / EtherCAT 里有一个非常固定的约定：

| 索引区间        | 含义                       |
| --------------- | -------------------------- |
| `0x6000–0x6FFF` | **Inputs（从站 → 主站）**  |
| `0x7000–0x7FFF` | **Outputs（主站 → 从站）** |

<Index>#x7000</Index>

就可以立刻翻译成一句话：

> **这是主站下发给从站的控制数据**

```xml
<Object>
  <Index>#x7000</Index>
  <Name>Obj0x7000</Name>
  <Type>DT7000</Type>
  <BitSize>112</BitSize>
```

1️⃣ `<Type>DT7000</Type>`

`DT7000` 是你前面定义的一个**结构体类型**，内容是：

- `SubIndex 1` → **ControlMode**（UINT）
- `SubIndex 2` → **ControlWord**（UINT）
- `SubIndex 3` → **TargetPosX**（DINT）
- `SubIndex 4` → **TargetPosZ**（DINT）

👉 一句话总结：

> **`0x7000` = 控制模式 + 控制字 + 两个目标位置**

------

2️⃣ `<BitSize>112</BitSize>`

112 bit = 14 byte
刚好对应这 4 个字段：

| 字段        | 位宽        |
| ----------- | ----------- |
| ControlMode | 16          |
| ControlWord | 16          |
| TargetPosX  | 32          |
| TargetPosZ  | 32          |
| **合计**    | **112 bit** |

------

SubIndex 000 是什么意思？

```xml
<SubItem>
  <Name>SubIndex 000</Name>
  <DefaultData>04</DefaultData>
</SubItem>
```

这和 `0x6000` 一模一样：

> **SubIndex 0 = 子对象数量**

`04` 的意思是：

> **下面有 4 个有效 SubIndex（1–4）**

⚠️ 它**不是控制命令的一部分**，
只是对象字典的“目录项”。

------

**`0x7000` 在真实系统里的数据流**

把它放回整个 EtherCAT 链路看，会非常直观：

```
主站控制算法
   ↓
0x7000:01 ControlMode
0x7000:02 ControlWord
0x7000:03 TargetPosX
0x7000:04 TargetPosZ
   ↓
RxPDO (0x1600)
   ↓
SM2
   ↓
ESC DPRAM
   ↓
从站 MCU / DSP
```

👉 **主站写 → 从站读**

------

它和 SM / DC / OP 的关系（非常重要）

1️⃣ `0x7000` **不决定**：

- SM-event / DC
- Sync0 / Sync1
- 是否能进 OP

2️⃣ 它只是被：

- **RxPDO（0x1600）映射**
- 由 **SM2** 在合适的触发点拷贝

------

和 `0x6000` 的对称关系

| 对象     | 方向        | 用途     |
| -------- | ----------- | -------- |
| `0x7000` | 主站 → 从站 | 控制命令 |
| `0x6000` | 从站 → 主站 | 状态反馈 |

这是一套**非常标准、非常“教科书级”的 EtherCAT 对象设计**。

> **只要：**
>
> - `0x7000` 被 RxPDO 正确映射
> - `0x6000` 被 TxPDO 正确映射
>
> 那么：
> **99% 的 OP 问题，和它们无关。**

> **`0x7000` 是主站下发控制量的“箱子”，
> SubIndex 0 只是说明箱子里有几件东西，
> 真正决定系统行为的，是 SM / 同步方式，而不是它。**



