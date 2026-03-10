



## **定义**

| 值         | 名称         | 含义一句话                               |
| ---------- | ------------ | ---------------------------------------- |
| **0x0200** | **DC Sync0** | 从站在 **Sync0 硬件中断**时采样/更新 PDO |
| **0x0300** | **DC Sync1** | 从站在 **Sync1 硬件中断**时采样/更新 PDO |

都是 **分布式时钟 DC 模式**，不是软件层的“周期”

DC = 所有从站共享一个纳秒级对齐的硬件时间轴

- 每个从站都有本地时钟
- 主站负责校准（offset + drift）
- 所有从站在 **同一时间点**触发动作

是 **Distributed Clocks**

1）Sync0 / Sync1 是什么东西？

- 是 **从站 EtherCAT 芯片输出的硬件中断信号**，
- 直接接到 MCU / FPGA，
- 精度：**亚微秒级**，

“从站自己的硬件定时器闹钟”。

2）Sync0

- **主同步信号**
- 绝大多数控制都用 Sync0
- 周期性触发（1ms / 500µs / 250µs …）

典型用途：

- 位置/速度环采样
- PDO 采样点

3） Sync1

- **辅助同步信号**
- 常用于：
  - PWM 相位对齐
  - ADC 采样偏移
  - 双缓冲切换

Sync1 往往：

- 相位相对 Sync0 有 offset
- 用得远少于 Sync0

***

现在看到的是 **0x1C32（SM output parameter）**：

```
0x1C32:01 = 0x0200
```

意思是：RxPDO（主站 → 从站）的采样 / 生效时刻，由 **Sync0 硬件中断**决定

。同理：

```
0x1C32:01 = 0x0300
```

由 **Sync1 硬件中断**决定

注意： 这不是“主站多快发一次”， 而是 **“从站什么时候‘用’这份 PDO”**。

### Local Clock（本地时钟）

定义：Local Clock 是每个 EtherCAT 从站 ESC 内部的 64 位硬件计数器。

它是一个持续递增的时间计数器，用于：DC同步、Sync0 / Sync1 触发、精确时间戳；

| 特性     | 说明                                 |
| -------- | ------------------------------------ |
| 位宽     | 64 bit                               |
| 单位     | 1 ns                                 |
| 递增方式 | 硬件计数                             |
| 所在位置 | ESC（EtherCAT Slave Controller）内部 |

可以理解为：LocalClock = 当前从站自己的时间

例如：

Slave1 LocalClock = 12500000000 ns
Slave2 LocalClock = 12500000080 ns
Slave3 LocalClock = 12499999940 ns

每个从站都有一个自己的 LocalClock。

### Reference Clock（参考时钟）

定义：Reference Clock 是整个 EtherCAT 网络的“时间基准”。

通常是：第一个支持 DC 的从站，被选为 **Reference Clock Slave**。

所有其他从站都需要和它同步。ReferenceClock = ReferenceSlave.LocalClock

例如：ReferenceClock = Slave1.LocalClock。

为什么不用主站时钟？原因：EtherCAT 是 **on-the-fly 处理帧**。如果用主站时钟：网络传播延迟无法准确测量，而用从站：ESC 可以 **在硬件层直接打时间戳**。精度能达到：< 100 ns.

### System Time Difference

定义：System Time Difference = LocalClock - ReferenceClock

| 从站   | LocalClock | ReferenceClock | Difference |
| ------ | ---------- | -------------- | ---------- |
| Slave1 | 1000000000 | 1000000000     | 0          |
| Slave2 | 1000000050 | 1000000000     | +50ns      |
| Slave3 | 999999940  | 1000000000     | -60ns      |

这个值表示当前从站时钟相对于参考时钟的误差。例如：+50ns  → 从站快50ns；-60ns  → 从站慢60ns；

### 同步检查

同步流程：

Step1 测量传播延迟

主站计算：propagation delay

例如：Slave2 延迟 = 200ns，Slave3 延迟 = 350ns；

Step2 写 offset：主站向从站写入：DC offset；寄存器：0x0920；

写入后：CorrectedClock = LocalClock + offset

Step3 判断是否同步

ESC计算：SystemTimeDifference = CorrectedClock - ReferenceClock

如果：|difference| < threshold

例如：threshold = 100ns，则：DC synchronized = true

### 寄存器位置（ESC）

关键寄存器：

| 寄存器                 | 地址       | 作用       |
| ---------------------- | ---------- | ---------- |
| System Time            | 0x0910     | 当前DC时间 |
| System Time Offset     | 0x0920     | offset补偿 |
| System Time Difference | 0x092C     | 时钟差     |
| DC Status              | 0x0910 bit | 同步状态   |

**一个直观例子**

假设：Reference clock = 1000000000 ns

Slave2：LocalClock = 1000000200 ns

说明：Slave2 快 200ns

主站写：offset = -200ns

修正后：CorrectedClock = 1000000000 ns

此时：SystemTimeDifference = 0

同步成功。

EtherCAT 能做到 ns 级，关键原因：时间戳在 ESC 硬件层产生。不是：CPU、OS、driver，而是：EtherCAT PHY → ESC → timestamp，延迟只有：几十 ns，

很多人误以为：SystemTimeDifference = 两次测量的差。其实不是。它是：某个从站的 clock与reference clock之间的差。

System Time Difference 并不是“传播误差”本身，而是 “当前从站时间与参考时钟之间的剩余误差”。传播延迟只是用来**计算补偿量（offset）**的一部分。

