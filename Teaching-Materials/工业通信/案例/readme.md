#  ESI 整体架构总览图

```php+HTML
┌──────────────────────────────────────────────────────────────────────────────┐
│                              ESI: EtherCATInfo.xml                           │
│                                                                              │
│  [A] 身份与版本（“你是谁”）                                                   │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ <EtherCATInfo>                                                         │  │
│  │   ├─ <Vendor>  (VendorID/Name)                                          │  │
│  │   └─ <Descriptions>                                                    │  │
│  │       ├─ <Groups> (展示分类)                                            │  │
│  │       └─ <Devices>                                                     │  │
│  │           └─ <Device Physics="YY">                                      │  │
│  │               ├─ <Info>                                                 │  │
│  │               ├─ <EtherCATController> (ESC能力)                         │  │
│  │               └─ <Eeprom> (SII/EEPROM: ByteSize/ConfigData)             │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [B] 初始化与非实时通道（“能不能进OP / SDO能不能用”）                           │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ <StateMachine> (INIT→PREOP→SAFEOP→OP 超时建议)                           │  │
│  │ <Mailbox>                                                              │  │
│  │   ├─ Timeout(Request/Response)                                         │  │
│  │   └─ <CoE ...>                                                         │  │
│  │       ├─ SdoInfo=true  (可读对象字典信息)                                │  │
│  │       ├─ PdoAssign=false (不允许改 0x1C12/0x1C13 分配)                   │  │
│  │       ├─ PdoConfig=false (不允许改 0x1600/0x1A00 映射)                   │  │
│  │       ├─ CompleteAccess=true                                           │  │
│  │       └─ SegmentedSdo=true                                              │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [C] 功能模型与对象世界（“有哪些变量、类型、权限”）                            │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ <Profile>                                                              │  │
│  │   └─ Modular Device Profile (0xF000, Index distance=0x1000)             │  │
│  │ <Dictionary>                                                           │  │
│  │   ├─ <DataTypes> (DTxxxx: 结构体/数组/位偏移/对齐)                       │  │
│  │   └─ <Objects> (0x6000/0x7000 等对象：ro/rw、默认值、范围)               │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  [D] 实时通道（“PDO字节布局 + SM/FMMU 映射”）  ← 你最关心、最容易出错           │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ <Fmmu> Outputs / Inputs / MBoxState                                     │  │
│  │ <Sm> SyncManager 通道（从站内存窗口）                                   │  │
│  │   ├─ SM0 MBoxOut  start=0x1000 size=0x80 (主站→从站 邮箱)                │  │
│  │   ├─ SM1 MBoxIn   start=0x1080 size=0x80 (从站→主站 邮箱)                │  │
│  │   ├─ SM2 Outputs  start=0x1100 size=12   (主站→从站 PDO / RxPDO)         │  │
│  │   └─ SM3 Inputs   start=0x1400 size=12   (从站→主站 PDO / TxPDO)         │  │
│  │                                                                        │  │
│  │  PDO 映射（固定 Fixed=true，且 CoE 禁止改映射）                         │  │
│  │   ┌─ RxPDO 0x1600  (Sm="2")  = 12 bytes                                 │  │
│  │   │   16: ControlMode (UINT16)                                          │  │
│  │   │   16: ControlWord (UINT16)                                          │  │
│  │   │   32: TargetPosX  (DINT32)                                          │  │
│  │   │   32: TargetPosZ  (DINT32)                                          │  │
│  │   └─ TxPDO 0x1A00  (Sm="3")  = 12 bytes                                 │  │
│  │       16: StatusMode  (UINT16)                                          │  │
│  │       16: StatusWord  (UINT16)                                          │  │
│  │       32: ActualPosX  (DINT32)                                          │  │
│  │       32: ActualPosZ  (DINT32)                                          │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘


┌──────────────────────────────────────────────────────────────────────────────┐
│                             代码（pysoem）怎么接                           │
├──────────────────────────────────────────────────────────────────────────────┤
│  1) Mailbox/SDO（非实时，受 Mailbox timeout 影响）                            │
│     slave.sdo_read / sdo_write  → 走 SM0/SM1                                  │
│                                                                              │
│  2) PDO（实时，不受 Mailbox timeout 影响）                                    │
│     slave.output (12B) → SM2 Outputs → 从站                                   │
│     slave.input  (12B) ← SM3 Inputs  ← 从站                                   │
│                                                                              │
│  3) 结构体打包/解包（与你的 PDO 映射一一对应）                                │
│     CMD_FMT    = "<HHii"   # ControlMode, ControlWord, TargetPosX, TargetPosZ │
│     STATUS_FMT = "<HHii"   # StatusMode,  StatusWord,  ActualPosX, ActualPosZ │
└──────────────────────────────────────────────────────────────────────────────┘

```



# 目录结构

```xml
<EtherCATInfo
    <Vendor>
    <Descriptions>
        <Groups>
        <Devices>
            <Device Physics="YY">
            	<Info>
                    <StateMachine>
                    <Mailbox>
                    <EtherCATController>            	
            	<Profile>
                    <Dictionary>
                        <DataTypes>
                        <Objects>
                 <Fmmu>
                 <Sm>
                 <RxPdo Fixed="true" Mandatory="true" Sm="2">
                 <TxPdo Fixed="true" Mandatory="true" Sm="3">
                 <Mailbox DataLinkLayer="true">
                 <Dc>
                 <Eeprom>
             </Device>
 		</Devices>
	</Descriptions>
</EtherCATInfo>
```

## Dictionary

公司内部的“物料/参数数据库”
 记录：

- 有哪些东西
- 每个东西是什么
- 能不能改

##  PDO

实时发货的“箱子”

- 只装被选中的变量
- 顺序、大小为实时通信优化

##  SDO

通过数据库慢慢查、慢慢改

# Info

## StateMachine 

```xml
<StateMachine>
<Timeout>
<PreopTimeout>2000</PreopTimeout>
<SafeopOpTimeout>9000</SafeopOpTimeout>
<BackToInitTimeout>5000</BackToInitTimeout>
<BackToSafeopTimeout>200</BackToSafeopTimeout>
</Timeout>
</StateMachine>
```

从站在 ESI 里给主站的“状态机超时建议值”

主站在做 **INIT → PREOP → SAFEOP → OP** 切换时，每一步最多等多久；超时就当失败、报错或回退

单位通常是 **毫秒 ms**（绝大多数 ESI 都这么约定）。

| 字段                  | 什么时候用                           | 你这个值 | 含义（直白版）                                             |
| --------------------- | ------------------------------------ | -------- | ---------------------------------------------------------- |
| `PreopTimeout`        | **INIT → PREOP**（或请求进入 PREOP） | 2000     | 给 2 秒让从站完成基础初始化/邮箱就绪                       |
| `SafeopOpTimeout`     | **SAFEOP → OP**                      | 9000     | 给 9 秒让从站完成“上电使能/同步/DC/应用层准备”等，时间最长 |
| `BackToInitTimeout`   | **回 INIT**（异常或重置）            | 5000     | 给 5 秒让从站彻底回到初始态                                |
| `BackToSafeopTimeout` | **OP → SAFEOP 回退**                 | 200      | 给 200 ms 快速回到安全态（通常要求很快）                   |

**为什么 `SAFEOP→OP` 给 9 秒这么长？**

这一步往往最“重”，可能包含：

- 应用层启动（例如伺服驱动准备、内部状态清零）
- 等待外部条件满足（使能条件/回零条件/安全链路）
- 同步配置（DC 同步、SyncManager、PDO 有效）
- 某些设备会在这一步做自检或等待机械端“到位”

所以 ESI 会把这个超时设得更宽松，避免主站误判“进不了 OP”。

**关键在这两点：**

1. **ESI 里的 timeout 是“建议值”**
    pysoem / SOEM 通常有自己代码里的超时逻辑（例如循环等待状态、固定 sleep/重试次数）。
    ESI 不一定会自动改变你代码等待多久——除非你的主站代码“读取并采用”这些值。
2. 你如果经常卡在 SAFEOP（尤其你前面说的 freerun、进不了 OP）
    那 **9 秒也许根本不够/或者问题不在超时**：更常见是：

- 从站要求 **AL Control** 的某些 bit/握手
- 需要先写某些 SDO（模式、使能、PDO 映射完成）
- DC 同步/Sync0 设置不匹配（虽然 freerun 通常不要求 DC）
- 从站内部检测到故障，拒绝进 OP

**现场排查的硬核用法**

当卡 OP 时，别只看“超时”，要盯 **AL Status Code**：

- 如果是超时但 AL Status Code 是 0x0000（无错），那可能是你主站等待逻辑不对
- 如果 AL Status Code 有具体错误码，那就是从站拒绝进入 OP（原因在错误码）

## Mailbox 

```xml
<Mailbox>
<Timeout>
<RequestTimeout>100</RequestTimeout>
<ResponseTimeout>2000</ResponseTimeout>
</Timeout>
</Mailbox>
```

这是“邮箱通信（CoE / SDO / FoE / EoE）的超时建议值”， 只影响 SDO / Mailbox 类操作， 对 PDO 实时通信、对 OP 状态下的周期数据完全没影响。

| 字段              | 含义                                               | 你这个值 | 直白解释         |
| ----------------- | -------------------------------------------------- | -------- | ---------------- |
| `RequestTimeout`  | 主站发出邮箱请求后，**多久内必须成功送达从站邮箱** | 100 ms   | 发不出去就算失败 |
| `ResponseTimeout` | 从站收到请求后，**多久内必须返回响应**             | 2000 ms  | 最多等 2 秒      |

这两个超时在“什么时候”生效？

**会生效的场景（邮箱通信）**

- CoE / SDO 读写（你 `slave.sdo_read / sdo_write`）

- 读对象字典

