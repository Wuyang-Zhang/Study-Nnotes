> **“没写 AL Error Code” =
> 从站（MCU / DSP / ESC）没有主动告诉主站：👉“我现在有错误，别让我进 OP。”**

------

**AL Error Code 是什么**

AL = Application Layer（应用层）

在 EtherCAT 里：

- **ESC** 负责通信
- **AL** 负责“这个设备现在是不是健康”

当从站觉得自己**不应该进入 OP**时，会：

👉 **写一个 AL Error Code**

主站一看：

```
AL Status != 0
→ 拒绝 OP
```

------

**AL Error Code 是谁写的？**

非常重要：

> **不是主站写的**
> **是从站自己写的**

来源有两类：

1️⃣ ESC 自动写（硬件 / 协议层）

比如：

- SM 配错
- FMMU 映射失败
- DC 同步错误（非 FreeRun）

------

2️⃣ 从站应用写（你代码里）

比如：

- 伺服未上电
- 轴没回零
- 编码器没反馈
- 急停按下
- 安全条件不满足

👉 这些都可以 **由 MCU 主动写 AL Error**

------

**“没写 AL Error Code”在 FreeRun 下意味着什么？**

在 **FreeRun** 模式下：

- ESC 不会因为“时间问题”写 AL Error
- **唯一还能拦 OP 的，只剩：**
  - 配置错误
  - **从站自己喊“我不行”**

所以我之前说：

> **FreeRun 只要你别“自己拉闸”，基本必进 OP**

------

AL Error Code 的典型表现

主站日志里会出现：

- `AL status code: 0x001D`
- `SAFEOP + ERROR`
- `Device refused to change to OP`

但你没在代码里写过错误，那：

> **一定是 ESC 自动报的**

------

**从站应用是“怎么写 AL Error Code”的？**

不同 ESC / Stack 不一样，但逻辑完全一致。

抽象伪代码：

```c
if (!servo_power_ok) {
    set_al_error(AL_STATUS_SERVO_NOT_READY);
}
```

一旦写了：

- 从站状态 = SAFEOP + ERROR
- 主站再怎么切 OP 都没用

你现在的从站代码是：

```c
while(1) {
  read_0x7000();
  compute();
  write_0x6000();
}
```

你 **没有**：

- 状态判断
- 错误上报
- 安全拦截

所以结论是：

> **你现在这个从站
> 在 AL 眼里是“永远健康”的**

👉 这就是为什么 **FreeRun + 你这份代码 = 很容易进 OP**

------

**工程里什么时候“必须写 AL Error Code”？**

这也是你迟早要做的事：

应该写 AL Error 的场景

| 场景           | 是否该写      |
| -------------- | ------------- |
| 急停           | ✅ 必须        |
| 伺服没上电     | ✅             |
| 编码器异常     | ✅             |
| 机械限位       | ✅             |
| 算法还没 ready | ❌（通常不写） |

> **EtherCAT 的 OP 不是“我想跑就跑”，
> 而是“我允许你跑”。**
>
> AL Error Code
> 就是从站对 OP 的否决权。

------