### Propagation Delay

在 EtherCAT DC 初始化阶段，主站先计算每个从站到参考时钟的**网络传播延迟**：

Delayslave，这个 delay 包含：PHY 延迟，网线传播时间，ESC forwarding delay，然后主站写入 **offset compensation**：CorrectedClock=LocalClock+Offset    ； Offset 的作用是：把网络传播时间造成的**时间偏移**补偿掉。此时理论上：CorrectedClockslave=ReferenceClock。但这只是 **初始化对齐**。

### System Time Difference 检查

寄存器：0x092C  System Time Difference  

定义SystemTimeDifference=CorrectedClock−ReferenceClock

它反映的是：当前时刻从站时钟与参考时钟的实际偏差；也就是同步后的**残余误差**。

即使传播延迟补偿正确，时钟仍然会漂移。每个 ESC 的 LocalClock 来源是：25 MHz / 50 MHz / 100 MHz crystal oscillator；晶振误差通常：

| 类型     | 精度    |
| -------- | ------- |
| 普通晶振 | ±50 ppm |
| 工业级   | ±25 ppm |
| TCXO     | ±5 ppm  |

例如：

Reference clock = 100 MHz
Slave clock = 100 MHz × (1 + 30 ppm)

1 秒后误差：1s×30ppm=30µs

这远远超过 EtherCAT 的同步要求。所以必须持续检测：SystemTimeDifference；如果差值太大，说明：时钟漂移，同步丢失，DC配置错误；

System Time Difference 不只包含传播误差：它包含的是：SystemTimeDifference=PropagationError+ClockDrift+OffsetError+Jitter；传播误差只是其中一部分。传播延迟在初始化阶段就已经补偿了。

 时钟频率不是完全一致。EtherCAT **不会强制让所有从站频率完全相同**。而是采用：Reference clock disciplining。主站周期性执行：Drift compensation。通过写：DC offset，慢慢拉齐时钟。类似于：PTP (IEEE1588)，NTP clock discipline。但 EtherCAT 精度更高。

DC同步实际上有两个层面，

第一层：相位同步（offset）。解决：传播延迟，使所有从站在某一时刻时间一致。

第二层：频率同步（drift）；解决：晶振频率误差，通过持续修正 offset。

从站在进入 OP 之前会检查：|SystemTimeDifference| < threshold，典型阈值：100 ns ~ 1 µs；如果超过：DC sync lost。从站会拒绝进入 OP。这是为了保证：Sync0 / Sync1 触发时间一致。否则伺服控制会错位。

传播延迟测量解决：空间问题（network delay）；

System Time Difference；检测：时间同步状态，包括：offset误差，clock drift，jitter，未补偿延迟。

Propagation Delay 用于计算 offset；System Time Difference 用于判断同步是否仍然成立。

## DC 一定要求主站“配套支持”？

DC 模式下，OP 条件里 **多了一整套约束**：

- 主站必须：
  - 启用 DC
  - 分配 DC reference clock
  - 配置 Sync0/Sync1 周期
- 从站必须：
  - 支持 DC
  - 正确锁定 DC
  - 上报 DC 状态 OK

 **只要有一个环节没对上，SAFE-OP → OP 直接失败**，必然进不了 OP”。

### 必须 DC 的场景（否则就错）

- 多轴伺服（插补 / 同步）
- 激光扫描 / 飞拍
- 高速 IO 同步
- 多执行器严格相位一致

这些场景要求：

> **“所有从站在同一纳秒时间点动作”**

### 不需要 DC 的场景

- 单执行机构
- 单 / 双轴慢速运动
- Windows + Python
- 非实时主站
- 只关心“能稳稳跑”

 DC 在这里是**风险源**，不是收益点。

## 对照表

| 模式         | 1C32 值    | 同步源   | 复杂度 | 稳定性 |
| ------------ | ---------- | -------- | ------ | ------ |
| FreeRun      | 0x0000     | 无       | ⭐      | ⭐⭐⭐⭐   |
| SM Event     | 0x0100     | 帧到达   | ⭐⭐     | ⭐⭐⭐    |
| **DC Sync0** | **0x0200** | 硬件时钟 | ⭐⭐⭐⭐⭐  | ⭐⭐⭐⭐⭐  |
| **DC Sync1** | **0x0300** | 硬件时钟 | ⭐⭐⭐⭐⭐  | ⭐⭐⭐⭐⭐  |

## DC实现方式

EtherCAT网络建立统一硬件时钟（纳秒级），从站按统一时钟触发控制周期（Sync0），主站按统一时钟发送PDO

关键新增组件：DC Clock（分布式时钟）；Sync0 / Sync1（硬件触发信号）；

DC模式总体结构图

```
EtherCAT Master
       │
       ▼
Reference Clock Slave（第一个支持DC的从站）
       │
       ▼
所有从站同步到这个clock
       │
       ▼
Sync0信号触发控制周期
```

### 步骤 1：确认从站支持 DC

检查 ESI 文件是否有：

```xml
<Dc>
  <OpMode>
    <Name>DC-Sync</Name>
  </OpMode>
</Dc>
```

如果没有：→ 从站不支持 DC

### 步骤 2：主站启用 DC（pysoem）

pysoem 提供函数：

```python
master.config_dc()
```

作用：扫描所有从站、选择 reference clock、计算 propagation delay、同步所有从站 clock；

这是 DC 初始化的核心步骤。

必须在：