- PDO 映射阶段（写 0x1600 / 0x1A00）PDO 映射阶段（写 `0x1600 / 0x1A00`） 是通过“邮箱通信（CoE / SDO）完成的”， 所以 一定受 `<Mailbox><Timeout>` 里的超时影响。PDO 映射 = 配置行为，不是实时数据,`0x1600` / `0x1A00` 属于 对象字典配置,配置发生在：INIT / PREOP,或 SAFEOP 之前,不是周期数据流, 配置 = SDO = Mailbox

  - ```
    INIT
      ↓
    PREOP
      ↓   ← 在这里用 SDO 写 0x1600 / 0x1A00
    SAFEOP
      ↓
    OP
    
    ```

    如果在 PREOP 写 PDO 映射时：`ResponseTimeout` 太小,或从站还没准备好邮箱,就会出现：,写 0x1600 / 0x1A00 超时,后面即使进 SAFEOP / OP，也“行为不对”,

    一个极可能会踩的坑（非常真实）

    > **PDO 映射写失败，但没注意返回值**
    >  → 主站以为映射成功
    >  → 实际 PDO 长度不对
    >  → OP 后数据错位 / 全 0 / 状态异常

- 启动时的参数配置
- FoE 文件传输
- EoE（如果有）

**不生效的场景（不走邮箱）**

- PDO 周期数据（`slave.input / slave.output`）
- OP 状态下的实时控制
- 同步循环（DC / Sync0）

**为什么 `RequestTimeout` 这么小（100 ms）？**

这是**合理的**，而且是**典型厂商值**：

- 请求是否成功送达邮箱，通常是一个**很快的动作**
- 如果 100 ms 还没送达，基本意味着：
  - 从站没进 PREOP
  - 邮箱没初始化好
  - 状态机卡住

所以这个值是“快速失败”，避免主站傻等。

**为什么 `ResponseTimeout` 给到 2000 ms？**

- SDO 响应可能慢：
  - EEPROM / Flash 操作
  - 内部参数写入
  - 对象字典遍历
- 给 2 秒是“保守但合理”的值

**⚠ 非常常见的坑**

> **“SDO 读写偶尔超时，但 PDO 通信完全正常”**

这时，十有八九就是：

- `ResponseTimeout` 太小
- 或者从站在 SAFEOP/OP 时不允许某些 SDO

**ESI 里的 mailbox timeout 不一定会自动被 pysoem 采用** 很多 pysoem 示例代码是写死超时逻辑的。如果遇到：SDO timeout / no response,而 PDO 能跑——**先别怀疑网卡/实时性**，先看：

- 从站当前状态（PREOP / SAFEOP / OP）
- 你是不是在 OP 下写了只允许 PREOP 的对象

**如何判断是不是被 Mailbox timeout 卡了？**

现象 1：

- 第一次写映射失败
- 再试一次就成功

 典型 mailbox response 慢

现象 2：

- TwinCAT 能进 OP
- pysoem 进不了 / 或数据不对

 TwinCAT 会自动拉长/重试 mailbox；pysoem 默认不一定

**PDO 映射写入的正确顺序（必须这样）**

以 `0x1600` 为例：

1) **先清空映射数量**

```
写 0x1600:00 = 0
```

2)**依次写映射条目**

```
写 0x1600:01 = mapping_entry_1
写 0x1600:02 = mapping_entry_2
...
```

3) **最后写回映射数量**

```
写 0x1600:00 = N
```

⚠ 任何一步走 SDO，**都会受 Mailbox timeout 影响**。

很多驱动 **禁止在 SAFEOP/OP 改 PDO 映射**

改映射前：

- 必须在 PREOP
- 有些甚至要求 INIT → PREOP

如果在 SAFEOP 写 `0x1600`：

- 很可能返回 timeout 或 abort code
- 表面看是“超时”，本质是“被拒绝”

## EtherCATController

```xml
<EtherCATController>
<DpramSize>61440</DpramSize>
<SmCount>8</SmCount>
<FmmuCount>8</FmmuCount>
</EtherCATController>
```

```
<IdentificationReg134>true</IdentificationReg134>
```



# Profile

```
<ProfileNo>5001</ProfileNo>
```

## Dictionary

对象字典（“我有哪些变量”）这是 CoE / 对象字典层面的描述.

Dictionary（对象字典）主要是给：从站固件 + CoE/SDO 协议用的，不是给 PDO 实时通信直接用的。

用于理解,不用于直接解析 `slave.input/output`.

第一优先级：**从站固件（Slave Firmware）**

对象字典最本质的角色是：从站内部的“变量注册表 / 参数表”.

从站固件里会有一张表，逻辑上等价于：

```
Object 0x6000:
  SubIndex 1 → StatusMode (UINT16, RO)
  SubIndex 2 → StatusWord (UINT16, RO)
  SubIndex 3 → ActualPosX (INT32, RO)

```

固件通过对象字典来决定：

- 这个变量叫什么
- 类型是什么
- 能不能读/写
- SDO 访问是否合法
- 是否允许被 PDO 映射

这是从站“自我认知”的核心数据结构

第二优先级：**SDO / CoE 协议**

当主站做这些事情时：

```
读 0x6000:03
写 0x7000:01
读 0x1C32:01

```

实际发生的是：CoE / SDO 协议在“按对象字典查表”

- Index 存不存在？
- SubIndex 合不合法？
- 权限是 RO / RW？
- 数据类型是什么？

 **如果没有对象字典，SDO 根本无从谈起。**

**第三类：工程工具 / 主站配置工具**

比如：

- TwinCAT
- EtherCAT Master Tool
- 各类配置 GUI

它们会用 Dictionary 来：

- 列出“设备有哪些参数”
- 让工程师手动读写 SDO
- 做调试、标定、诊断

 但注意：**这是“人类友好”的用途，不是实时通信必需。**

**第四类（容易误会的）：不是给 PDO 直接看的**

对象字典 **不会直接决定**：

- `slave.input` 的字节顺序
- PDO 里的 bit/byte 布局
- `struct.unpack` 的格式

原因是：**PDO 是“从对象字典里挑变量，再重新打包”的结果**

也就是说：

- Dictionary：**变量仓库**
- PDO：**实时传输包**

### DataTypes

只是类型模板，不直接等于 PDO 布局.

——**类型模板**“  .如果有人用这个类型，这些 bit 应该怎么排？”“这些变量长什么样”）

类似于： C 语言里的 `typedef struct { ... }`它本身不等于正在用的 PDO

#### DT1600  & DT1A00

##### DT1600

```xml
<DataType>
<Name>DT1600</Name>
<BitSize>144</BitSize>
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
<Name>SubIndex 001</Name>
<Type>UDINT</Type>
<Comment>Reference to 0x7000.1</Comment>
<BitSize>32</BitSize>
<BitOffs>16</BitOffs>
<Flags>
<Access>ro</Access>
</Flags>
</SubItem>
<SubItem>
<SubIdx>2</SubIdx>
<Name>SubIndex 002</Name>
<Type>UDINT</Type>
<Comment>Reference to 0x7000.2</Comment>
<BitSize>32</BitSize>
<BitOffs>48</BitOffs>
<Flags>
<Access>ro</Access>
</Flags>
</SubItem>
<SubItem>
<SubIdx>3</SubIdx>
<Name>SubIndex 003</Name>
<Type>UDINT</Type>
<Comment>Reference to 0x7000.3</Comment>
<BitSize>32</BitSize>
<BitOffs>80</BitOffs>
<Flags>
<Access>ro</Access>
</Flags>
</SubItem>
<SubItem>
<SubIdx>4</SubIdx>
<Name>SubIndex 004</Name>
<Type>UDINT</Type>
<Comment>Reference to 0x7000.4</Comment>
<BitSize>32</BitSize>
<BitOffs>112</BitOffs>
<Flags>
<Access>ro</Access>
</Flags>
</SubItem>
</DataType>
```

**PDO 映射阶段（写 `0x1600 / 0x1A00`） 是通过“邮箱通信（CoE / SDO）完成的”， 所以** **一定受 `<Mailbox><Timeout>` 里的超时影响。**

索引/引用表（reference table）

DT1600 = 一个 144 bit（18 字节）的结构体

`SubIndex 0`：一个 `USINT`（8 bit），**表示后面有几个子项**

SubIndex 1~4：四个 UDINT（每个 32 bit），每个都“引用/指向” 0x7000 的某个子索引

```
Reference to 0x7000.1
Reference to 0x7000.2
Reference to 0x7000.3
Reference to 0x7000.4
```

**这个结构里存的不是“真实数据值”，而是“指向真实数据的引用/链接信息”**（常见于从站的对象字典组织、PDO映射辅助、诊断/自描述表等）

内存布局:BitOffs 跳着走

- Sub0：`BitOffs=0`，8 bit
- Sub1：`BitOffs=16`（中间空了 8 bit）
- Sub2：`BitOffs=48`
- Sub3：`BitOffs=80`
- Sub4：`BitOffs=112`

这是**按 16-bit/32-bit 对齐**造成的 padding

| 字节范围  | 位范围   | 内容               |
| --------- | -------- | ------------------ |
| Byte0     | 0..7     | SubIndex 0 (USINT) |
| Byte1     | 8..15    | **padding/保留**   |
| Byte2-5   | 16..47   | SubIndex 1 (UDINT) |
| Byte6-9   | 48..79   | SubIndex 2 (UDINT) |
| Byte10-13 | 80..111  | SubIndex 3 (UDINT) |
| Byte14-17 | 112..143 | SubIndex 4 (UDINT) |

BitSize=144 完全对得上：8 + 8(pad) + 32*4 = 144 bit

🔹 SubIndex 0（USINT，ro）

标准用法,后面有几个子项

🔹 SubIndex 1~4（UDINT，ro）

每个是 32-bit 的“引用”。要特别谨慎：**ESI 里写 “Reference to 0x7000.x” 不等于它一定存的是“0x7000.x 的数值”**。更常见的两类含义：

A) 这是一个“对象链接/映射指针”

比如存放某种编码后的信息：Index、SubIndex、位长、偏移……
 （很多厂商会用 32bit 打包这些信息）

