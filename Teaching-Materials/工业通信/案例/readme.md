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

🔹 SubIndex 000 = 01

👉 SM3 上也只挂 **1 个 PDO**

🔹 SubIndex 001 = 0x001A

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

 TxPDO Mapping Object（从站 → 主站 的 PDO 映射表）， 它**不存数据本身**， 它只回答一个问题：我要把哪些‘输入对象’打包进一个 TxPDO？0x1A00 本质就是一张“打包清单”

```
32bit 映射项 =
  [ Index (16bit) | SubIndex (8bit) | BitLength (8bit) ]
```

- `0x6000` → 来自哪里（状态对象区）
- `:01`    → 哪个子索引
- `16/32`  → 占多少 bi

```
0x6000 (状态对象)
   ↓ 被引用
0x1A00 (TxPDO 映射表)
   ↓ 被挂载
0x1C13 (SM3 绑定哪个 TxPDO)
   ↓
SM3 (TxPDO 通道)
   ↓
DPRAM TxPDO ACTIVE / BUF
   ↓
EtherCAT 帧 → 主站
```

FSM 在 PRE-OP → SAFE-OP 时，正是顺着这条链路检查“一致性”

> **0x6000 / 0x7000 不是“PDO”，而是“应用对象区（Application Objects）”**
>
> - **0x7000**：主站 → 从站（控制/命令类对象，给执行器用）
> - **0x6000**：从站 → 主站（状态/反馈类对象，给主站看）

👉 **PDO 只是“搬运工”，
 0x6000 / 0x7000 才是“货物本身”**

| 对象      | 含义                 |
| --------- | -------------------- |
| 0x7000:01 | ControlWord          |
| 0x7000:02 | TargetPosX           |
| 0x7000:03 | TargetPosZ           |
| 0x7000:xx | 目标速度 / 模式 / 力 |

| 对象      | 含义          |
| --------- | ------------- |
| 0x6000:01 | StatusWord    |
| 0x6000:02 | ActualPosX    |
| 0x6000:03 | ActualPosZ    |
| 0x6000:xx | 错误码 / 反馈 |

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

## 打包清单 0x1600 

```xml
<Object>
<Index>#x1600</Index>
<Name>Output mapping 0</Name>
<Type>DT1600</Type>
<BitSize>144</BitSize>
<Info>
<SubItem>
<Name>SubIndex 000</Name>
<Info>
<DefaultData>04</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>SubIndex 001</Name>
<Info>
<DefaultData>10010070</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>SubIndex 002</Name>
<Info>
<DefaultData>10020070</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>SubIndex 003</Name>
<Info>
<DefaultData>20030070</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>SubIndex 004</Name>
<Info>
<DefaultData>20040070</DefaultData>
</Info>
</SubItem>
</Info>
</Object>
```

>  一共 **4 个输出对象**
>  全部来自 **0x7000（输出/控制对象区）**
>  总长度 **144 bit = 18 字节**
>  供 **SM2 (RxPDO)** 使用

------

**0x1600 是什么？**

```xml
<Object>
  <Index>#x1600</Index>
  <Name>Output mapping 0</Name>
```

- **0x1600**：RxPDO Mapping Object
- **Output mapping**：主站 → 从站
- **mapping 0**：第 1 组 RxPDO（可有 0x1601、0x1602 …）

 **这不是数据本身，而是“RxPDO 的打包规则”**

------

**`<BitSize>144</BitSize>` 是什么含义？**

```xml
<BitSize>144</BitSize>
```

> **这是整个 RxPDO 的总 bit 长度**

```
144 bit = 18 byte
```

FSM 会用这个值去校验：

- SM2.Length 是否 = 18
- DPRAM 中 RxPDO 区是否能放下

 **如果 SM2.Length ≠ 18，PRE-OP → SAFE-OP 直接失败**

------

**SubIndex 000：映射项个数（最关键但最容易忽略）**

```xml
<SubItem>
  <Name>SubIndex 000</Name>
  <DefaultData>04</DefaultData>
</SubItem>
```