```python
master.config_init()
master.config_map()
```

之后调用。

正确顺序：

```python
master.open(ifname)

master.config_init()

master.config_map()

master.config_dc()   # 关键步骤

master.state = pysoem.SAFEOP_STATE
master.write_state()
master.state_check(pysoem.SAFEOP_STATE, timeout)
```

### 步骤 3：配置 Sync0 周期（关键）

从站需要知道：周期是多少.例如：1 ms.这通常通过：

```python
slave.dc_sync(act=True, sync0_cycle_time_ns, sync0_shift_time_ns)
```

例如：

```
slave.dc_sync(True, 1_000_000, 0)
# 表示:Sync0周期 = 1ms;告诉 ESC：按DC clock 每1ms触发一次Sync0
```

### 步骤 4：主站按周期发送 processdata

从站会：等待 Sync0 才执行控制周期,不是随便什么时候执行。

#### ESC 内部发生变化

```
ESC 接收 EtherCAT clock
ESC 产生 Sync0 信号
MCU 被 Sync0 中断触发执行控制周期
```

结构变为：(硬件同步控制。)

```
EtherCAT clock
       │
       ▼
      ESC
       │
       ▼
Sync0 interrupt
       │
       ▼
MCU control loop
```

```python
send_processdata()
receive_processdata()
```

作用变为：提供下一个周期的数据,而不是：触发控制周期,控制周期现在由：Sync0触发。

时序图

```
DC clock: |----|----|----|----|

Sync0:    ↑    ↑    ↑    ↑

Slave:    exec exec exec exec

Master:   send send send send
```

DC模式下 ESC 会额外检查：1、DC clock 是否同步；2、Sync0 是否稳定；3、clock drift 是否在范围内；如果不同步：从站无法进入 OP。

###  pysoem DC 示例

```python
master.open(ifname)

master.config_init()

master.config_map()

master.config_dc()  # 启用DC

for slave in master.slaves:
    slave.dc_sync(True, 1_000_000, 0)  # 1ms

master.state = pysoem.SAFEOP_STATE
master.write_state()
master.state_check(pysoem.SAFEOP_STATE, timeout)

master.state = pysoem.OP_STATE
master.write_state()
master.state_check(pysoem.OP_STATE, timeout)

while True:
    master.send_processdata()
    master.receive_processdata(2000)
```

从 FreeRun 切换 DC 的最小修改总结

现有代码基础上，增加：

```python
master.config_dc()

for slave in master.slaves:
    slave.dc_sync(True, cycle_ns, 0)
```

### 主站周期

在 DC 模式下，主站仍然可以有自己的周期，但这个周期必须与 EtherCAT DC 时钟对齐，否则就失去 DC 的意义。

在 DC 模式中，整个 EtherCAT 网络有一个统一时间：

- EtherCAT Distributed Clock
- 单位：纳秒
- 精度：< 100ns

这个 clock 来自：Reference Clock Slave（第一个支持 DC 的从站）；所有从站都会同步到这个 clock。整个系统唯一真实时间基准，不是主站时间。不是 Linux 时间。

从站周期：完全由 DC clock 控制，ESC 会每 1ms 精确产生 Sync0：MCU 控制周期完全由这个 Sync0 触发。不是由主站触发。

主站在 DC 模式中的角色变化（关键）

```
主站 send_processdata()
↓
ESC 接收数据
↓
等待下一个 Sync0
↓
MCU 才使用这些数据
```

也就是说：主站发送不是触发执行。Sync0 才是触发执行。

主站必须“预测”Sync0并提前发送数据，因为：Sync0 是固定时间点。例如：Sync0 at 1000 ms，主站必须在：999 ms，之前把 PDO 写入 ESC。否则错过周期。所以主站必须有周期（但不是自由周期），主站周期：必须 ≈ Sync0周期。例如：Sync0：1ms；主站循环：也必须 ≈ 1ms；否则：从站会重复使用旧数据。

DC模式下主站周期的本质：不是：主站决定周期。而是：主站跟随 DC clock 周期；可以理解为：DC clock → 主站周期；DC clock → 从站周期；不是：主站周期 → 从站周期

#### DC模式完整时序图（真实工业时序）

```
DC clock:
|----|----|----|----|

Sync0:
↑    ↑    ↑    ↑

Slave MCU:
exec exec exec exec

Master must send before Sync0:
 send send send send
```

主站只是提供数据。从站执行由 Sync0 决定。

真正“严格DC同步”的主站会读取DC时间，ESC 有寄存器：

- 0x0910
- System Time

主站可以读取：当前DC时间，然后：精确等待下一个周期。这叫：DC synchronized master。SOEM支持这种机制。

pysoem 默认行为

```python
while True:
    send_processdata()
    receive_processdata()
    sleep(0.001)
```

是：近似同步；不是：严格DC同步；但工程上通常够用。

| 项目             | FreeRun    | DC                |
| ---------------- | ---------- | ----------------- |
| 主站周期         | 任意       | 必须≈Sync0周期    |
| 从站周期         | 本地timer  | Sync0触发         |
| 主站是否决定周期 | 是         | 否                |
| 真正时间基准     | 无统一基准 | EtherCAT DC clock |

如果主站周期 < Sync0 周期，从站不会“执行更快”，而是只会在每个 Sync0 时刻使用“当时最新的一份 PDO 数据”。主站发得再快，从站执行频率仍然严格等于 Sync0 周期。在 DC 模式：MCU 控制周期 = Sync0 周期；不是：MCU 控制周期 = 主站 send_processdata 周期，Sync0 才是唯一执行触发源。