B) 这是一个“PDO 映射条目风格”的引用

你在 CANopen/EtherCAT 里可能见过类似 “mapping entry = Index(16) + SubIndex(8) + BitLen(8)” 的 32bit 编码形式。

##### DT1A00

```xml
<DataType>
<Name>DT1A00</Name>
<BitSize>144</BitSize>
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
<Name>SubIndex 001</Name>
<Type>UDINT</Type>
<Comment>Reference to 0x6000.1</Comment>
<BitSize>32</BitSize>
<BitOffs>16</BitOffs>
<Flags>
<Access>ro</Access>
</Flags>
</SubItem>
<SubItem>
<SubIdx>2</SubIdx>
<Name>SubIndex 002</Name>
<Type>UDINT</Type>
<Comment>Reference to 0x6000.2</Comment>
<BitSize>32</BitSize>
<BitOffs>48</BitOffs>
<Flags>
<Access>ro</Access>
</Flags>
</SubItem>
<SubItem>
<SubIdx>3</SubIdx>
<Name>SubIndex 003</Name>
<Type>UDINT</Type>
<Comment>Reference to 0x6000.3</Comment>
<BitSize>32</BitSize>
<BitOffs>80</BitOffs>
<Flags>
<Access>ro</Access>
</Flags>
</SubItem>
<SubItem>
<SubIdx>4</SubIdx>
<Name>SubIndex 004</Name>
<Type>UDINT</Type>
<Comment>Reference to 0x6000.4</Comment>
<BitSize>32</BitSize>
<BitOffs>112</BitOffs>
<Flags>
<Access>ro</Access>
</Flags>
</SubItem>
</DataType>
```

**DT1A00 是 “TxPDO 映射表（1A00）” 的数据类型定义**
 里面 4 个 `UDINT` 分别是 **PDO 映射条目**，指向 `0x6000:01~04` 的数据。

TxPDO（1A00）里要打包回传哪 4 个变量，以及每个变量占多少 bit”

在 EtherCAT（继承 CANopen 的 PDO 约定）里：

- `0x1600` **通常是 RxPDO Mapping（输出映射）**
- `0x1A00` **通常是 TxPDO Mapping（输入映射）**

- `DT1600` → reference `0x7000.x`（典型“输出对象”，写入从站）
- `DT1A00` → reference `0x6000.x`（典型“输入对象”，从站上报）

这完全符合主流从站组织方式。

内存布局（仍然是 18 字节）跟 DT1600 一样

| 字节范围  | 内容                                          |
| --------- | --------------------------------------------- |
| Byte0     | SubIndex 0（USINT）：映射条目数量（大概率=4） |
| Byte1     | padding（对齐）                               |
| Byte2-5   | Sub1（UDINT）：映射到 0x6000:01 的“条目编码”  |
| Byte6-9   | Sub2（UDINT）：映射到 0x6000:02               |
| Byte10-13 | Sub3（UDINT）：映射到 0x6000:03               |
| Byte14-17 | Sub4（UDINT）：映射到 0x6000:04               |

在 PDO Mapping 里，**每个 UDINT 映射条目几乎一定是这种 32-bit 编码：**

> **[Index(16bit)] [SubIndex(8bit)] [BitLength(8bit)]**

也就是：

- 高 16 位：对象索引（如 0x6000）
- 中 8 位：子索引（01/02/03/04）
- 低 8 位：长度（bit）

也就是类似：

- `0x6000 01 20` （如果该项长度是 0x20=32bit）
- `0x6000 02 20`
- `0x6000 03 20`
- `0x6000 04 20`

**情况 A：不动态配置 PDO**

**不一定要读 0x1A00**，因为主站一般会：

- 直接用 ESI（XML）来配置 PDO 映射

  - `slave.input` 解析 TxPDO（状态）

    `slave.output` 写 RxPDO（控制）

    不需要直接读 0x1A00

**情况 B：要自己改映射（很常见）**

- 或者启动时按对象字典写 mapping

`0x1C12` / `0x1C13`（SyncManager 分配哪个 PDO）

`0x1600` / `0x1A00`（PDO 映射有哪些条目）

并且遵循：

1. 先把 `0x1A00:00` 写 0（清空映射）
2. 写 `0x1A00:01..n` 每个映射条目（UDINT）
3. 最后把 `0x1A00:00` 写 n（生效）

但如果想写一个“自动解析器”，它就非常有用：

读 `0x1A00` → 得到映射表 → 自动按顺序解析 `slave.input.

#### DT1C00ARR & DT1C00

##### DT1C00ARR

```xml
<DataType>
<Name>DT1C00ARR</Name>
<BaseType>USINT</BaseType>
<BitSize>32</BitSize>
<ArrayInfo>
<LBound>1</LBound>
<Elements>4</Elements>
</ArrayInfo>
</DataType>
```



#####  DT1C00

```xml
<DataType>
<Name>DT1C00</Name>
<BitSize>48</BitSize>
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
<Name>Elements</Name>
<Type>DT1C00ARR</Type>
<BitSize>32</BitSize>
<BitOffs>16</BitOffs>
<Flags>
<Access>ro</Access>
</Flags>
</SubItem>
</DataType>
```



#### DT1C12ARR & DT1C12

##### DT1C12ARR

```xml
<DataType>
<Name>DT1C12ARR</Name>
<BaseType>UINT</BaseType>
<BitSize>16</BitSize>
<ArrayInfo>
<LBound>1</LBound>
<Elements>1</Elements>
</ArrayInfo>
</DataType>

```

##### DT1C12

```xml
<DataType>
<Name>DT1C12</Name>
<BitSize>32</BitSize>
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
<Name>Elements</Name>
<Type>DT1C12ARR</Type>
<BitSize>16</BitSize>
<BitOffs>16</BitOffs>
<Flags>
<Access>ro</Access>
</Flags>
</SubItem>
</DataType>
```



### Objects  对象字典层

——**信号定义**:“这个设备里，有哪些变量？类型是什么？能不能读写？”

 类似于： C 语言里的 **变量定义 / struct 成员定义**.

#### 0x1000 & 0x1001

```xml
<Object>
<Index>#x1000</Index>
<Name>Device type</Name>
<Type>UDINT</Type>
<BitSize>32</BitSize>
<Info>
<DefaultData>89130000</DefaultData>
</Info>
<Flags>
<Access>ro</Access>
</Flags>
</Object>
<Object>
<Index>#x1001</Index>
<Name>Error register</Name>
<Type>USINT</Type>
<BitSize>8</BitSize>
<Info>
<DefaultData>00</DefaultData>
</Info>
<Flags>
<Access>ro</Access>
</Flags>
</Object>
```





#### 0x1008 &0x1009 & 0x100A

```xml
<Object>
<Index>#x1008</Index>
<Name>Device name</Name>
<Type>STRING(11)</Type>
<BitSize>88</BitSize>
<Info>
<DefaultData>77656564696E675F61726D</DefaultData>
</Info>
<Flags>
<Access>ro</Access>
</Flags>
</Object>
<Object>
<Index>#x1009</Index>
<Name>Manufacturer Hardware version</Name>
<Type>STRING(11)</Type>
<BitSize>88</BitSize>
<Info>
<DefaultData>454341545F446576696365</DefaultData>
</Info>
<Flags>
<Access>ro</Access>
</Flags>
</Object>
<Object>
<Index>#x100A</Index>
<Name>Manufacturer Software version</Name>
<Type>STRING(3)</Type>
<BitSize>24</BitSize>
<Info>
<DefaultData>312E30</DefaultData>
</Info>
<Flags>
<Access>ro</Access>
</Flags>
</Object>
```



#### 0x1018

```xaml
<Object>
<Index>#x1018</Index>
<Name>Identity Object</Name>
<Type>DT1018</Type>
<BitSize>144</BitSize>
<Info>
<SubItem>
<Name>SubIndex 000</Name>
<Info>
<DefaultData>04</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>Vendor ID</Name>
<Info>
<DefaultData>4D504800</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>Product Code</Name>
<Info>
<DefaultData>01000000</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>Revision Number</Name>
<Info>
<DefaultData>01000000</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>Serial number</Name>
<Info>
<DefaultData>00000000</DefaultData>
</Info>
</SubItem>
</Info>
</Object>
```





####  **0x10F1（Error Settings）**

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

**(一)0x10F1 是什么？**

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

** DC 同步相关（最典型）**

- Sync0/Sync1 没按预期到
- 周期偏差太大（超出容忍窗口）
- DC 锁定丢失

** 过程数据时序相关（也常见）**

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

可以把它记成：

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

**（二）DT10F1 的“真实内存布局”（最关键）**

给出的定义是：

```xml
<DataType>
  <Name>DT10F1</Name>
  <BitSize>64</BitSize>