含义

> **0x1600:00 = 4**
> → 下面有 **4 个映射项**

FSM 会严格检查：

- `SubIndex 000` 的值
- 是否与后面 `001~004` 的数量一致

 **写错一个，FSM 直接拒绝**

------

**SubIndex 001~004：真正的 PDO 映射项（重点）**

每一项的 `DefaultData` 都是一个 **32-bit 编码值**：

```
[Index(16bit)] [SubIndex(8bit)] [BitLength(8bit)]
```

------

**🔹 SubIndex 001**

```xml
<DefaultData>10010070</DefaultData>
```

拆解：

```
0x10010070
= Index     : 0x7000
  SubIndex  : 0x01
  BitLength : 0x10 (= 16 bit)
```

 **0x7000:01，占 16 bit**

------

🔹 SubIndex 002

```xml
<DefaultData>10020070</DefaultData>
0x10020070
= Index     : 0x7000
  SubIndex  : 0x02
  BitLength : 0x10 (= 16 bit)
```

 **0x7000:02，占 16 bit**

------

🔹 SubIndex 003

```xml
<DefaultData>20030070</DefaultData>
0x20030070
= Index     : 0x7000
  SubIndex  : 0x03
  BitLength : 0x20 (= 32 bit)
```

 **0x7000:03，占 32 bit**

------

🔹 SubIndex 004

```xml
<DefaultData>20040070</DefaultData>
0x20040070
= Index     : 0x7000
  SubIndex  : 0x04
  BitLength : 0x20 (= 32 bit)
```

 **0x7000:04，占 32 bit**

------

把 4 个映射项合起来算一遍（FSM 就是这么算的）

| 子索引    | 对象        | bit                                                          |
| --------- | ----------- | ------------------------------------------------------------ |
| 0x7000:01 | 控制字      | 16                                                           |
| 0x7000:02 | 模式/标志   | 16                                                           |
| 0x7000:03 | TargetPos X | 32                                                           |
| 0x7000:04 | TargetPos Z | 32                                                           |
| **合计**  |             | **96 bit** ❌
**这里只算出 96 bit，但 BitSize 写的是 144 bit。** |

------

这里“还缺 48 bit”这一步**非常重要**，也是 FSM 最常卡的地方。

现象

- 映射项加起来：

  ```
  16 + 16 + 32 + 32 = 96 bit
  ```

- 但 `<BitSize>`：

  ```
  144 bit
  ```

 **中间差了 48 bit（6 字节）**

只有几种可能（FSM 也是这么判断的）：

✅ 情况 1：还有映射项（但没贴出来）

- 可能还有：
  - SubIndex 005 / 006
  - 例如 3 × 16bit 预留字段

------

❌ 情况 2：ESI 写错了 BitSize（非常常见）

- 映射表是 96 bit
- 但 BitSize 写成了 144
-  **FSM 判定：DPRAM 结构不一致**
-  **PRE-OP → SAFE-OP 失败**

------

⚠️ 情况 3：厂商预留字段（padding）

有些 ESC/ESI 会：

- 在 RxPDO 末尾预留 padding
- 但 **FSM 是否接受，取决于实现**

FSM 在 PRE-OP → SAFE-OP 会做：

```
1) 读取 0x1600:00 → 4 项
2) 逐项解析 0x1600:01~04
3) 累加 bit length → 96 bit
4) 对比 <BitSize> → 144 bit
5) 对比 SM2.Length
```

如果：

```
96 != 144
```

👉 **FSM 判定：DPRAM 区域不一致
→ 卡在 PRE-OP**

> **这段 ESI 极大概率存在：BitSize 与映射项不一致的问题。**

这是 **PRE-OP → SAFE-OP 最典型的卡点之一**。

> **FSM 不看“名字对不对”FSM 只算：bit 数对不对。**

------

## Timestamp Object（时间戳对象） 0x10F8

