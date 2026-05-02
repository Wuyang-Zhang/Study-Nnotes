**为什么 Python 明明有多线程，却还要加一把锁（GIL）限制并行？**

> GIL（Global Interpreter Lock）的存在是为了：
> **保证 CPython 内存管理（尤其是引用计数）的线程安全**
> 同时换取：**实现简单 + 单线程性能高**

------

# Python 内部

Python（准确说是 CPython）核心是：

```text
对象 + 引用计数（reference counting）
```

例如：

```python
a = [1, 2, 3]
b = a
```

内部：

```text
list对象：ref_count = 2
```

------

问题来了：多线程同时修改

```python
# 线程1
a = None   # ref_count--

# 线程2
b = None   # ref_count--
```

如果没有保护：

```text
两个线程同时改 ref_count
```

 会发生：

- 内存被提前释放
- 或永远不释放（泄漏）
- 或直接 crash

------

#  GIL 的作用

GIL 做了一件很粗暴但有效的事：同一时刻，只允许一个线程执行 Python 字节码

 结果：ref_count++ / ref_count-- 永远是安全的,这就是代价

 多线程无法并行执行 Python 代码

```text
CPU 8核 → Python 线程仍然“串行”
```

------

#  为什么不去掉 GIL？

那加锁不就行了吗？比如：每个对象加锁

 这样会发生：

- 锁爆炸（每个对象一个锁）
- 性能下降严重
- 实现极其复杂

 或者用原子操作

```text
ref_count 使用 atomic
```

 问题：

- CPU开销大
- 单线程性能下降

 Python做了一个工程取舍

```text
方案A：无GIL → 多线程快，但复杂、慢
方案B：有GIL → 单线程快，实现简单
```

 Python选了：方案B（有GIL）

 GIL 只限制“Python字节码执行”不限制：

- C扩展（如 numpy / opencv / pytorch）
- IO操作（socket / 文件）

```python
import numpy as np

np.dot(A, B)
```

 实际：进入C代码 → 释放GIL → 多核并行

为什么在机器人系统里会感觉“还行”

现在做的：

- TensorRT
- OpenCV
- CUDA

 这些：

```text
全部在 C/C++ 层执行
```

 Python只是：

```text
调度（glue code）
```

 所以系统其实是：Python（单线程） + C++（多核并行）

 GIL影响被弱化

------

#  什么时候 GIL 会卡？

## 纯 Python 重计算

```python
for i in range(10**8):
    ...
```

 多线程没用

------

 高频控制循环

```text
>50Hz / >100Hz 控制
```

 会出现：

- jitter（抖动）
- 延迟

------

#  解决方案（工程上怎么做）

##  方法1：用多进程（绕过GIL）

```python
from multiprocessing import Process
```

 每个进程一个 GIL

------

##  方法2：核心逻辑下沉 C++

 你现在已经在做：

- TensorRT 
- CUDA 

------

## 方法3：使用 numpy / torch

 这些会：自动释放 GIL

> **GIL 是为了保证 Python 内存安全和实现简单，但代价是限制多线程并行；不过在工程中可以通过 C++、多进程等方式绕过。**

------