```

也就是说： **0x10F1 整体是一个 64 bit（8 字节）的结构体**

下面每个 `SubItem` 都是这个 64bit 里的一个字段。

------

 位布局总览（按 bit）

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

 **这就是 ESC/FSM 实际看到的 0x10F1 内存结构**

------

逐个 SubItem 的“工程级含义”

------

 **SubIdx 0 — SubIndex 000（USINT, ro）**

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

 表示：

```
0x10F1:01
0x10F1:02
```

这两个子项是有效的。

 **FSM / ESC 用它做结构校验，不参与运行逻辑**

------

 **SubIdx 1 — Local Error Reaction（UDINT, ro）**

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

 这意味着：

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

>  **你无法通过 SDO 修改“出错后怎么反应”**
>  你只能控制：**“什么时候算错误”**

------

 **SubIdx 2 — Sync Error Counter Limit（UINT, rw）**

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

之前看到的默认值：

```
0x0400 = 1024
```

 意味着：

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

 **这就是你系统里“为什么会掉状态”的完整因果链**



 现在已经确定的三件事

1. **Local Error Reaction 是“不可配置的策略”**
   → 不要试图 SDO 改它
2. **你唯一能调的是：容忍度（0x10F1:02）**
   → 决定“抖多少才算错”
3. **FSM 是否回退，和 DC / 主站周期稳定性强相关**

------

 工程建议

如果现在在调试阶段：

- 可以 **适当调大 `Sync Error Counter Limit`**
- 目的是：
  - 不因偶发调试抖动就掉 OP
  - 更容易定位真正的问题源

如果在量产 / 正式运行：

- 不要设得太大
- 否则：
  - 同步长期异常却不报警
  - 可能造成“静默失控”

0x10F1 =「错误什么时候算数（你能调） 出错后怎么罚（厂商定）」

#### 0x10F8  Timestamp Object

Timestamp Object （时间戳对象）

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

（一）**0x10F8 和 DC / Event 的关系**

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

**（二）0x10F8 在 PDO 中的典型用途（工程实践）**

 **用途 1：测量主站 → 从站延迟**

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

 **用途 2：验证 DC 是否真的锁定（非常实用）**

- 同时读多个从站的 `0x10F8`
- 比较它们在同一周期的差值

如果：

- 差值 ≈ 常数（或 0）
  → **DC 同步成功**
- 差值乱跳
  → **DC 未锁定 / Event 不可靠**

------

 **用途 3：做“时间对齐的状态快照”**

比如：

- ActualPos
- StatusWord
- Timestamp

> **“这组状态，是在 DC 的第 N 个周期采样的”**

------

**（三）0x10F8 放进 PDO 时，FSM 会检查什么？**



TxPDO（0x1A00）

FSM 会检查：

1. `0x10F8` 是否允许 PdoMapping（✔ 允许）
2. BitSize 是否是 64 bit
3. 累加 bit length 是否：
   - 与 `<BitSize>` 匹配
   - 与 SM3.Length 匹配

 **如果你把它加进 PDO，却忘了同步修改 BitSize / SM Length：** **PRE-OP → SAFE-OP 会直接失败**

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

#### 0x1600 & 0x1A00 打包清单 （装箱单）

##### 0x1600  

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

一共 **4 个输出对象**，全部来自 **0x7000（输出/控制对象区）**，总长度 **144 bit = 18 字节**，供 **SM2 (RxPDO)** 使用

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

**`<BitSize>144</BitSize>` 是什么含义？**

```xml
<BitSize>144</BitSize>
```

**这是整个 RxPDO 的总 bit 长度**

```
144 bit = 18 byte
```

FSM 会用这个值去校验：

- SM2.Length 是否 = 18
- DPRAM 中 RxPDO 区是否能放下

 **如果 SM2.Length ≠ 18，PRE-OP → SAFE-OP 直接失败**

SubIndex 000：映射项个数（最关键但最容易忽略）

```xml
<SubItem>
  <Name>SubIndex 000</Name>
  <DefaultData>04</DefaultData>
</SubItem>
```

含义**0x1600:00 = 4**,下面有 **4 个映射项**

FSM 会严格检查：

- `SubIndex 000` 的值
- 是否与后面 `001~004` 的数量一致

 **写错一个，FSM 直接拒绝**

**SubIndex 001~004：真正的 PDO 映射项（重点）**

每一项的 `DefaultData` 都是一个 **32-bit 编码值**：

```
[Index(16bit)] [SubIndex(8bit)] [BitLength(8bit)]
```

**🔹 SubIndex 001**

```xml
<DefaultData>10010070</DefaultData>
```

拆解：(注意是小端拆解)

```
0x10010070
= Index     : 0x7000
  SubIndex  : 0x01
  BitLength : 0x10 (= 16 bit)
```

 **0x7000:01，占 16 bit**

🔹 SubIndex 002

```xml
<DefaultData>10020070</DefaultData>
0x10020070
= Index     : 0x7000
  SubIndex  : 0x02
  BitLength : 0x10 (= 16 bit)
```

 **0x7000:02，占 16 bit**

🔹 SubIndex 003

```xml
<DefaultData>20030070</DefaultData>
0x20030070
= Index     : 0x7000
  SubIndex  : 0x03
  BitLength : 0x20 (= 32 bit)
```

 **0x7000:03，占 32 bit**

🔹 SubIndex 004

```xml
<DefaultData>20040070</DefaultData>
0x20040070
= Index     : 0x7000
  SubIndex  : 0x04
  BitLength : 0x20 (= 32 bit)
```

 **0x7000:04，占 32 bit**   把 4 个映射项合起来算一遍（FSM 就是这么算的）

| 子索引    | 对象        | bit  |
| --------- | ----------- | ---- |
| 0x7000:01 | 控制字      | 16   |
| 0x7000:02 | 模式/标志   | 16   |
| 0x7000:03 | TargetPos X | 32   |
| 0x7000:04 | TargetPos Z | 32   |

**合计**   **96 bit** 这里只算出 96 bit，但 BitSize 写的是 144 bit。这里“还缺 48 bit”这一步**非常重要**，也是 FSM 最常卡的地方。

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

 情况 1：还有映射项（但没贴出来）

- 可能还有：
  - SubIndex 005 / 006
  - 例如 3 × 16bit 预留字段

------

 情况 2：ESI 写错了 BitSize（非常常见）

- 映射表是 96 bit
- 但 BitSize 写成了 144
- **FSM 判定：DPRAM 结构不一致**
- **PRE-OP → SAFE-OP 失败**

 情况 3：厂商预留字段（padding）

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

FSM 判定：DPRAM 区域不一致→ 卡在 PRE-OP，这段 ESI 极大概率存在：BitSize 与映射项不一致的问题。

这是 **PRE-OP → SAFE-OP 最典型的卡点之一**。**FSM 不看“名字对不对”FSM 只算：bit 数对不对。**

##### 0x1A00

在从站的对象字典里，存在一个对象，编号是 0x1A00，它表示一个“TxPDO 映射对象”。这是 **CoE / 对象字典层面** 的概念。这个对象通常：有 SubIndex 0：映射条目数;有 SubIndex 1..n：每个条目是一个 32-bit 映射描述
 （Index + SubIndex + BitLen）.它描述的是：这个 PDO 映射表在对象字典里是怎么存的.这是 **“装箱单本身在数据库里的存储结构”**.

```xml
<Object>
<Index>#x1A00</Index>
<Name>Input mapping 0</Name>
<Type>DT1A00</Type>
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
<DefaultData>10010060</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>SubIndex 002</Name>
<Info>
<DefaultData>10020060</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>SubIndex 003</Name>
<Info>
<DefaultData>20030060</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>SubIndex 004</Name>
<Info>
<DefaultData>20040060</DefaultData>
</Info>
</SubItem>
</Info>
</Object>
```





#### 0x1C00

```xml
<Object>
<Index>#x1C00</Index>
<Name>Sync manager type</Name>
<Type>DT1C00</Type>
<BitSize>48</BitSize>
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
<DefaultData>01</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>SubIndex 002</Name>
<Info>
<DefaultData>02</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>SubIndex 003</Name>
<Info>
<DefaultData>03</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>SubIndex 004</Name>
<Info>
<DefaultData>04</DefaultData>
</Info>
</SubItem>
</Info>
</Object>
```

0x1C00 和 0x1A00/TxPDO关系是：**上层索引关系，而不是字节布局的直接描述**;`0x1C00` 本身**不会**直接决定 `slave.input` 的 12 字节怎么排列,它只是“这个从站的 SM 结构与用途描述”.

- `0x1C00`：告诉你 **有哪些 SM**，以及它们的类型/用途
- `0x1C12 / 0x1C13`：告诉你 **每个 SM 实际挂了哪些 PDO（Assign）**
- `0x1600 / 0x1A00` 等：才是 **具体 PDO 的映射内容（哪些 Entry，BitLen）**

`0x1C00` 在 EtherCAT（尤其是 CoE 对象字典）里通常是：Sync Manager Type（同步管理器类型）

```xml
<Index>#x1C00</Index>
<Name>Sync manager type</Name>