```xml
<Object>
<Index>#x10F8</Index>
<Name>Timestamp Object</Name>
<Type>ULINT</Type>
<BitSize>64</BitSize>
<Flags>
<Access>rw</Access>
<PdoMapping>t</PdoMapping>
</Flags>
</Object>
```

**0x10F8 = Timestamp Object（时间戳对象）**

>  存的是 **ESC 的分布式时钟（DC）时间戳**
>  **64 bit（ULINT）**
>  **可以被映射进 PDO（`<PdoMapping>t</PdoMapping>`）**
>  用来做 **同步、延迟测量、对齐、调试**

**它不是控制量，也不是状态量，而是“时间基准量”。**

```xml
<Object>
  <Index>#x10F8</Index>
  <Name>Timestamp Object</Name>
```

① Index = `0x10F8`

- CiA 301 里**预定义对象**
- 专门用于 **时间戳 / DC 时间**

------

```xml
<Type>ULINT</Type>
<BitSize>64</BitSize>
```

② 类型 = ULINT（64 bit 无符号）

- 通常单位是：
  - **纳秒（ns）**
  - 或 ESC 内部时钟 tick（实现相关）
- 范围极大，用于长时间运行不溢出

------

```xml
<Flags>
  <Access>rw</Access>
  <PdoMapping>t</PdoMapping>
</Flags>
```

③ Access = rw

- **从站可以写**
- **主站可以读**
- 有些实现也允许主站写（校正/测试）

------

④ `<PdoMapping>t</PdoMapping>`（非常关键）

> **t = true**
> → 这个对象 **允许被映射进 PDO**

- 放进 **TxPDO（0x1A00）**
- 甚至放进 **RxPDO（很少见）**

------

**0x10F8 在“语义层”到底代表什么时间？**

关键点（非常重要）：

> **0x10F8 不是 MCU 的系统时间**
> **它是 ESC 的 DC 时间**

也就是：

- 来自 **ESC 内部 DC 计数器**
- 与 Sync0 / Sync1 **同源**
- 所有从站的 0x10F8：
  - 在 DC 锁定后
  - **同一时刻的值高度一致**

 **这是 EtherCAT 多轴同步的“时间锚点”**

------

### 0x10F8 和 DC / Event 的关系

> *“既然 Sync0 是内部定时器，为什么还关心主站？”*

现在可以这样理解：

- **Sync0 / Event**：
  → 决定 **什么时候 latch PDO**
- **0x10F8**：
  → 告诉你 **这个 latch 发生在“哪一个时间点”**

所以：

> **Sync0 是“节拍器”
> 0x10F8 是“当前拍数”**

------

### 0x10F8 在 PDO 中的典型用途（工程实践）

✅ 用途 1：测量主站 → 从站延迟

TxPDO 中带上：

```
[ StatusWord | ActualPos | Timestamp(0x10F8) ]
```

主站收到后：

- 对比本地时间
- 估算：
  - 通信延迟
  - 抖动
  - 丢周期

------

✅ 用途 2：验证 DC 是否真的锁定（**非常实用**）

- 同时读多个从站的 `0x10F8`
- 比较它们在同一周期的差值

如果：

- 差值 ≈ 常数（或 0）
  → **DC 同步成功**
- 差值乱跳
  → **DC 未锁定 / Event 不可靠**

------

✅ 用途 3：做“时间对齐的状态快照”

比如：

- ActualPos
- StatusWord
- Timestamp

> **“这组状态，是在 DC 的第 N 个周期采样的”**

------

### 0x10F8 放进 PDO 时，FSM 会检查什么？



TxPDO（0x1A00）

FSM 会检查：

1. `0x10F8` 是否允许 PdoMapping（✔ 允许）
2. BitSize 是否是 64 bit
3. 累加 bit length 是否：
   - 与 `<BitSize>` 匹配
   - 与 SM3.Length 匹配

⚠️ **如果你把它加进 PDO，却忘了同步修改 BitSize / SM Length：**
👉 **PRE-OP → SAFE-OP 会直接失败**

你刚才的 RxPDO（0x1600）里是：

- 0x7000（控制/目标）

