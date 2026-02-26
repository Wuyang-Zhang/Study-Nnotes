### FreeRun 不管的是：

-  周期
-  抖动
-  Sync0 / Sync1
-  SM-event 是否准时
-  主站是不是实时

### FreeRun 仍然要管的是（很少）：

- ✔ PDO 映射合法
- ✔ SM size ≥ PDO size
- ✔ FMMU 正确
- ✔ 状态机顺序正确
- ✔ 没有 AL Error

**只剩“结构正确性”，不剩“时间正确性”**

------

> **“只要从站内部配置没问题”**  **完全正确**

这里的“内部配置”包括：

- XML / EEPROM
- SM / PDO / FMMU
- 没有主动写 AL Error Code

------

> **“我能输入输出就行”** **对**

而且是：

- 不要求每次
- 不要求准时
- 不要求连续

哪怕你：

- 丢几帧
- 慢几帧
- 抖成狗

 **只要没触发错误，OP 就不会被拦**

> **“FreeRun ≈ EtherCAT 的‘不要求实时性的进程数据通道’”**

> **FreeRun =EtherCAT 把“实时控制协议”临时降级成“只保证通信正确性的工业协议”。**

------

## 为什么 EtherCAT 要设计 FreeRun？

答案很现实：

- 硬件 bring-up
- 从站调试
- PDO 验证
- 主站环境不实时
- 普通网卡
- 非伺服设备

 **如果没有 FreeRun，EtherCAT 根本不可能落地**

------

工业控制角度，无法保证：控制同步，多个轴同步，周期一致，实时性，例如：两个除草臂：左臂执行时间：10.2 ms，右臂执行时间：13.7 ms，无法同步。

### 从站在 FreeRun 下运行（最关键）

从站内部有：

```
本地振荡器
例如：

250 Hz
周期 = 4 ms
```

每个周期执行：

```
周期开始

1. 从 ESC DPRAM 读取 RxPDO
   （主站写入的控制命令）

2. 更新控制器
   （例如位置控制器）

3. 更新 TxPDO
   （写入当前位置）

4. 等待下一个周期
```

伪代码：

```python
while (true)
{
    wait(local_timer_period);

    read_rxpdo();

    update_controller();

    write_txpdo();
}
```

重要：这个周期完全由从站自己控制。主站无法控制。

### 主站在 FreeRun 下运行

主站只是：循环发送 EtherCAT Frame

```python
while True:

    master.send_processdata()

    master.receive_processdata()

    time.sleep(0.01)
```

周期：10ms



从站自己运行，主站自己运行，互不同步；

时间轴：

```
时间 →

主站写 RxPDO
      ↓

DPRAM 更新

      ↓

从站周期读取
（可能立即）
（可能延迟）

      ↓

从站更新 TxPDO

      ↓

主站读取 TxPDO
```

举例：

从站周期：4 ms

主站周期：10 ms

```
时间 →

从站：
0    4    8    12   16   20

主站：
0         10        20
```

可以看到：从站执行 2.5 次，主站执行 1 次

### EtherCAT ESC 保证数据一致性

关键组件：ESC = EtherCAT Slave Controller

内部有：DPRAM

结构：

```
DPRAM

RxPDO buffer
TxPDO buffer
```

运行方式：

主站写：

```
写 RxPDO buffer
```

从站读：

```
读取 RxPDO buffer
```

主站读：

```
读取 TxPDO buffer
```

共享内存机制