```

它的作用是告诉主站：

- 这个从站有哪几个 SyncManager（SM）
- 每个 SM “大概”负责什么方向/用途

典型上：

- SM0：Mailbox out（主站→从站 邮箱）
- SM1：Mailbox in（从站→主站 邮箱）
- SM2：Process data out（主站→从站 PDO 输出）
- SM3：Process data in（从站→主站 PDO 输入）

DefaultData 在表达什么?

| SubIndex | 默认值 | 含义（通常）      |
| -------- | ------ | ----------------- |
| 0        | 04     | “下面有 4 个条目” |
| 1        | 01     | SM1 类型=1        |
| 2        | 02     | SM2 类型=2        |
| 3        | 03     | SM3 类型=3        |
| 4        | 04     | SM4 类型=4        |

这里的“类型值 1/2/3/4”具体含义要看厂家/ESI定义，但大体就是**为每个 SM 标注用途类型**。

#### 0x1C12 & 0x1C13   SM Assign ——**PDO 挂载关系**

哪辆车拉这张装箱单,

SM2 用哪些 RxPDO？SM3 用哪些 TxPDO？这批打包好的数据，从哪个 DMA 口走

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

SM3 上也只挂 **1 个 PDO**

🔹 SubIndex 001 = 0x001A

 **0x001A = PDO Mapping 对象 0x1A00**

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

 **PDO 只是“搬运工”，0x6000 / 0x7000 才是“货物本身”**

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

####  0x1C32 &  0x1C33

 **控制“传输方式”**

这辆车怎么跑（自由跑 / 跟红绿灯 / 跟全局时钟）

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

#####  0x1C32

1)SubIndex 000 = 0x20

 这是“对象头”，不用管,表示后面有多少字节/结构,和 OP 失败无关, 直接忽略.

2)SubIndex 001 = **Synchronization Type = 0x0100**

这是**核心字段**。0x0100 的真实含义是：**SM 同步方式 = SM-Event（基于 SM 事件）**

也就是：

- **主站一写完 RxPDO**
- **ESC 立刻触发一次 SM2 拷贝**
- **不依赖 DC 时钟**

 用一句工程话说：**“只要有 EtherCAT 帧到，我就拷一次数据”**

**==3） SubIndex 004 = Synchronization Types supported = 0x0780==**

这是**能力声明**，不是当前配置。

含义是：这个从站 **支持多种同步方式**（包括 DC / Sync0 / Sync1）

关键点：

- **支持 ≠ 正在用**
- 真正用的是 **SubIndex 001**

==**4） SubIndex 005 = Minimum Cycle Time = 0xE0790000**==

- 这是硬件/固件给出的 **最小允许周期**
- 主站不能设得比它更快
- **不会直接导致 OP 失败**

 可忽略（除非主站设了极端周期）

从站当前工作模式是： SM-event 模式（非 DC）,SM 拷贝靠 **EtherCAT 帧事件**,**不等 Sync0 / Sync1**,**DC 不是必需条件**.

容易出现的冲突：主站“以为”你在用 DC， 但 XML 明确说：我用的是 SM-event

举一个**典型冲突场景**

-  从站 XML（现在的）


```
0x1C32.SynchronizationType = 0x0100  （SM-event）
```

- 主站（TwinCAT / IGH）干了这件事：

  - 勾选 **DC**
  - 配置 **Sync0**
  - 但 **没改 0x1C32**

- 结果发生什么？

  - 主站：“我等 Sync0 再发 OP”

  - 从站：“我根本不等 Sync0，我等 SM-event”

  - **SM 没触发**

  - **Sync Error / OP 超时**

  - 进不了 OP

SM 同步方式（0x1C32 / 1C33）， 与主站实际使用的触发源， 不一致

而不是：

- XML 写错

- PDO 写错

- 1C12 / 1C13 写错

  ***

 **情况 A（最稳，推荐先跑通）**

- 0x1C32 = SM-event
- 主站 **不开 DC**
- 直接进 OP
  ✔ **100% 应该能进**

 **情况 B（要非常一致）**

- 0x1C32 = DC / Sync0
- 主站 **开启 DC**
- 设置 Sync0 周期 ≠ 0
  ✔ 才能进 OP

 **情况 C（必炸）**

- 0x1C32 = SM-event
- 主站强行启 DC
  **必然进不了 OP**

🔹 **XML 本身是“健康的”**
 🔹 **它明确表达：我不用 DC**
 🔹 **如果进不了 OP，80% 是主站侧“多做了 DC 的事”**

在 EtherCAT 标准里：

| 值       | 含义                              |
| -------- | --------------------------------- |
| `0x0000` | FreeRun                           |
| `0x0100` | **SM Event（SyncManager Event）** |
| `0x0200` | DC Sync0                          |
| `0x0300` | DC Sync1                          |

**SM Event 和 DC 的本质区别**

| 项目             | SM Event          | DC                     |
| ---------------- | ----------------- | ---------------------- |
| 同步源           | **帧到达事件**    | **分布式硬件时钟**     |
| 触发机制         | SyncManager 事件  | Sync0 / Sync1 硬中断   |
| 是否需要 DC 时钟 | 不需要            | 必须                   |
| EtherCAT 对象    | `0x1C32 = 0x0100` | `0x1C32 = 0x0200/0300` |
| OP 状态要求      | 无 DC 对齐要求    | 必须 DC 锁定           |
| 工程复杂度       | 低                | 高                     |

它们是两套完全不同的同步模型

***

#####  0x1C33

```xml
<Object>
<Index>#x1C33</Index>
<Name>SM input parameter</Name>
<Type>DT1C33</Type>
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
<DefaultData>2200</DefaultData>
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
</SubItem>
</Info>
</Object>
```

1） SubIndex 001 = Synchronization Type = 0x2200

这是核心中的核心。

0x2200 的真实含义是：SM3（TxPDO）使用 DC 同步方式（Sync0 / Sync1 相关）

和前面那个 **0x1C32 = 0x0100（SM-event）** 对比一下：

| 对象                  | 同步方式 |
| --------------------- | -------- |
| 0x1C32（SM2 / RxPDO） | SM-event |
| 0x1C33（SM3 / TxPDO） | DC 同步  |

 **这就是“打架”的根源。**

2） SubIndex 004 = 0x0780（支持的同步类型）

这只是能力声明：

> “我这个从站 **能** 支持 SM-event / DC / Sync0 / Sync1 ……”

❗ **不代表现在用哪个**
 真正用的是 **SubIndex 001**

3） SubIndex 005 = Minimum Cycle Time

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

 **这在规范里是“允许描述的”** 但在 **工程上是极其危险的**

------

为什么这会导致“进不了 OP”？（本质原因）

EtherCAT 状态机的一个铁律：**进入 OP 之前：RxPDO 和 TxPDO都必须能“按预期方式稳定工作”**

------

**SM2（RxPDO）**

- 不等 DC
- 只要主站写数据就触发

 **SM3（TxPDO）**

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

   -  **SafeOP → OP 失败**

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

     会炸的不是“数值不同”，而是这几种情况：

      **情况 1：主站周期 < 从站最小周期**

     主站 Sync0 = 500 µs
     从站 Minimum = 1  从站直接说：“我来不及算”

     结果：SM-Event Missed，Sync Error， SafeOP → OP 失败

     **情况 2：Sync0 / Sync1 设置了，但从站没用 DC**

     SM2 = SM-event

     SM3 = DC

     时序链断裂， OP 不成立

     **情况 3：Sync0 / Sync1 配置了，但周期 = 0**

     这个是 新手最容易踩的雷

     周期 = 0

     从站等“永远不会来的时钟”

      OP 卡死

3. 结果：

   - **Sync Error**
   -  OP 超时

这个 XML 的工程级诊断结论是：0x1C32 和 0x1C33 的同步策略不一致，TxPDO 被配置成“依赖 DC”，但 DC 未必真的存在，这是“进不了 OP”的高概率直接原因。

修正原则：RxPDO 和 TxPDO 的同步策略，在没有 DC 的情况下，必须一致。

**方案 1（最稳，强烈推荐）**

**全部用 SM-event**

```
0x1C32.SynchronizationType = 0x0100
0x1C33.SynchronizationType = 0x0100
```

- 主站不开 DC
- 直接跑周期任务
- ✔ 99% 能进 OP

 **这是调试期 / 单从站 / 功能验证的黄金配置**

**方案 2（真要用 DC）**

那就 **必须三件事同时成立**：

1. `0x1C32 = DC`
2. `0x1C33 = DC`
3. 主站：
   - 启用 DC
   - Sync0 周期 ≠ 0
   - 周期 ≥ Minimum Cycle Time

否则 **必炸**

####  0x6000 & 0x7000  信号仓库

Application Object  

对象字典,我有什么信号.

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

##### 0x6000

**`0x6000` 是一个“应用对象（Application Object）”，用来承载从站“状态/反馈类变量”，本身不控制通信、不决定同步。**它只是**被 PDO 映射来用的数据容器**。

对象字典（0x6000）仓库里有哪些货（ActualPosX 是一箱货）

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
OP 问题 99% 出在：

- SM

- 同步方式

- DC / Watchdog

- 主站行为

##### 0x7000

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

1） `<Type>DT7000</Type>`

`DT7000` 是你前面定义的一个**结构体类型**，内容是：

- `SubIndex 1` → **ControlMode**（UINT）
- `SubIndex 2` → **ControlWord**（UINT）
- `SubIndex 3` → **TargetPosX**（DINT）
- `SubIndex 4` → **TargetPosZ**（DINT）

 一句话总结：

> **`0x7000` = 控制模式 + 控制字 + 两个目标位置**

------

2） `<BitSize>112</BitSize>`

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

 它**不是控制命令的一部分**，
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

主站写 → 从站读**

------

它和 SM / DC / OP 的关系（非常重要）

1） `0x7000` **不决定**：

- SM-event / DC
- Sync0 / Sync1
- 是否能进 OP

2） 它只是被：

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
> 真正决定系统行为的，是 SM / 同步方式，而不是它。



#### 0xF000（Modular Device Profile）

```xml
<Object>
<Index>#xF000</Index>
<Name>Modular Device Profile</Name>
<Type>DTF000</Type>
<BitSize>48</BitSize>
<Info>
<SubItem>
<Name>SubIndex 000</Name>
<Info>
<DefaultData>02</DefaultData>
</Info>
</SubItem>
<SubItem>
<Name>Index distance </Name>
<Info>
<DefaultData>1000</DefaultData>
</Info>
</SubItem>
</Info>
</Object>
</Objects>
```

这个从站是模块化设备（有多个可重复的功能块/通道），对象字典按固定步长分段排布。

它的作用不是控制伺服、也不是 PDO 数据本身，而是让主站/工程工具（比如 TwinCAT）**知道如何“按模块”去解释对象字典**。

------

**0xF000 里这两个 SubItem 分别什么意思？**

结构里虽然没显式写 `SubIdx`，但从命名可以看出它是一个“数组/记录对象”风格：

**1) SubIndex 000 = 02**

```xml
<SubItem>
  <Name>SubIndex 000</Name>
  <DefaultData>02</DefaultData>
</SubItem>
```

这在对象字典里几乎永远表示：

- **子项数量 = 2**

也就是：这个对象下面有 2 个有效子项（通常就是 0 和 1）。

> 所以默认值 `02` 非常合理：表示除了 Sub0 自己，还有 1 个参数项。

------

**2) Index distance = 1000**

```xml
<SubItem>
  <Name>Index distance </Name>
  <DefaultData>1000</DefaultData>