ESC 内部只有“一份 RxPDO buffer”（关键点），ESC 内部结构：

```
ESC DPRAM

RxPDO buffer   ← 主站写
TxPDO buffer   → 主站读
```

不是 FIFO 队列。不是队列。只有：一份最新数据。新数据会覆盖旧数据。假设 Sync0 = 1ms，主站周期 = 0.2ms

时间轴：

```
时间 →

Master send:  0.0 0.2 0.4 0.6 0.8 1.0

ESC RxPDO:    A   B   C   D   E   F

Sync0:                      ↑
                           MCU读取
```

MCU 在 Sync0 时刻读取的是：E。不是：A B C D E。因为 buffer 只有一份。之前的 A B C D 都被覆盖了。执行频率不会改变，尽管主站发了 5 次：A B C D E；MCU 只执行 1 次：执行 E。执行周期仍然是：1ms。这叫做“latest sample principle”（工业控制标准行为）：ESC 保证：MCU 永远使用 Sync0 时刻的最新PDO。不会执行多次。不会执行中间数据。

TxPDO 的行为也是一样的。假设：Sync0 = 1ms，主站读取周期 = 0.2ms。时间轴：

```
Sync0:       ↑         ↑
MCU更新pos:  P1        P2

Master read: 0.2 0.4 0.6 0.8 1.0
```

读取结果：P1 P1 P1 P1 P2；不会：P1 P2 P3 P4；因为 MCU 只在 Sync0 更新 TxPDO。

从站 MCU 的真实执行逻辑（DC模式），MCU 不会：

```
while(true)
{
   if(new RxPDO)
       execute();
}
```

而是：Sync0 是唯一触发源。

```c
on Sync0 interrupt
{
   read RxPDO buffer;
   execute control loop;
   write TxPDO buffer;
}
```

如果：Master周期 < Sync0周期,ESC行为：不断接收新RxPDO、不断覆盖RxPDO buffer、在Sync0时刻提供最新一份给MCU。不会报错。不会加速。不会执行多次。

主站周期更快的优点：保证 Sync0 时刻总有最新数据，降低控制延迟。缺点：增加CPU负载，增加EtherCAT带宽使用。但不会破坏同步。

工程推荐配置（重要）最佳实践：Master周期 ≈ Sync0周期，或Master周期 ≤ Sync0周期

工业EtherCAT官方行为总结（标准定义）：

```
RxPDO:
last-write-wins

TxPDO:
updated only at Sync0
```

如果主站周期和 Sync0 周期不同步，随着时间推移，相位漂移会不会导致某些 Sync0 周期之间出现 2 次甚至多次 buffer 更新？

会出现某些 Sync0 周期之间有 2 次更新，有些只有 1 次更新，但 ESC 永远只保留“最后一次”，不会累计执行。

ESC DPRAM:  RxPDO buffer   ← 只有一份；行为是：新写入 → 覆盖旧值；不是：新写入 → 排队等待执行；所以：即使主站写了 100 次，Sync0 到来时：MCU 只读取最后一次

假设：Sync0 周期：Tsync = 1.000 ms；主站周期：Tmaster = 0.600 ms；不是整数倍。时间轴：

```
时间(ms):

Sync0:     0.0     1.0     2.0     3.0     4.0

Master:    0.0   0.6   1.2   1.8   2.4   3.0   3.6   4.2
```

观察每个 Sync0 前的更新次数：

| Sync0时刻 | 最近更新 |
| --------- | -------- |
| 1.0       | 0.6      |
| 2.0       | 1.8      |
| 3.0       | 3.0      |
| 4.0       | 3.6      |

在某些周期内：

Sync0 1.0 → 更新次数 = 1
Sync0 2.0 → 更新次数 = 2
Sync0 3.0 → 更新次数 = 2
Sync0 4.0 → 更新次数 = 1

但不会“累计”因为 ESC buffer 行为是：

write A
write B   ← 覆盖 A
write C   ← 覆盖 B
Sync0     ← MCU读取C

不会：Sync0执行A B C；只执行：Sync0执行C；所以不会产生“多执行”

“累计更新”在 EtherCAT 中根本不存在，真正会发生的现象叫“采样抖动”（sampling jitter），Sync0 at 1.0 ms，最近 PDO 更新 at 0.6 ms，延迟：0.4 ms，下一个：Sync0 at 2.0 ms，最近 PDO 更新 at 1.8 ms，延迟：0.2 ms，再下一个：Sync0 at 3.0 ms，最近 PDO 更新 at 3.0 ms，延迟：≈0 ms，这就是：control input jitter，但：执行周期仍严格：

ESC 内部不会出现“双缓冲累计”

```
RxPDO buffer   ← always overwritten
Sync0 event    ← read current value
```

没有：queue

真正危险的不是“累计”，而是“延迟变大”，最坏情况：如果主站周期接近 Sync0 周期但略慢：例如：Sync0 = 1.0 ms、Master = 1.1 ms，某些 Sync0 会使用：1.0 ms old data，控制延迟增加。但不会累计执行。

工业 EtherCAT 主站要同步 DC clock就是为了避免这种相位漂移。专业主站会：读取 DC clock：ESC register 0x0910；然后：精确等待：next Sync0 - offset，发送 PDO。这样：PDO 更新总是在 Sync0 前固定时间，没有抖动。