**而 0x10F8 通常不会进 RxPDO**，而是：

- ✔ 进 **TxPDO（0x1A00）**

典型 TxPDO 结构会变成：

```
StatusWord      16 bit
ActualPosX      32 bit
ActualPosZ      32 bit
Timestamp(10F8) 64 bit
-----------------------
合计            144 bit
```

> **0x10F8 是 EtherCAT 系统里
> 唯一一个“跨从站一致的时间源对象”。**

它存在的意义不是“好看”，而是：

- 同步验证
- 延迟分析
- DC 调试
- 高级控制

------

##  **0x10F1（Error Settings）**

```xml
<Object>
<Index>#x10F1</Index>
<Name>Error Settings</Name>
<Type>DT10F1</Type>
<BitSize>64</BitSize>
<Info>
<SubItem>
<Name>SubIndex 000</Name>
<Info>
<DefaultData>02</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>Local Error Reaction</Name>
<Info>
<DefaultData>01000000</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>Sync Error Counter Limit</Name>
<Info>
<DefaultData>0400</DefaultData>
</Info>
</SubItem>
</Info>
</Object>
```

这段 **0x10F1（Error Settings）** 非常关键：它基本就是系统里 **“为什么会掉 SAFE-OP / OP、为什么会报同步错误”** 的**门槛配置**。

------

### 0x10F1 是什么？

> **0x10F1 = 错误处理/反应设置对象（Error Settings）**
> 用来定义从站在出现错误（尤其是同步/通信类错误）时：
>
> - **怎么反应（是否立刻停、回退、保持）**
> - **允许错多少次才算“真错误”**

它属于 **CiA 301 常见对象**，很多设备（尤其带 DC 的）都会实现。

**1) 对象头**

```xml
<Index>#x10F1</Index>
<Name>Error Settings</Name>
<Type>DT10F1</Type>
<BitSize>64</BitSize>
```

- `DT10F1`：结构体类型（说明它有多个子项）
- `BitSize=64`：这个对象整体 64bit（8字节），但内部拆成多个 SubIndex

------

**SubIndex 000：子项数量**

```xml
<SubItem>
  <Name>SubIndex 000</Name>
  <DefaultData>02</DefaultData>
</SubItem>
```

> **0x10F1:00 = 2**
> 表示下面有 **2 个有效子项**（也就是 0x10F1:01 和 0x10F1:02）。

------

**SubIndex 001：Local Error Reaction（本地错误反应策略）**

```xml
<SubItem>
  <Name>Local Error Reaction</Name>
  <DefaultData>01000000</DefaultData>
</SubItem>
```

这个字段的含义取决于厂商对 `DT10F1` 的定义（ESI 通常会在 `<DataType Name="DT10F1">` 那里把每个子项的类型写出来）。工程上可以非常确定它属于：

> **“错误发生时，从站本地如何反应”**（比如：保持输出、进入安全状态、禁能、回退状态等）

`01000000` 这类 4 字节值通常代表一个 **bit mask / 枚举配置**。

你可以怎么验证它到底对应哪种反应？

在 ESI 里找：

```xml
<DataType>
  <Name>DT10F1</Name>
  ...
</DataType>
```

里面会写：

- 子项的数据类型（USINT/U16/U32）
- 枚举值/位域说明

> 结论：**0x10F1:01 控制“出错后从站怎么处理输出/状态机”**

------

**SubIndex 002：Sync Error Counter Limit（同步错误计数上限）**

```xml
<SubItem>
  <Name>Sync Error Counter Limit</Name>
  <DefaultData>0400</DefaultData>
</SubItem>
```

这个是你这段里**最实用、最直接**的字段。

- `0400` 按常见 ESI 表达，通常是 **16-bit little-endian**
  - `0x0400` = 十进制 **1024**

> **含义（工程语义）：允许出现“同步错误”累计到某个次数后，才判定为严重错误并触发反应。**

------

**“Sync Error” 到底指什么错误？**

在 EtherCAT 里，常见的 “Sync Error” 主要来源于：