</SubItem>
```

这个是关键：**“索引间隔（步长）”**。

- `1000` 通常是十六进制语境下的 `0x1000`
- 含义是：**每个模块占用一段对象索引空间，模块与模块之间的 Index 相差 0x1000**

假设这个设备有多个“相同模块”（比如多轴、多个通道、多个执行单元），那么对象字典可能这样排：

- 模块 0 的对象：`0x6000~0x6FFF`, `0x7000~0x7FFF`
- 模块 1 的对象：`0x8000~0x8FFF`, `0x9000~0x9FFF`（= 上一个模块 + 0x2000 只是举例）

但如果规定 **Index distance = 0x1000**，就更像：

- 模块 0：`0x6000, 0x7000 ...`
- 模块 1：`0x7000, 0x8000 ...`（举例，具体起点看厂商怎么定）
- 或者同一类对象按模块展开：
  - 模块 0 的状态：`0x6000`
  - 模块 1 的状态：`0x7000`（= 0x6000 + 0x1000）
  - 模块 2 的状态：`0x8000`（= 0x6000 + 0x2000）

**总之：0x1000 就是“模块间索引步长”。**

因为你的设备明显是“模块化”的（你前面同时出现了 `0x6000.*` 和 `0x7000.*`、还有 0x1600/0x1A00 这种映射表结构），很多厂商会：

- 用 `0xF000` 告诉主站：**我不是单通道设备**
- 让工程工具可以自动生成“模块 1 / 模块 2 / …”的变量树
- 或者用于“可插拔/可扩展模块”的统一寻址规则

------

**在 pysoem 里要不要管它？**

 一般不需要

如果已经知道要读写哪些 Index/SubIndex（比如你固定读 `0x6000:01~04`、写 `0x7000:01~04`），那 `0xF000` 完全可以忽略。

**只有当你要做“自动发现/多模块泛化”**

比如想写一个主站程序，自动支持：

- 1 轴 / 2 轴 / 6 轴
- 插了哪个模块就自动识别出对应对象段

这时 `Index distance = 0x1000` 就很有用：可以循环 `base + k*0x1000` 去扫描。

# 从站内存 → 通信通道的硬件级配置说明

```xml
</Profile>
<Fmmu>Outputs</Fmmu>
<Fmmu>Inputs</Fmmu>
<Fmmu>MBoxState</Fmmu>
<Sm MinSize="#x24" MaxSize="#x80" DefaultSize="#x80" StartAddress="#x1000" ControlByte="#x26" Enable="1">MBoxOut</Sm>
<Sm MinSize="#x24" MaxSize="#x80" DefaultSize="#x80" StartAddress="#x1080" ControlByte="#x22" Enable="1">MBoxIn</Sm>
<Sm DefaultSize="12" StartAddress="#x1100" ControlByte="#x64" Enable="1">Outputs</Sm>
<Sm DefaultSize="12" StartAddress="#x1400" ControlByte="#x20" Enable="1">Inputs</Sm>
```

**这段配置定义了：**

- 从站支持哪些 **FMMU 功能**
- 有哪些 **SyncManager（SM）通道**
- Mailbox / PDO 的 **地址、大小、方向、控制属性**

**如果 PDO 长度、方向或 OP 状态异常，90% 要回头看这里。**

1)**FMMU：从站“是否支持内存映射”的能力声明**

```xml
<Fmmu>Outputs</Fmmu>
<Fmmu>Inputs</Fmmu>
<Fmmu>MBoxState</Fmmu>
```

FMMU = **Fieldbus Memory Management Unit**
作用：**把从站内部 RAM 映射到 EtherCAT 过程数据空间**

| FMMU 类型   | 含义                                         |
| ----------- | -------------------------------------------- |
| `Outputs`   | 支持 **主站 → 从站** 的过程数据映射（RxPDO） |
| `Inputs`    | 支持 **从站 → 主站** 的过程数据映射（TxPDO） |
| `MBoxState` | 支持 Mailbox 状态的映射（供主站监控）        |

从站是一个**完整 PDO 设备**（既能收控制量，也能发状态量），而不是只读/只写模块。

------

**2)SyncManager（SM）：真正的数据通道定义（重点）**

下面这些 `<Sm>` 行，**决定了所有通信是否能正常工作**。

------

1 SM0：MBoxOut（主站 → 从站 邮箱）

```xml
<Sm
  MinSize="#x24"
  MaxSize="#x80"
  DefaultSize="#x80"
  StartAddress="#x1000"
  ControlByte="#x26"
  Enable="1">
  MBoxOut
</Sm>
```

工程含义

| 项                    | 解释                     |
| --------------------- | ------------------------ |
| `StartAddress=0x1000` | 邮箱 OUT 的 RAM 起始地址 |
| `DefaultSize=0x80`    | 默认 128 字节            |
| `MinSize=0x24`        | 至少 36 字节             |
| `ControlByte=0x26`    | Mailbox OUT 专用控制配置 |
| `Enable=1`            | 启用                     |

所有 SDO / CoE 写操作，都从这里进去。

------

**2  SM1：MBoxIn（从站 → 主站 邮箱）**

```xml
<Sm
  MinSize="#x24"
  MaxSize="#x80"
  DefaultSize="#x80"
  StartAddress="#x1080"
  ControlByte="#x22"
  Enable="1">
  MBoxIn
</Sm>
```

工程含义

- 地址 `0x1080`，正好接在 MBoxOut 后面
- 用于：
  - SDO 响应
  - Abort code
  - Mailbox 状态

之前问的 `<Mailbox><Timeout>`，就是围绕 SM0/SM1 这对通道生效的。

------

**3 SM2：Outputs（RxPDO，主站 → 从站）**

```xml
<Sm
  DefaultSize="12"
  StartAddress="#x1100"
  ControlByte="#x64"
  Enable="1">
  Outputs
</Sm>
```

控制从站”的通道

| 项                    | 含义                   |
| --------------------- | ---------------------- |
| `StartAddress=0x1100` | RxPDO 在从站内存的位置 |
| `DefaultSize=12`      | **12 字节**            |
| `ControlByte=0x64`    | 过程数据 OUT           |
| `Enable=1`            | 启用                   |

 **这 12 字节 =  RxPDO 的总长度**， 必须和 `0x1600` 映射出来的 bit 总数一致（96 bit）。

⚠ 如果：

- `0x1600` 映射 16 字节
- 但 SM2 只有 12 字节

那 100% 会进不了 OP 或数据错位。

------

**4 SM3：Inputs（TxPDO，从站 → 主站）**

```xml
<Sm
  DefaultSize="12"
  StartAddress="#x1400"
  ControlByte="#x20"
  Enable="1">
  Inputs
</Sm>
```

这是“读状态”的通道

- TxPDO
- 同样 **12 字节**
- 必须和 `0x1A00` 的映射结果一致

***

- `DT1600` → RxPDO 映射（0x7000.x）
- `DT1A00` → TxPDO 映射（0x6000.x）
- 每边 4 个 `UDINT`（理论上 16 字节）

⚠ 但这里：

```xml
<Sm DefaultSize="12">Outputs</Sm>
<Sm DefaultSize="12">Inputs</Sm>
```

 **这里是 12 字节，不是 16 字节**

> **要么：**
>
> - 实际映射的不是 4 个 UDINT
>   **要么：**
> - 其中有变量不是 32bit
>   **要么：**
> - 有些条目没进 PDO，只是对象字典存在

 **第一步：算映射总长度**

- 把 `0x1600` / `0x1A00` 的 mapping entry 拿出来
- 每个 entry 的 bitlen 相加
- 看是不是 **96 bit = 12 byte**

 **第二步：对照 SM DefaultSize**

- RxPDO bit 总数 × 1/8 = `SM2.DefaultSize`
- TxPDO 同理

 **第三步：再谈 OP / 数据解析**

- 在此之前，不要怀疑 pysoem、不用怀疑网卡

> **FMMU 决定“能不能映射”，
> SM 决定“映射到哪、多少、方向是什么”，
> PDO 映射对象（0x1600 / 0x1A00）决定“映射什么内容”。**
>
> 三者只要有一个不一致，OP 就一定出问题。

# RxPdo  & TxPdo   ——**映射表**

明确告诉主站：PDO 里有哪些信号,顺序,BitLen,对应哪个 SM,是你 `struct.pack / unpack` 的“唯一依据”.

## RxPdo

哪些对象（0x7000 的哪些 SubIndex），会被连续地放进过程数据里？顺序是什么？位宽多少？我要把哪些变量打包成一个 struct，通过网线实时发.

```xml
<RxPdo Fixed="true" Mandatory="true" Sm="2">
<Index>#x1600</Index>
<Name>Output mapping 0</Name>
<Entry>
<Index>#x7000</Index>
<SubIndex>1</SubIndex>
<BitLen>16</BitLen>
<Name>ControlMode</Name>
<DataType>UINT</DataType>
</Entry>
<Entry>
<Index>#x7000</Index>
<SubIndex>2</SubIndex>
<BitLen>16</BitLen>
<Name>ControlWord</Name>
<DataType>UINT</DataType>
</Entry>
<Entry>
<Index>#x7000</Index>
<SubIndex>3</SubIndex>
<BitLen>32</BitLen>
<Name>TargetPosX</Name>
<DataType>DINT</DataType>
</Entry>
<Entry>
<Index>#x7000</Index>
<SubIndex>4</SubIndex>
<BitLen>32</BitLen>
<Name>TargetPosZ</Name>
<DataType>DINT</DataType>
</Entry>
</RxPdo>
```

 RxPDO（0x1600）映射 = 12 字节，与 SM2 `DefaultSize="12"` 完全一致，不需要再额外配置 PDO 映射。

也就是说： **ESI 里已经“定死”了这套映射（Fixed="true"）** 主站只要按 ESI 用即可（TwinCAT 自动，pysoem 直接用默认）

------

1)  位宽核算（这是关键证据）

这段 RxPDO 映射是：

| 条目               | BitLen               |
| ------------------ | -------------------- |
| ControlMode (UINT) | 16                   |
| ControlWord (UINT) | 16                   |
| TargetPosX (DINT)  | 32                   |
| TargetPosZ (DINT)  | 32                   |
| **合计**           | **96 bit = 12 byte** |

这 **100% 对齐** 你前面看到的：

```xml
<Sm DefaultSize="12" ...>Outputs</Sm>
```

 **这说明：**

- 0x1600 的映射内容
- SM2 的大小
- FMMU Outputs 的能力声明

三者是完全一致的。

------

 实际 RxPDO 内存布局:EtherCAT PDO 是**紧密打包、按 BitLen 顺序排列**的（不是按 DataType 对齐）

**Byte 级布局（Little-Endian）**:

| Byte Offset | 位范围 | 变量               |
| ----------- | ------ | ------------------ |
| 0–1         | 0–15   | ControlMode (UINT) |
| 2–3         | 16–31  | ControlWord (UINT) |
| 4–7         | 32–63  | TargetPosX (DINT)  |
| 8–11        | 64–95  | TargetPosZ (DINT)  |

用 `struct` 描述（pysoem 最实用）:

```python
# Little-endian: < 
# H  = uint16
# H  = uint16
# i  = int32
# i  = int32
fmt = "<HHi i"   # 中间空格只是视觉分隔

