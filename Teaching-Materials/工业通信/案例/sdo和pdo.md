**SDO = 配参数、改配置、诊断用（慢、可靠）**
 **PDO = 实时控制、实时状态（快、周期性）**

| 维度     | **SDO**                    | **PDO**                       |
| -------- | -------------------------- | ----------------------------- |
| 全称     | Service Data Object        | Process Data Object           |
| 通信模型 | **点对点**（主站 ↔ 从站）  | **广播式 / 周期同步**         |
| 是否实时 | ❌ 非实时                   | ✅ 强实时                      |
| 数据大小 | 可变（任意对象字典条目）   | 固定（PDO 映射决定）          |
| 触发方式 | 主站**主动请求**           | 主站**每个周期自动发送/接收** |
| 典型用途 | 参数配置 / 模式设置 / 诊断 | 目标位置 / 实际位置 / 状态字  |

SDO 就像：

> 🔧 **维修人员 + 调参界面**

- 设置：控制模式（位置 / 速度）
- 设置：FreeRun / DC

不在实时回路里

PDO 就像：

> 🧠➡️🦾 **神经信号**

- 每 1ms / 2ms 发一次
- **不能丢、不能慢**

实时控制只认 PDO

## SDO

 **SDO 的典型使用场景**

- 上电后 **配置阶段**
- OP 之前
- 出问题时 **人工诊断**

```text
INIT → PRE-OP →（SDO 配置）→ SAFE-OP → OP
```

SDO 常见操作

```python
slave.sdo_write(0x6060, 0, struct.pack('<b', 8))   # 设置为 CSP 模式
slave.sdo_write(0x1C32, 1, struct.pack('<H', 0))  # FreeRun
slave.sdo_read(0x1001, 0)                         # 错误寄存器

```

常见 SDO 对象举例

| 对象              | 含义            |
| ----------------- | --------------- |
| `0x6060`          | Control Mode    |
| `0x6061`          | Mode Display    |
| `0x1001`          | Error Register  |
| `0x1018`          | Device Identity |
| `0x1C12 / 0x1C13` | PDO Mapping     |

 SDO 的**大坑**，不要在实时循环里用 SDO

```python
# ❌ 错误示例
while True:
    slave.sdo_write(0x607A, 0, target_pos)

```

**为什么？**

- SDO 有应答
- 会阻塞
- 直接打断 EtherCAT 周期
- 极易导致 **SafeOP 掉线**

## PDO

PDO 是实时控制的“唯一通道”

PDO 干三件事：

- **RxPDO（主 → 从）**
   👉 目标位置 / 控制字
- **TxPDO（从 → 主）**
   👉 实际位置 / 状态字
- **每周期自动传输**

RxPDO（发给执行器）

```
ControlWord
ControlMode
TargetPosX
TargetPosZ
```

TxPDO（执行器回传）

```
StatusWord
StatusMode
ActualPosX
ActualPosZ
```

pysoem 里的 PDO 使用方式（核心）

映射完成后：

```
# 写 PDO（控制）
slave.output = struct.pack(
    '<HHii',
    control_word,
    control_mode,
    target_x,
    target_z
)

# 读 PDO（状态）
status_word, mode, act_x, act_z = struct.unpack(
    '<HHii',
    slave.input
)
```

关键理解一句话：PDO ≠ 函数调用，而是“内存映射”.

写的是：

```
一块共享内存
```

EtherCAT 在后台：

```
按周期搬运这块内存
```

## SDO 和 PDO 在状态机中的“分工”

```nginx
INIT
 ↓
PRE-OP
  ├─ SDO：设置模式 / PDO 映射 / FreeRun
  ↓
SAFE-OP
  ├─ PDO：开始建立数据通路（但不能运动）
  ↓
OP
  ├─ PDO：实时控制 + 实时反馈

```

SDO 决定“能不能工作”

PDO 决定“怎么实时动”

## ✅ 推荐标准流程（pysoem）

```text
1. 扫描从站
2. PRE-OP
3. SDO：
   - 设置 Control Mode
   - 设置 FreeRun / DC
   - 设置限位 / 参数
4. 配置 PDO Mapping
5. SAFE-OP
6. OP
7. while True:
     - 写 RxPDO（轨迹）
     - 读 TxPDO（状态）

```

轨迹控制必须 PDO

FreeRun 更怕乱用 SDO

FreeRun 没有 DC 校准
 **任何阻塞 = 周期抖动 = 掉状态**

参数调试界面 ≠ 控制界面

- 参数：SDO（HMI / 调试）
- 控制：PDO（PLC / 实时任务）