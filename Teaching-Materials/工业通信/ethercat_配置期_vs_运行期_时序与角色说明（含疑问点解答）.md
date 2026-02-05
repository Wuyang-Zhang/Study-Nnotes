# EtherCAT「配置期 vs 运行期」完整时序说明（Markdown 可存档版）

> 本文档用于**系统性梳理 EtherCAT 从站在配置期与运行期的完整工作流程**，
> 重点回答以下核心疑问：
>
> - ESI 是什么？包含哪些部分？
> - Dictionary（对象字典）是给谁看的？
> - 为什么 0x6000 / 0x7000 看起来被“写了两遍”？
> - 0x1C12 / 0x1C13 / 0x1C32 各自负责什么？
> - `<Object Index=0x1A00>` 和 `<TxPdo Index=0x1A00>` 有什么区别？
> - 为什么 DataType 里的 BitOffs / padding 不能直接用来 unpack PDO？
>
> 目标：**彻底区分“配置期信息”和“运行期数据”，避免混用。**

---

## 一、核心结论（先给答案）

**EtherCAT 必须严格区分两个阶段：**

- **配置期（Configuration / Initialization Phase）**
- **运行期（Operational / Cyclic Phase）**

> 所有 ESI / Dictionary / SDO / 0x1Cxx 的内容，
> **只在配置期起作用**；
>
> 一旦进入 OP，
> **运行期只剩下 PDO + Process Image + 字节流**。

---

## 二、整体时序总览

```
┌─────────────────────────────┐
│         配 置 期             │  ← SDO / Dictionary / ESI
└─────────────────────────────┘
            ↓
┌─────────────────────────────┐
│         运 行 期             │  ← PDO / Process Image
└─────────────────────────────┘
```

---

## 三、配置期（Configuration Phase）——“说明 + 建表”

### Phase 0：加载 ESI（主站侧）

**ESI（EtherCAT Slave Information）= 一个 XML 文件，作用是：**

> 告诉主站：
> - 这个从站是谁（Vendor / Device）
> - 有哪些对象（Dictionary）
> - 哪些对象能进 PDO
> - PDO 的最终字节布局
> - SM / DC / Mailbox 能力

ESI 包含的主要模块：

- Device / Vendor / Identity
- DataTypes
- Objects（对象字典）
- TxPdo / RxPdo（最关键）
- SM / DC / Mailbox / EEPROM 描述

⚠️ ESI 是**说明书**，不是运行时代码。

---

### Phase 1：总线扫描（PREOP）

主站动作：

- 扫描 EtherCAT 总线
- 发现从站
- 读取 VendorID / ProductCode
- 匹配 ESI

此时：
- 还没有 PDO
- 只有 Mailbox / CoE

---

### Phase 2：Mailbox & CoE 建立（PREOP）

此时主站可以：

- 使用 **SDO** 访问对象字典
- 读写 0x6000 / 0x7000 / 0x1Cxx 等对象

**Dictionary（对象字典）开始生效。**

---

### Phase 3：配置 SyncManager 与 PDO（PREOP → SAFEOP）

这是你所有疑问最集中的阶段。

#### 1️⃣ 对象字典（Dictionary）——变量仓库

例如：

- `0x6000:03` → ActualPosX（DINT, RO）
- `0x7000:01` → TargetPosX（DINT, RW）

对象字典回答的是：

> **“设备内部有哪些变量？类型是什么？能不能读写？”**

⚠️ **对象字典不等于 PDO，不决定字节布局。**

---

#### 2️⃣ DataType ——类型模板（不是 PDO）

例如 `DT1A00`：

- 定义 SubItem 的 BitOffs / BitSize
- 可能包含 padding

用途：

> 给对象字典描述“结构体长什么样”

⚠️ **DataType 不直接决定 `slave.input` / `slave.output`**。

---

#### 3️⃣ TxPDO / RxPDO（0x1A00 / 0x1600）——最终打包规则

示例：