主站发送频率高于 Sync0 不会导致 PDO 累计，因为 ESC 只保留最新值；但会导致 Sync0 采样点相对于主站发送时刻产生相位漂移，从而产生采样延迟抖动，而不是累计执行。

## 触发时钟从哪里来？为什么所有从站都能完全同步？

、EtherCAT DC 的本质：网络内建立一个“唯一全局时钟” 在 DC 模式下，EtherCAT 网络内部会产生一个：

- 全局统一时间（Global EtherCAT Time）
- 单位：纳秒
- 精度：< 100 ns

这个时间存在于：每个支持 DC 的 ESC 芯片内部，寄存器：0x0910（System Time）；每个从站 ESC 都有一个本地 clock counter：64-bit nanosecond counter；

问题是：如何让所有从站 clock 一样？答案是：主站会选定一个从站作为 Reference Clock，然后把所有其他从站校准到它。

### Reference Clock ？

默认规则：EtherCAT 拓扑中第一个支持 DC 的从站

例如：

```
Master
  │
  ├── Slave1  ← Reference Clock
  ├── Slave2
  ├── Slave3
```

Slave1 成为：DC Reference Clock，它的 clock 是“基准”。

### 主站同步所有从站的 clock？

这个过程叫：Clock synchronization via delay compensation

主站执行：master.config_dc()

内部发生的事情：

#### 步骤 1：读取每个从站 clock

主站读取：

```text
Slave1 clock = 1000000000 ns
Slave2 clock = 1000000350 ns
Slave3 clock = 999999800 ns
```

发现：不一样

#### 步骤 2：测量 propagation delay（传播延迟）

EtherCAT 使用特殊报文测量：Master → Slave1 → Slave2 → Slave3 → Master

计算：每个从站距离 Reference Clock 的传播延迟

例如：

```text
Slave1 delay = 0 ns
Slave2 delay = 300 ns
Slave3 delay = 800 ns
```

#### 步骤 3：写入 offset 补偿

主站写入每个从站 ESC：Clock offset register

例如：

```text
Slave2 offset = -350 ns
Slave3 offset = +200 ns
```

使得：

```text
Slave2 corrected clock = Reference clock
Slave3 corrected clock = Reference clock
```

现在：所有从站 clock 完全一致

误差：< 100 ns

### Sync0 是如何产生的？

现在所有从站 clock 相同：

假设：Global clock = 0 ns

调用：slave.dc_sync(True, 1_000_000, 0)

意思是：每 1,000,000 ns 产生 Sync0

ESC 内部硬件逻辑：

```text
if (system_time % sync0_cycle == 0)
    generate Sync0 interrupt
```

所以：

```text
clock = 0 ns      → Sync0
clock = 1,000,000 → Sync0
clock = 2,000,000 → Sync0
clock = 3,000,000 → Sync0
```

因为所有从站 clock 完全一样：所有从站同时产生 Sync0

误差：< 100 ns

### Sync0 是硬件中断，不是软件事件

ESC 内部：

```text
DC clock
   │
   ▼
compare with sync0 cycle
   │
   ▼
generate hardware interrupt
   │
   ▼
MCU control loop starts
```

不是：软件轮询而是：硬件 comparator所以非常精确。

### 为什么 EtherCAT 能做到这么精确？

因为 EtherCAT 使用：on-the-fly processing

报文经过每个 ESC 时：ESC 硬件直接读取写入 clock：

```text
不经过 MCU
不经过操作系统
```

全部在：硬件层完成延迟极低。

**Sync0 抖动能做到 <50 ns**，核心原因是：触发定时完全在从站 ESC 硬件内部完成，而不是依赖网络报文或 CPU 软件调度。普通实时网络（如 UDP、Modbus-TCP、甚至普通以太网控制）做不到这一点，主要差在 **触发机制的位置和时钟同步精度**。

####  EtherCAT Sync0 的触发机制

在 **DC 模式**下，每个从站 ESC 内部有一个 **Compare Unit（比较器）**。工作方式：1，所有从站的 **DC clock 已经同步**；2，每个从站设置一个 **Sync0 触发时间**。

寄存器：

| 寄存器           | 地址   | 作用           |
| ---------------- | ------ | -------------- |
| Sync0 Start Time | 0x0990 | 第一次触发时间 |
| Sync0 Cycle Time | 0x09A0 | 周期           |

ESC 内部执行逻辑：if LocalClock==Sync0Time⇒generate Sync0

也就是：DC clock → 硬件比较器 → Sync0 输出。完全不经过 CPU。

#### 抖动很小

抖动来源通常有三类：

| 来源         | 是否存在 |
| ------------ | -------- |
| 网络延迟     | 不影响   |
| 操作系统调度 | 不参与   |
| CPU执行时间  | 不参与   |

因为 Sync0 是：ESC hardware timer；硬件计数器精度：1 ns；比较器延迟：10~20 ns；所以最终抖动：< 50 ns；

#### Sync0 实际触发流程

假设：Sync0 cycle = 1 ms；Start time = 10,000,000 ns；从站内部逻辑：LocalClock = 10,000,000 → Sync0 trigger，LocalClock = 11,000,000 → Sync0 trigger，LocalClock = 12,000,000 → Sync0 trigger，即使主站网络有 jitter：±100 µs，也不会影响 Sync0。因为触发是 **本地时钟决定的**。

普通实时网络一般是这样触发控制周期：

```
Master send frame
↓
Slave receive
↓
CPU interrupt
↓
task scheduling
↓
control loop
```