**✅ DC 同步相关（最典型）**

- Sync0/Sync1 没按预期到
- 周期偏差太大（超出容忍窗口）
- DC 锁定丢失

**✅ 过程数据时序相关（也常见）**

- PDO 没按期更新（主站抖动/卡顿）
- SM2/SM3 watchdog 触发
- 从站应用没及时处理 TxPDO

------

**它和你关心的“主站周期稳定性”有什么关系？**

> DC 都是 ESC 内部定时器了，为什么还看主站？

这段 0x10F1:02 就是答案之一：

- **主站抖动** → PDO 到达不准时
- **从站在某些模式下**会把这记为 “sync error / timing error”
- 错误累计到 `Sync Error Counter Limit` → 触发 `Local Error Reaction` → **FSM 回退（掉 OP / SAFE-OP）**

------

**这两个字段合在一起，构成了“错误触发链”**

你可以把它记成：

```
（抖动/丢周期/同步丢失）
        ↓
Sync Error Counter ++
        ↓  超过 limit (0x10F1:02)
触发 Local Error Reaction (0x10F1:01)
        ↓
FSM 可能：OP→SAFE-OP / SAFE-OP→PRE-OP / 禁能
```

- `Sync Error Counter Limit = 0x0400 (1024)`：**容忍度很高**
  → 说明厂商不希望“偶发抖动”就导致掉状态
  → 但**持续抖动/同步长期异常**仍会触发回退
- `Local Error Reaction = 0x01000000`：具体动作要看 `DT10F1` 定义，但它**一定会影响**：
  - 掉 OP 还是仅停输出
  - 是否进入 fault
  - 是否保持最后输出或置安全值

------

**0x10F1 就是“同步/通信类错误的容忍度与处罚规则”。**系统里所有“抖一下就掉 OP/SAFE-OP”的现象，很多都能从这里解释或验证。

```xml
<DataType>
<Name>DT10F1</Name>
<BitSize>64</BitSize>
<SubItem>
<SubIdx>0</SubIdx>
<Name>SubIndex 000</Name>
<Type>USINT</Type>
<BitSize>8</BitSize>
<BitOffs>0</BitOffs>
<Flags>
<Access>ro</Access>
</Flags>
</SubItem>
<SubItem>
<SubIdx>1</SubIdx>
<Name>Local Error Reaction</Name>
<Type>UDINT</Type>
<BitSize>32</BitSize>
<BitOffs>16</BitOffs>
<Flags>
<Access>ro</Access>
</Flags>
</SubItem>
<SubItem>
<SubIdx>2</SubIdx>
<Name>Sync Error Counter Limit</Name>
<Type>UINT</Type>
<BitSize>16</BitSize>
<BitOffs>48</BitOffs>
<Flags>
<Access>rw</Access>
</Flags>
</SubItem>
</DataType>
```

 **`DT10F1` 的 DataType 定义** 一出来，
**0x10F1 就完全“落地”了**

------

### DT10F1 的“真实内存布局”（最关键）

你给出的定义是：

```xml
<DataType>
  <Name>DT10F1</Name>
  <BitSize>64</BitSize>
```

也就是说：
👉 **0x10F1 整体是一个 64 bit（8 字节）的结构体**

下面每个 `SubItem` 都是这个 64bit 里的一个字段。

------

📦 位布局总览（按 bit）

```
bit  0 ──  7   : SubIndex 000 (USINT)   [8 bit]
bit  8 ── 15   : （未使用 / padding）  [8 bit]
bit 16 ── 47   : Local Error Reaction   [32 bit]
bit 48 ── 63   : Sync Error Counter Limit [16 bit]
```

用字节对齐来看更直观：

```
Byte 0 : SubIndex 000
Byte 1 : padding
Byte 2 : Local Error Reaction (LSB)
Byte 3 : Local Error Reaction
Byte 4 : Local Error Reaction
Byte 5 : Local Error Reaction (MSB)
Byte 6 : Sync Error Counter Limit (LSB)
Byte 7 : Sync Error Counter Limit (MSB)
```