# pack
slave.output = struct.pack("<HHii",
                           control_mode,
                           control_word,
                           target_pos_x,
                           target_pos_z)
```

⚠**不要自己加 padding**，PDO 是“bit 连续”的。

------

**Fixed="true" / Mandatory="true" 到底意味着什么？**

```xml
<RxPdo Fixed="true" Mandatory="true" Sm="2">
```

**Fixed="true"**

- PDO 映射 **不允许被主站修改**
- 禁止在运行时写 0x1600
- 映射就是这套，不能多不能少

**Mandatory="true"**

- 主站 **必须使用** 这个 PDO
- 不能禁用、不能忽略

 **结论：**

- TwinCAT：一定按这套来
- pysoem：**不应该**再写 0x1600（写了反而可能被拒绝）

------

这也解释了前面看到的几个现象

1 为什么 SM2 是 12 字节，不是 16？

因为：

- 不是 4×UDINT
- 而是 `16+16+32+32`

2 为什么 ESI 里有 DT1600 / DT1A00，但不一定要写？

因为：

- **Fixed PDO** → 描述性对象
- 不用于运行时重配置

3 为什么 Mailbox timeout 对“现在这个映射”不重要？

因为：

- **不需要写 0x1600**
- 不走 Mailbox
- 只用 PDO 通道（SM2）

------

 **一个“老工程师确认清单”（现在全对）**

-  RxPDO BitLen = 96 bit
-  SM2 DefaultSize = 12 byte
-  Fixed / Mandatory
-  FMMU Outputs 已声明
-  不需要 SDO 配 PDO 映射

 **这套从 ESI → 硬件 → 主站 是闭环的**

------

## TxPdo  

这次发货装哪几箱、装的顺序、每箱多大.

这是 **ESI 的“PDO 描述层”**，不是对象字典本身。告诉主站：编号为 0x1A00 的这个对象，在“过程数据（Process Data）”场景下，应该被当作一个 TxPDO 使用，并且它的内容是这些 Entry，顺序和位宽如下。不关心 SubIndex 0/1/2 在对象字典里怎么编码,直接把 **最终映射结果** 摊平写成 `<Entry>` 列表,“给司机看的装箱单内容.

| 维度                   | `<Object Index=0x1A00>` | `<TxPdo Index=0x1A00>` |
| ---------------------- | ----------------------- | ---------------------- |
| 层级                   | 对象字典（CoE）         | 过程数据描述（ESI）    |
| 面向谁                 | 从站固件 / SDO          | 主站 / 工程工具        |
| 描述重点               | 映射表如何存            | PDO 里“最终有什么数据” |
| 是否关心 BitOffs       | 可能                    | 不关心                 |
| 是否决定 `slave.input` | 不直接                  | 直接决定               |
| 是否必须存在           | 是（对象）              | 否（ESI 可省略）       |

ESI 是给“主站/工程师/工具”看的,而 **对象字典是给“协议/设备”用的**。ESI 的设计目标是：让主站不需要解析对象字典细节,就能直接知道,这个 PDO 的过程数据长什么样。.对象字典里的 `0x1A00`是“机器内部的表示”ESI 里的 `<TxPdo Index=0x1A00>`,是“对外公布的最终结果”.

真正决定 `slave.input` 的字节布局的，是 `<TxPdo 1A00>`,用 `<HHii>` unpack，是**完全依据这段来的**,对象字典里的 `DT1A00 / BitOffs`,不能用来直接推断 `slave.input`

```xml
<TxPdo Fixed="true" Mandatory="true" Sm="3">
<Index>#x1A00</Index>
<Name>Input mapping 0</Name>
<Entry>
<Index>#x6000</Index>
<SubIndex>1</SubIndex>
<BitLen>16</BitLen>
<Name>StatusMode</Name>
<DataType>UINT</DataType>
</Entry>
<Entry>
<Index>#x6000</Index>
<SubIndex>2</SubIndex>
<BitLen>16</BitLen>
<Name>StatusWord</Name>
<DataType>UINT</DataType>
</Entry>
<Entry>
<Index>#x6000</Index>
<SubIndex>3</SubIndex>
<BitLen>32</BitLen>
<Name>ActualPosX</Name>
<DataType>DINT</DataType>
</Entry>
<Entry>
<Index>#x6000</Index>
<SubIndex>4</SubIndex>
<BitLen>32</BitLen>
<Name>ActualPosZ</Name>
<DataType>DINT</DataType>
</Entry>
</TxPdo>
```

 如果 **不在 TxPDO 里写这一条**：那么 `ActualPosX` 这个变量 **依然存在**,可以用 **SDO 读**,但它 **不会出现在 `slave.input` 里**.

位宽核算：同样是 12 字节（与 SM3 完全一致）

| 条目              | BitLen               |
| ----------------- | -------------------- |
| StatusMode (UINT) | 16                   |
| StatusWord (UINT) | 16                   |
| ActualPosX (DINT) | 32                   |
| ActualPosZ (DINT) | 32                   |
| **合计**          | **96 bit = 12 byte** |

对应

```python
<Sm DefaultSize="12" ...>Inputs</Sm>   <!-- SM3 -->

```

TxPDO 的实际字节布局（`slave.input` 的解析顺序）

| Byte Offset | 位范围 | 变量              |
| ----------- | ------ | ----------------- |
| 0–1         | 0–15   | StatusMode (UINT) |
| 2–3         | 16–31  | StatusWord (UINT) |
| 4–7         | 32–63  | ActualPosX (DINT) |
| 8–11        | 64–95  | ActualPosZ (DINT) |

pysoem 里最直接可用的 `struct.unpack`

```python
import struct

# TxPDO (slave -> master), 12 bytes
STATUS_FMT = "<HHii"  # uint16, uint16, int32, int32

status_mode, status_word, actual_x, actual_z = struct.unpack(STATUS_FMT, slave.input[:12])

```

对应 RxPDO（master -> slave）：

```python
CMD_FMT = "<HHii"
slave.output = struct.pack(CMD_FMT, control_mode, control_word, target_x, target_z)