抖动来源：

| 来源         | 典型值    |
| ------------ | --------- |
| 网络延迟     | 1–100 µs  |
| 网卡中断     | 5–20 µs   |
| 操作系统调度 | 10–100 µs |
| CPU任务切换  | 5–50 µs   |

总抖动：几十 µs，比 EtherCAT 大 **1000 倍**。

EtherCAT 的关键设计：EtherCAT 把 **控制触发**从网络中剥离出来：普通网络：network → trigger；EtherCAT：network → 同步时钟，clock → trigger；也就是说：网络只负责同步时间，真正触发控制的是：hardware clock compare。

#### 直观对比

| 技术        | 触发方式         | 抖动     |
| ----------- | ---------------- | -------- |
| UDP         | packet arrival   | 100 µs   |
| Modbus-TCP  | packet arrival   | 100 µs   |
| CAN         | arbitration      | 10–50 µs |
| PROFINET RT | software cycle   | 10 µs    |
| PTP         | software timer   | 1–10 µs  |
| EtherCAT DC | hardware compare | <50 ns   |

Sync0 对伺服很重要：伺服系统要求：多轴采样同步；例如：8轴伺服，cycle = 1 ms；如果抖动：50 µs。会导致：采样时间不同。结果：位置误差，振动。而 EtherCAT：<50 ns。几乎完全同步。

EtherCAT Sync0 抖动极小的原因有三个：1，Distributed Clock 同步精度高（<100 ns）；2，触发在 ESC 硬件比较器中完成；3， **触发不依赖网络报文或 CPU**。所以：EtherCAT 的同步机制本质是 **“时间同步 + 本地硬件触发”**。

### DC 同步过程完整流程图

```text
Step 1: Master chooses reference clock

Master
  │
  ├── Slave1 ← reference clock
  ├── Slave2
  └── Slave3


Step 2: Master measures propagation delay


Step 3: Master writes clock offset


Slave1 clock = 1000000000 ns
Slave2 clock = 1000000000 ns
Slave3 clock = 1000000000 ns


Step 4: Enable Sync0


Slave1 Sync0 at t=1ms
Slave2 Sync0 at t=1ms
Slave3 Sync0 at t=1ms
```

### 从站 MCU 如何使用 Sync0？

ESC 输出：Sync0 signal

连接到 MCU：ESC → MCU interrupt pin

MCU 执行：

```c
interrupt Sync0()
{
    read RxPDO
    control motor
    write TxPDO
}
```

所以：所有从站同时执行控制周期

### DC 同步精度

典型：< 100 ns

最优：< 20 ns

远远优于：Linux timer（μs级）

### 主站是否是 clock source？

不是。主站：不是 clock source

clock source 是：Reference Slave

主站只是：synchronizer

EtherCAT DC 的触发时钟来自：Reference Clock Slave 的 ESC clock

主站通过：

```text
测量传播延迟
写 offset
校准所有从站 clock
```

使得：所有 ESC clock 完全一致然后每个 ESC：用硬件 comparator 产生 Sync0；从而实现：全网络同步控制周期

这是 EtherCAT DC 最核心、也是最容易被误解的两个动作。

## “校准频率”和“校准相位”

假设有 4 块手表：

| 手表   | 当前时间    | 走速 |
| ------ | ----------- | ---- |
| Slave1 | 10.000000 s | 正常 |
| Slave2 | 10.000200 s | 稍快 |
| Slave3 | 9.999800 s  | 稍慢 |
| Slave4 | 10.000352 s | 稍快 |

问题有两个：

问题1：时间不一样（相位不同）

Slave2：

```text
比 Slave1 快 200ns
```

Slave3：

```text
比 Slave1 慢 200ns
```

这个叫：

```text
相位误差（phase offset）
```

问题2：走速不一样（频率不同）

Slave2：

```text
每秒多走 1ns
```

Slave3：

```text
每秒少走 1ns
```

这个叫：

```text
频率误差（frequency drift）
```

如果不处理：

```text
时间会越来越不一致
```

EtherCAT DC 必须解决两个问题

DC做两件事：

```text
① 校准相位
② 校准频率
```

### 校准相位（Phase alignment）

目标：

```text
让所有从站“当前时间”一致
```

例如：

Slave1：

```text
10.000000 s
```

Slave2：

```text
10.000200 s
```

主站写 offset：

```text
offset = -200ns
```

Slave2 修正后：

```text
10.000200 - 200ns = 10.000000 s
```

现在：

```text
所有从站时间一致
```

这叫：

```text
Phase alignment
```

#### EtherCAT 中“相位校准”在 ESC 内部怎么实现？

每个 ESC 有寄存器：

```text
System Time = Local Clock + Offset
```

主站写：

```text
Offset register
```

ESC 自动修正。

不是改变计数速度。

只是：

```text
改变显示时间
```

### 校准频率（Frequency lock）

即使现在时间一致：

```text
Slave1 = 10.000000 s
Slave2 = 10.000000 s
```

但如果 Slave2 的晶振稍快：

```text
1秒后：

Slave1 = 11.000000 s
Slave2 = 11.000001 s
```

又不同步了。

所以必须：

```text
让 clock 走速一致
```

这叫：

```text
Frequency lock
```

#### EtherCAT 如何锁定频率？

ESC 有硬件：

```text
DC PLL（Phase Locked Loop）
```

ESC 会不断：

```text
测量 reference clock
比较本地clock
微调本地clock频率
```