👉 **这就是 ESC/FSM 实际看到的 0x10F1 内存结构**

------

逐个 SubItem 的“工程级含义”

------

1️⃣ SubIdx 0 — SubIndex 000（USINT, ro）

```xml
<SubIdx>0</SubIdx>
<Type>USINT</Type>
<BitSize>8</BitSize>
<BitOffs>0</BitOffs>
<Access>ro</Access>
```

含义

- **值 = 子项个数**
- 你前面看到的默认值是：`02`

👉 表示：

```
0x10F1:01
0x10F1:02
```

这两个子项是有效的。

📌 **FSM / ESC 用它做结构校验，不参与运行逻辑**

------

2️⃣ SubIdx 1 — Local Error Reaction（UDINT, ro）

```xml
<SubIdx>1</SubIdx>
<Type>UDINT</Type>
<BitSize>32</BitSize>
<BitOffs>16</BitOffs>
<Access>ro</Access>
```

关键点（非常重要）

- **32 bit 位域 / 枚举**
- **只读（ro）**
- 位于 `bit 16 ~ bit 47`

👉 这意味着：

> **“错误发生后，从站本地要怎么反应”
> 是由厂商固化在 ESC / 固件里的策略，而不是用户随便改的。**

你之前看到的默认值

```
DefaultData = 01000000
```

这是一个 **UDINT（32bit）**，常见含义包括（具体哪一位对应哪种反应，需要厂商文档确认）：

- 某一位：是否立即禁能输出
- 某一位：是否回退 FSM 状态
- 某一位：是否保持最后值
- 某一位：是否触发 fault

但**有一件事现在已经可以 100% 确定**：

> 🔒 **你无法通过 SDO 修改“出错后怎么反应”**
> 你只能控制：**“什么时候算错误”**

------

3️⃣ SubIdx 2 — Sync Error Counter Limit（UINT, rw）

```xml
<SubIdx>2</SubIdx>
<Type>UINT</Type>
<BitSize>16</BitSize>
<BitOffs>48</BitOffs>
<Access>rw</Access>
```

这是你能“真正调”的那一项

- **16 bit 无符号整数**
- **读写（rw）**
- 位于最高 16 bit（bit 48~63）

含义（工程语义）

> **允许出现多少次“同步/时序错误”，
> 超过这个次数，才触发 Local Error Reaction。**

你之前看到的默认值：

```
0x0400 = 1024
```

👉 意味着：

- **偶发抖动 / 短暂不同步：容忍**
- **持续抖动 / 长期同步失败：才处罚**

------

0x10F1 在 FSM 里的“真实作用链”

现在可以把逻辑完全串起来了：

```
主站抖动 / DC 同步偏差 / PDO 超时
        ↓
ESC 识别为 Sync Error
        ↓
内部 Sync Error Counter ++
        ↓
是否超过 0x10F1:02（Limit）？
        ↓
YES → 执行 0x10F1:01 定义的 Local Error Reaction
        ↓
FSM 可能回退：
OP → SAFE-OP
SAFE-OP → PRE-OP
或禁能输出
```

👉 **这就是你系统里“为什么会掉状态”的完整因果链**



✅ 你现在已经确定的三件事

1. **Local Error Reaction 是“不可配置的策略”**
   → 不要试图 SDO 改它
2. **你唯一能调的是：容忍度（0x10F1:02）**
   → 决定“抖多少才算错”
3. **FSM 是否回退，和 DC / 主站周期稳定性强相关**

------

⚙️ 工程建议

如果你现在在调试阶段：

- 可以 **适当调大 `Sync Error Counter Limit`**
- 目的是：
  - 不因偶发调试抖动就掉 OP
  - 更容易定位真正的问题源

如果你在量产 / 正式运行：

- 不要设得太大
- 否则：
  - 同步长期异常却不报警
  - 可能造成“静默失控”



> **0x10F1 =
> 「错误什么时候算数（你能调）
>
> - 出错后怎么罚（厂商定）」**

