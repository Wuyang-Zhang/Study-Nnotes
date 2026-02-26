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

------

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

------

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

[continue](https://chatgpt.com/c/699e6c47-2744-83a3-932d-4f35c0e3fb05) 后两个