```xml
<TxPdo Index="0x1A00">
  <Entry Index="#x6000" SubIndex="1" BitLen="16"/>
  <Entry Index="#x6000" SubIndex="2" BitLen="16"/>
  <Entry Index="#x6000" SubIndex="3" BitLen="32"/>
  <Entry Index="#x6000" SubIndex="4" BitLen="32"/>
</TxPdo>
```

**这是唯一真正定义 PDO 字节布局的地方。**

主站在这里做的事：

> 把这些 Entry **按顺序连续拼接**，
> 得到一段 process data。

📌 所以：

```python
struct.unpack('<HHii', slave.input)
```

**只能依据 TxPdo / RxPdo，而不是 DataType。**

---

#### 4️⃣ 0x1C12 / 0x1C13 —— PDO Assign（挂载关系）

- `0x1C12`：SM2 挂哪些 RxPDO
- `0x1C13`：SM3 挂哪些 TxPDO

回答的问题是：

> **“哪个 SM 使用哪张 PDO 装箱单？”**

⚠️ 它不定义 PDO 内容，只是“关联”。

---

#### 5️⃣ 0x1C32 —— SM 同步类型（不是 PDO 内容）

- FreeRun / DC / SM-Sync

回答的问题是：

> **“SM 怎么跑？”**

⚠️ 0x1C32 **完全不知道** 0x6000 / ActualPosX。

---

### Phase 4：构建 Process Image（SAFEOP）

主站此时：

- 读取 TxPdo / RxPdo Entry
- 计算总 BitLen
- 建立 `slave.input` / `slave.output`

从这一刻开始：

> **PDO 字节布局被“冻结”**

---

## 四、运行期（Operational Phase）——“实时字节流”

### Phase 5：进入 OP

- 主站 → OP
- 从站 → OP

🚫 不再使用 Dictionary
🚫 不再使用 SDO

---

### Phase 6：实时循环（你的 run_loop）

每个周期：

```
Master.send_processdata()
Master.receive_processdata()
```

此时：

- `slave.input` / `slave.output` = 纯字节数组
- `struct.pack / unpack` = 唯一解释方式

例如：

```python
status_mode, status_word, pos_x, pos_z = struct.unpack('<HHii', slave.input)
```

⚠️ Dictionary / DataType 在此阶段**完全退场**。

---

## 五、为什么“0x6000 / 0x7000 看起来写了两遍”？

| 层级 | 出现位置 | 含义 |
|----|----|----|
| 对象字典 | `<Object Index=0x6000>` | 定义变量本身 |
| PDO 映射 | `<TxPdo><Entry Index=0x6000>` | 选中变量进 PDO |

> **不是重复，而是“先定义，再引用”。**

类比：

- Dictionary：变量仓库
- PDO：实时发货箱

---

## 六、为什么 `<Object Index=0x1A00>` 和 `<TxPdo Index=0x1A00>` 不一样？

| 项 | Object 0x1A00 | TxPdo 0x1A00 |
|---|---|---|
| 层级 | 对象字典 | PDO 描述 |
| 语义 | 映射表在设备内如何存 | PDO 最终内容 |
| 是否决定字节流 | ❌ | ✅ |

> Object = “装箱单在数据库里的结构”
> TxPdo = “给司机看的装箱内容”

---

## 七、你最容易踩的坑（总结）

1. ❌ 用 DataType 的 BitOffs 去 unpack PDO
2. ❌ 把 Dictionary 当成运行期解析依据
3. ❌ 认为 0x1C32 定义了 PDO 内容
4. ❌ 混淆 Object / TxPdo / Assign 的职责

---

## 八、最终一句话总总结

> **配置期：ESI / Dictionary / SDO / 0x1Cxx**
>
> **运行期：PDO / Process Image / 字节流**

只要你在脑中把这条线画清楚，
EtherCAT 的所有“看起来重复/奇怪”的设计，都会自动变得合理。

---

（文档结束）