类似：

```text
GPS同步时钟
```

ESC 自动完成。

不需要 MCU 参与。

### EtherCAT DC 同步完整过程（真实发生）

主站执行：

```python
master.config_dc()
```

内部发生：

#### 步骤 1：选择 reference clock

```text
Slave1
```

作为基准。

#### 步骤 2：测量延迟

得到：

```text
Slave2 delay = 200ns
Slave3 delay = 256ns
Slave4 delay = 352ns
```

#### 步骤 3：写 offset（相位校准）

写入：

```text
Slave2 offset = -200ns
Slave3 offset = -256ns
Slave4 offset = -352ns
```

现在：

```text
System Time 完全一致
```

#### 步骤 4：启动频率锁定（PLL）

ESC 自动：

```text
微调本地晶振频率
使其跟随 reference clock
```

长期误差：

```text
< 100ns
```

所有从站：

```text
System Time 完全一致
```

例如：

```text
Slave1 = 1000000000 ns
Slave2 = 1000000000 ns
Slave3 = 1000000000 ns
Slave4 = 1000000000 ns
```

然后：

```text
Sync0 在 system time = 1ms
```

所有从站：

```text
同时触发 Sync0
```

误差：

```text
< 100ns
```

### 用图解释“频率锁定”和“相位校准”

未校准：

```text
time →

Slave1:  |----|----|----|
Slave2:   |----|----|----|
Slave3: |----|----|----|
```

相位校准后：

```text
Slave1:  |----|----|----|
Slave2:  |----|----|----|
Slave3:  |----|----|----|
```

频率锁定后：

长期也不会漂移。

除草机器人伺服的真实行为

DC开启后：

伺服1：

```text
Sync0 = 1.000000 ms
```

伺服2：

```text
Sync0 = 1.000000 ms
```

伺服3：

```text
Sync0 = 1.000000 ms
```

误差：

```text
< 100ns
```

完全同步。

EtherCAT DC 同步包含：

```text
Phase alignment:
校准“当前时间”

Frequency lock:
校准“时间流逝速度”
```

最终：

```text
所有ESC clock完全一致
```

相位校准：

```text
让所有从站“现在几点”一致
```

频率锁定：

```text
让所有从站“每秒走多少”一致
```



## 如果最远从站的传播延迟或偏差已经接近甚至超过 Sync0 周期，会发生什么？


分三种情况讨论——这是 EtherCAT 实际规范里的真实行为。先明确一个核心事实：DC 设计目标是“相位对齐”，不是“补偿无限延迟”

EtherCAT DC 可以补偿：

```text
传播延迟（propagation delay）
时钟相位偏移（phase offset）
频率漂移（frequency drift）
```

但有一个前提：传播延迟必须远小于 Sync0 周期

否则：无法保证确定性控制

------

### 情况1：传播延迟 < Sync0周期（正常情况）

例如：

```text
Sync0周期 = 1 ms = 1,000,000 ns

传播延迟：

Slave1 = 0 ns
Slave2 = 200 ns
Slave3 = 256 ns
Slave4 = 352 ns
```

最大延迟：352 ns << 1,000,000 ns

DC完全可以补偿。

所有从站：Sync0 at t = 1.000000 ms

误差：< 100 ns

这是标准正常情况。

### 情况2：传播延迟接近 Sync0周期（危险情况）

例如：

```text
Sync0周期 = 1 ms

Slave delay = 950,000 ns
```

补偿后：ESC仍可同步，但会出现：主站必须提前发送 PDO

否则：从站会错过 Sync0。但 DC 仍然可以工作。

只是：系统裕量非常小

工业上不推荐。

### 情况3：传播延迟 ≥ Sync0周期（关键情况）

例如：

```text
Sync0周期 = 1 ms

Slave delay = 1.2 ms
```

此时：DC 无法正常工作。

原因是：

ESC 的 Sync0 comparator 逻辑：

```text
trigger Sync0 when:

System Time == Sync0 start time + N × cycle time
```

如果 delay ≥ cycle time，

就会出现：Sync0触发点已经过去

从站会：错过触发  或：触发错误周期

### ESC 的实际行为（重要）

ESC会检测：

```text
Sync window violation
DC synchronization error
```

表现为：

- 从站无法进入 OP
- AL Status Code 报错
- 或进入 SAFE-OP + ERROR

典型错误：

```text
0x2D: Sync error
0x1A: DC synchronization error
```

### EtherCAT 如何防止这种情况？

DC 同步过程（config_dc）会测量：

```text
propagation delay
```

如果 delay 太大：主站不会启用 DC。或：从站无法进入 OP。

### 实际 EtherCAT 网络传播延迟有多大？

EtherCAT 延迟非常小：

典型：每个从站延迟 ≈ 300 ns，100 个从站：delay ≈ 30 µs，远小于：1 msEtherCAT 最大支持：> 1000 从站仍远小于控制周期。

### 真正可能出问题的不是 propagation delay，而是 clock drift

如果从站 clock drift 太大：ESC PLL 无法锁定。

ESC 会报：DC not synchronized，无法进入 OP。

### EtherCAT DC 的保护机制

ESC 内部有：

```text
Sync monitor
PLL lock monitor
DC deviation monitor
```

如果偏差超过阈值：

ESC自动：

```text
disable Sync0
report error
prevent OP state
```

保证安全。

### 工程上“最大允许偏差”的真实数量级

典型伺服驱动：允许：< 10% of cycle time