```

# Mailbox

```xml
<Mailbox DataLinkLayer="true">
<CoE SdoInfo="true" PdoAssign="false" PdoConfig="false" CompleteAccess="true" SegmentedSdo="true"/>
</Mailbox>
```

声明这个从站的 Mailbox 里支持哪些 CoE（CANopen over EtherCAT）能力

直接决定了:

- 能不能用 **SDO** 读写对象字典
- 能不能用 SDO 去 **改 PDO 映射 / 重新分配 PDO**
- 能不能用 **Complete Access / 分段 SDO** 等高级特性

**这个从站支持 CoE + SDO（含对象字典信息、CompleteAccess、分段传输）， 但“不支持通过 CoE 去做 PDO Assign / PDO Config”。** 所以：**PDO 映射基本是固定的（与前面 Fixed="true" 完全一致）。**

**1) `DataLinkLayer="true"`**

表示从站支持 **邮箱在数据链路层的传输机制**（主站可用 Mailbox 正常跑 CoE / SDO）。

工程上你可以直接理解为：**邮箱通道存在且可用**。

------

**2) `CoE ...`：支持 CoE 协议族（重点在后面的开关）**

 **`SdoInfo="true"`**

表示支持 **SDO 信息服务**（也叫 Object Dictionary 信息查询）。

能做的事包括：

- 枚举对象（Index 列表）
- 读对象描述、子索引数量、数据类型等
  （TwinCAT 能显示对象字典树，很多就靠这个）

但注意：即使 `SdoInfo=true`，并不代表所有对象都可写，只是“能查询”。

------

 **`PdoAssign="false"`**

表示：**不支持通过 CoE/SDO 去改 PDO 分配（PDO Assignment）**。

PDO Assignment 通常指这些对象：

- `0x1C12`（RxPDO Assign）
- `0x1C13`（TxPDO Assign）

如果这是 `false`，一般意味着：

- 不能用 SDO 动态改“用哪几个 PDO”
- 主站也不应该尝试去写 `0x1C12/0x1C13` 来换 PDO 组合

------

 **`PdoConfig="false"`**

表示：**不支持通过 CoE/SDO 去改 PDO 映射内容（PDO Mapping）**。

PDO Mapping 通常指：

- `0x1600..`（RxPDO mapping entries）
- `0x1A00..`（TxPDO mapping entries）

前面看到 `Fixed="true"`，这里的 `PdoConfig=false` 就是在协议能力层面再强调一遍：

**别试图写 0x1600/0x1A00 改映射——从站不接这个活。**

------

 **`CompleteAccess="true"`**

表示支持 **Complete Access（CA）**：一次性读/写一个对象的所有子索引（某些场景能大幅减少 SDO 往返次数）。

例如对一个 record/array 对象，可以“一把梭”读回来。

> 但：很多从站只对“读”稳定，对“写”可能有额外限制（看具体对象 Access 权限）。

------

 **`SegmentedSdo="true"`**

表示支持 **分段 SDO（Segmented SDO）**：当数据比较大（比如读长字符串、读大块配置、读文件片段）时，可以分段传输。

工程意义：**读大对象更稳**，不容易因为一次 payload 太大而失败。

------

前面 ESI 里写的是：

- RxPDO：`<RxPdo Fixed="true"...>`
- TxPDO：`<TxPdo Fixed="true"...>`

现在这里又说：

- `PdoAssign=false`
- `PdoConfig=false`

这四个信息组合起来就是一句话：

**这台从站的 PDO 结构是“固件固定 + ESI 描述”，主站按它用就行；不要通过 SDO 做任何 PDO 改动。**

所以用 pysoem 的正确姿势就是：

- 只做：`slave.output = pack(...)`，`unpack(slave.input)`
- 不做：写 0x1C12/0x1C13/0x1600/0x1A00 改配置

------

**会影响**

- 想“在代码里改 PDO 布局” → **做不到**
- 想“增加一个变量进 PDO” → **只能改从站固件/换 ESI+固件配套版本**

 **不会影响

- 正常 PDO 周期收发（SM2/SM3 那 12 字节）
- 正常 SDO 读写（大概率是可以读写一部分对象的）

------

# DC 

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

这段 **不是“当前配置”**，而是：**“从站能力声明 + 可选运行模式列表”**

如果 AssignActivate ≠ 0，Event 基本是 **DC 驱动**；如果 AssignActivate = 0；Event 多半只是“可选模式”；

**1） `SM-Synchron`（AssignActivate = `0x000`）**

```xml
<Name>Synchron</Name>
<Desc>SM-Synchron</Desc>
<AssignActivate>#x0</AssignActivate>
```

本从站 **支持不使用 DC 的同步方式**,即 **SM-event / SM 同步**;

和在 **0x1C32 = 0x0100（SM-event）**

**2） `DC-Synchron`（AssignActivate = `0x300`）**

```xml
<Name>DC</Name>
<Desc>DC-Synchron</Desc>
<AssignActivate>#x300</AssignActivate>
```

本从站 **具备 DC 硬件能力**,如果主站选择 DC，可以用 Sync0 / Sync1

**注意**：“具备能力” ≠ “正在使用”

`CycleTimeSync0 = 0` / `CycleTimeSync1 = 0` 到底是什么意思

```xml
<CycleTimeSync0>0</CycleTimeSync0>
<CycleTimeSync1>0</CycleTimeSync1>
```

工程级解释是：**“从站不在 XML 里强制指定 DC 周期，周期必须由主站来写。”**

也就是说：

- `0` **不是**“不开 DC”

- 而是：“我等主站告诉我用多少周期”


只有在**同时满足这 3 个条件**时：

1. 主站选择 **DC OpMode（AssignActivate = 0x300）**
2. 主站写入 **Sync0 / Sync1 周期（≠ 0）**
3. **0x1C32 / 0x1C33 的 Synchronization Type 选择了 DC**

 这时 DC 才“真的跑起来”

| 模块                | 配置                            |
| ------------------- | ------------------------------- |
| **Dc OpMode**       | 同时声明支持freerun 、 SM 和 DC |
| **0x1C32（RxPDO）** | `0x0100` → **SM-event**         |
| **0x1C33（TxPDO）** | `0x2200` → **DC Sync0**         |
| **Sync0 周期**      | `0`（主站未写）                 |

从站一边说“RxPDO 我用 SM-event”另一边说：“TxPDO 我等 DC Sync0”，但 DC 的钟：“现在还没敲”，TxPDO 永远等不到触发， **SafeOP → OP 极易失败**。

`<Dc>` 只是“我能不能用 DC”，真正“用不用 DC”， 100% 由 0x1C32 / 0x1C33 + 主站决定。

***

#  SII/EEPROM（Slave Information Interface）

```xml
<Eeprom>
<ByteSize>2048</ByteSize>
<ConfigData>800C8166000000001234</ConfigData>
</Eeprom>
```

这段 `<Eeprom>` 描述的是**从站的 SII/EEPROM（Slave Information Interface）**——也就是**从站里那块小 EEPROM**里存的“自描述信息”。主站在扫描从站时，会用它来确认：

- 这是谁家的从站（Vendor / Product / Revision 等）
- 支持哪些 Mailbox / PDO / SM / FMMU
- 以及一些启动所需的基础参数

------

**1) `ByteSize=2048` 是什么？**

```xml
<ByteSize>2048</ByteSize>
```

这表示从站 EEPROM 容量是 **2048 bytes（2 KB）**。这是 EtherCAT 从站里**很常见**的 EEPROM 容量规格。

------

**2) `ConfigData` 是什么？**

```xml
<ConfigData>800C8166000000001234</ConfigData>
```

它是一个**十六进制字节串**，表示 ESI 给出的“EEPROM 配置数据（至少是一段关键头部/片段）”。

可以把它理解成两类用途之一（常见做法）：

1. **用于“兼容/识别”的 EEPROM 头部片段**
   ESI 用这段数据去描述从站 EEPROM 的某些固定字段，主站工具也可能用它做一致性校验/识别。
2. **用于“初始化写入”的默认 EEPROM 内容片段**（某些工具/流程会用）
   例如：某些工厂流程或工程工具会把这段当默认值写进 EEPROM（但是否真的写入，取决于工具/主站配置）。

⚠ 不同厂商/ESI 生成器对 `ConfigData` 的“精确语义”略有差异。**仅凭这一小段字节串，不建议强行逐字节解释成 VendorID/ProductCode**，很容易误判（因为真正的 SII 里有分类表/偏移/校验等结构）。

------

**3) 工程上有什么影响？**

最该关心的影响点

- **从站识别**：主站扫描时，会用 EEPROM（SII）识别从站型号/版本
- **ESI vs 实物不匹配**：如果用错了 ESI 文件，经常会出现
  - 能扫到从站但 PDO/SM 不对
  - 进不了 OP
  - 或者变量布局错位
    这时候就要对比 **实物 EEPROM 读出来的标识** 和 ESI 是否一致。

 一般不需要手动改 `ConfigData`

除非在做：

- 从站固件/EEPROM 生产写入流程
- 或者明确要改 Station Alias、Vendor/Product 信息等（这个通常属于厂商生产配置，不是应用层调参）

------

**4) 怎么“确认它到底是什么内容”？（最靠谱的方法）**

方法 A：TwinCAT 里直接读 EEPROM

TwinCAT 的 EtherCAT 从站菜单里一般有 **EEPROM / SII 读取**功能，可以看到：

- Vendor ID / Product Code / Revision / Serial
- Mailbox/CoE 支持情况
- 还有各类 SII category

方法 B：用 SOEM/pysoem 读 EEPROM

如果用的是 pysoem/SOEM，也可以走 EEPROM 读取接口（不同库封装不太一样），把真实 EEPROM dump 出来再对照 ESI。

> 这个方法对排查“ESI 不匹配”非常快。

------

5) 现在最可能遇到的真实问题

你现在这台从站已经明确：

- PDO 固定（Fixed）
- 不支持 PdoAssign/PdoConfig（CoE 里 false）
- SM2/SM3 都是 12 bytes

所以遇到的问题大概率不是 `ConfigData` 本身，而是：

- **ESI 与真实从站版本不一致**（同系列不同固件/不同 revision）
- 或者主站侧 **按错了 PDO 字节布局**（但现在贴的映射已经对齐了）

# ESI 里写了映射 ≠ 从站就自动按它工作

ESI（XML）里的 PDO 映射描述，本质是：

> **“主站应该怎么配置这个从站” 的说明书/模板**

它**不会自己跑到从站里生效**。要生效，必须满足下面之一。

------

**情况 A：从站固件里已经固定好 PDO 映射（最省事）**

**特点：**

- 从站上电后，PDO 映射默认就已经是那套
- 主站不写 `0x1600/0x1A00` 也能正常收发
- TwinCAT 里你不勾 “InitCmd 写映射”也能跑

“ESI 里有就不用配”在结果上成立，但**原因是从站固件默认就配好了**，不是因为 ESI 自动生效。

------

**情况 B：主站会根据 ESI 自动下发映射（TwinCAT 最常见）**

**特点：**

- ESI 里定义了 PDO、SM、FMMU
- 主站启动时会执行一串 **SDO InitCmd**（写 0x1600/0x1A00）
- 映射是在 **邮箱通信阶段**生效的

这时也“不用手写代码配置”，但**主站仍然在配置**——还是走 mailbox。

> TwinCAT 经常就是这种：你看起来没配，其实它在后台配了。

------

**情况 C：主站（pysoem）不会自动按 ESI 配置（非常常见）**

**特点：**

- 只是用 pysoem 扫描从站 + 进 OP
- 没有解析 ESI，也没写 SDO 初始化
- 那么从站用的是 **固件默认映射**
- 如果默认映射≠你以为的映射 → 就会错位/全0/进不了OP

⚠这时：**ESI 里写了也没用**，因为 pysoem 不会自动照着它下发配置。

**“现在的主站，会不会在启动时读取 ESI 并执行 InitCmd（SDO 写入）？”**

- **TwinCAT**：通常会 
- **pysoem / SOEM demo**：通常不会（除非自己实现）

------

**怎么验证到底需不需要配置？（两招秒杀）**

**方法 1：读 `0x1600:00` 和 `0x1A00:00`**

- 它们返回的值（SubIndex0）就是当前映射条目数
  如果读出来是 4，并且条目内容符合你想要的，那说明**从站已经是对的**。

**方法 2：看 PDO 长度是否匹配（最直观）**

- 你现在 `0x1A00` 映射的是 4 个 UDINT → 16 字节
- 你的 `slave.input` 期望是不是 16 字节？
- 你的 `slave.output` 期望是不是对应 RxPDO 的长度？

只要长度不匹配，100% 就是映射没按你想的生效。

**ESI 解决的是“主站怎么配从站”的问题；是否需要你手动 SDO 配置，取决于你用的主站栈是否会自动执行这些配置。**