例如：

```text
cycle = 1ms

max acceptable error ≈ 100µs
```

而 EtherCAT 实际误差：< 1µs，远低于限制。

如果最远从站偏离超过 Sync0周期：

会发生：

```text
1. DC synchronization fail

2. 从站无法进入 OP状态

或

3. ESC报告DC error

或

4. Sync0触发错误周期（极端情况）
```

系统无法正常运行。

 EtherCAT 几乎不会发生这种情况？因为：EtherCAT 是：on-the-fly processing。传播延迟：极低

例如：100个从站：≈ 30 µs远小于：1 ms。

典型：从站数：2–6个，delay ≈ 1–2 µs；Sync0：1 ms，裕量：500×以上，完全安全。

如果传播延迟 ≥ Sync0周期：EtherCAT DC 无法同步，从站无法进入 OP，系统进入错误状态。但实际 EtherCAT 网络传播延迟远小于周期，这种情况在工程上几乎不会发生。

## EtherCAT 在 100 个从站的情况下，同步精度仍然可以保持在 <100 ns

从站越多 → 网络越长 → 延迟越大 → 同步误差应该越大。但 EtherCAT 的同步精度 **基本不随从站数量增加而明显恶化**，100 个从站仍能保持 **<100 ns**。原因在于它的 **同步模型不是“逐级同步”，而是“统一参考时钟 + 传播延迟补偿”**。

### EtherCAT 不是“级联同步”

很多网络（例如某些 PTP 或软件同步）是这样：Master → Slave1 → Slave2 → Slave3

同步误差：

```
Slave1 error
Slave2 error = Slave1 error + propagation error
Slave3 error = Slave2 error + propagation error
```

误差 **逐级累积**。

EtherCAT 不是这样。所有从站都直接同步到：eference Clock

结构：

```
Master
   ↓
Reference Slave (clock master)
   ↓
Slave2
   ↓
Slave3
   ↓
Slave4
```

但同步逻辑是：SlaveN ↔ ReferenceClock，不是：SlaveN ↔ SlaveN-1。所以误差 **不会链式累积**。

### 主站测量的是“绝对传播延迟”

在 DC 初始化时，主站计算：Delay(reference → slave_i)；而不是：Delay(slave_i → slave_i+1)。所以每个从站得到的是 **相对于参考时钟的绝对延迟补偿**。

数学表达：$T_{slave_i} + Offset_i = T_{reference}$.其中：$Offset_i = -Delay_{reference \rightarrow slave_i}$.这一步把 **网络传播延迟完全消掉**。

### 延迟是可预测且稳定的

EtherCAT 网络有两个关键特性：

1）on-the-fly forwarding

帧经过 ESC 时：PHY → ESC → PHY,不需要缓存完整帧。处理延迟非常稳定：

```
~几十 ns
```

------

2）拓扑固定

EtherCAT 是：

```
线型 / 树型
```

而不是交换网络。

因此延迟：

```
固定
可预测
```

不会像交换网络那样：

```
queue delay
buffer delay
```

------

### DC 硬件时间戳精度

ESC 的 DC clock：

| 参数     | 数值     |
| -------- | -------- |
| 计数器   | 64 bit   |
| 时间单位 | 1 ns     |
| 时钟源   | 本地晶振 |

时间戳在：

```
ESC hardware
```

而不是：

```
CPU
driver
OS
```

所以 jitter 非常小。

### 误差来源主要不是网络长度

同步误差主要来自：

| 来源                 | 典型值    |
| -------------------- | --------- |
| 晶振误差             | 10–50 ppm |
| ESC timestamp jitter | <10 ns    |
| 比较器延迟           | 10–20 ns  |
| 传播延迟测量误差     | <20 ns    |

总误差：≈ 50–100 ns。注意：这些误差和从站数量几乎无关。

###  100 个从站为什么仍然 <100 ns

假设：每个从站链路延迟 ≈ 300 ns

100 个从站：网络长度 ≈ 30 µs

但 DC 不是实时测量触发时间，而是：

1 计算传播延迟
2 写入 offset
3 使用 **本地时钟触发 Sync0**

触发机制：LocalClock → CompareUnit → Sync0.与网络无关。所以：网络再长,触发仍由本地硬件时钟决定.

直观理解

假设：

```
Slave1 delay = 200 ns
Slave2 delay = 500 ns
Slave3 delay = 900 ns
```

主站写 offset：

```
Slave1 offset = -200 ns
Slave2 offset = -500 ns
Slave3 offset = -900 ns
```

校正后：

```
CorrectedClock1 = Reference
CorrectedClock2 = Reference
CorrectedClock3 = Reference
```

所有从站的 **DC clock 对齐**。之后 Sync0：LocalClock == SyncTime → trigger,同步完成。

### 和 PTP 的本质区别

PTP：

```
network packet → software timestamp
```

EtherCAT：

```
ESC hardware timestamp
+ propagation delay compensation
+ hardware compare trigger
```

因此精度：

| 技术        | 同步精度      |
| ----------- | ------------- |
| NTP         | ms            |
| PTP         | 100 ns – 1 µs |
| EtherCAT DC | <100 ns       |

EtherCAT 在大量从站情况下仍保持高精度，是因为：所有从站直接同步到参考时钟，并通过传播延迟补偿消除网络时间差，最终由本地硬件时钟触发同步事件。

因此：同步误差 ≠ 网络长度.而主要由：时钟稳定度,ESC硬件精度.决定。

