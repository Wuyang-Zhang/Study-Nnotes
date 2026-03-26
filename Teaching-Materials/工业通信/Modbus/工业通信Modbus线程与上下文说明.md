# 工艺通信 Modbus 线程与上下文说明

## 1. 这份文档解决什么问题

在当前项目里，主程序既要做：

- 图像采集
- 模型推理
- 后处理
- 控制决策

又要对外提供一套 Modbus TCP 通信接口，让上位机、PLC 或工艺控制端可以读写数据。

代码里有这样一段：

```python
di = ModbusSequentialDataBlock(1, [False] * 12)
holding_registers = ModbusSequentialDataBlock(1, [0] * 13)
coils = ModbusSequentialDataBlock(1, [False] * 19)
input_registers = ModbusSequentialDataBlock(1, [0] * 4)

store = ModbusSlaveContext(
    di=di,
    co=coils,
    hr=holding_registers,
    ir=input_registers
)

server_context = ModbusServerContext(slaves=store, single=True)
```

然后又有：

```python
thread = threading.Thread(target=start_server, args=(server_context,))
thread.start()
```

很多人第一次看到这里会困惑：

- `store` 是什么？
- `server_context` 是什么？
- 服务器是不是会自己一直跑？
- 它和主程序是怎么交互的？
- 这套写法以后做工艺通信时还能不能继续复用？

这份文档就是专门解释这些问题的。


## 2. 先说结论

一句话总结：

- `store` / `server_context` 本质上是 **Modbus 服务器的数据区**
- `start_server(server_context)` 启动后会在 **单独线程** 里持续运行
- 主程序和 Modbus 服务器线程是通过这份 **共享数据区** 交互的

你可以把它理解成：

- 主程序负责“生产数据”和“消费数据”
- Modbus 服务器负责“把这些数据暴露给外部设备”


## 3. 工艺通信里，这套结构在干什么

在工艺控制场景里，一般会有几种角色：

- 相机/视觉推理程序
- 上位机
- PLC
- 工控机
- 运动控制或刀具控制模块

视觉程序不是孤立运行的，它通常要和外部系统通信：

- 外部系统把参数写进来
- 视觉程序把检测结果、偏移量、抬升信号写出去

而 Modbus TCP 在这里扮演的就是：

- 一个工艺通信协议
- 一套寄存器式的数据交换接口

也就是说，外部设备不会直接调用你的 Python 函数。  
它只会通过 Modbus 地址区来读写数据。


## 4. `ModbusSequentialDataBlock` 是什么

例如：

```python
holding_registers = ModbusSequentialDataBlock(1, [0] * 13)
```

你可以把它理解成：

- 一段连续的寄存器内存
- 起始地址是 `1`
- 后面有 `13` 个位置
- 初始值全是 `0`

它本质上就像一个“带地址的数组”。

比如：

- 地址 1 放什么
- 地址 2 放什么
- 地址 3 放什么

这些地址可以被主程序和外部客户端共同访问。


## 5. 四类常见数据区分别是什么

代码里有这几类：

```python
di = ModbusSequentialDataBlock(...)
coils = ModbusSequentialDataBlock(...)
holding_registers = ModbusSequentialDataBlock(...)
input_registers = ModbusSequentialDataBlock(...)
```

在 Modbus 语义里通常可以这样理解：

### 5.1 `di`

离散输入，通常是只读布尔量。

可以理解为：

- 某个状态是否成立
- 某个检测信号是否为真

### 5.2 `coils`

线圈，通常是可读写布尔量。

可以理解为：

- 开关量控制命令
- 某个功能是否启用

### 5.3 `holding_registers`

保持寄存器，通常是最常用的可读写数值区。

工艺通信里经常用它放：

- 工艺参数
- 阈值
- 目标值
- 模式选择
- 偏移量

### 5.4 `input_registers`

输入寄存器，通常是只读数值区。

工艺通信里经常用它放：

- 检测结果
- 传感器值
- 状态反馈


## 6. `store` 是什么

这句代码：

```python
store = ModbusSlaveContext(di=di, co=coils, hr=holding_registers, ir=input_registers)
```

可以理解成：

- 把离散输入、线圈、保持寄存器、输入寄存器这几块数据区
- 统一打包成一个“从站数据对象”

也就是说：

- `store` 是 Modbus 从站真正持有的数据内容

它不是网络服务本身，而是：

- 服务背后那块“数据内存”


## 7. `server_context` 是什么

这句代码：

```python
server_context = ModbusServerContext(slaves=store, single=True)
```

可以理解成：

- 把 `store` 再封装成服务器运行时使用的上下文对象

你可以把它想成：

- `store` 是数据本身
- `server_context` 是服务器拿来访问这些数据的工作环境

也就是说：

- `server_context` 不是“又复制了一份数据”
- 它只是把 `store` 包装成了服务器可使用的上下文


## 8. 它们和服务器是什么关系

关系可以这样理解：

### 8.1 数据层

- `di`
- `coils`
- `holding_registers`
- `input_registers`

### 8.2 打包层

- `store = ModbusSlaveContext(...)`

### 8.3 运行上下文层

- `server_context = ModbusServerContext(...)`

### 8.4 网络服务层

- `StartTcpServer(server_context, address=(...))`

也就是说：

- 底层是数据
- 中间是上下文
- 上层才是网络服务器


## 9. 真正启动服务器的是哪一步

真正让 Modbus TCP 服务跑起来的是：

```python
thread = threading.Thread(target=start_server, args=(server_context,))
thread.start()
```

这里做了两件事：

### 第一步：创建线程

```python
thread = threading.Thread(...)
```

表示：

- 新建一个单独线程

### 第二步：在线程里启动 Modbus 服务器

```python
target=start_server
args=(server_context,)
```

表示：

- 新线程启动后去执行 `start_server(server_context)`


## 10. 服务器启动后会自己一直运行吗

会。

这是服务程序的正常模式。

启动后，它一般会一直做下面这些事情：

1. 监听端口
2. 等待客户端连接
3. 接收客户端读写请求
4. 根据请求去读写 `server_context` 里的数据

只要你不主动停掉它，这个线程就会一直运行。

所以答案是：

- 会在单独线程里持续运行
- 不会只运行一下就结束


## 11. 为什么要放在线程里

因为服务器通常是“阻塞型”的。

也就是说，如果你直接在主线程里启动：

```python
start_server(server_context)
```

那么它很可能就会一直卡在这里监听端口，后面的推理循环就跑不起来了。

所以要放进线程里：

```python
thread = threading.Thread(target=start_server, args=(server_context,))
thread.start()
```

这样就变成：

- 服务器线程负责通信
- 主线程负责推理和控制

两边并行工作。


## 12. 主程序和 Modbus 服务器怎么交互

关键点在于：

- 它们访问的是同一份数据对象

也就是这一套：

```python
di
coils
holding_registers
input_registers
store
server_context
```

主线程和服务器线程持有的是**同一个对象引用**，不是各自复制一份。

所以：

- 主线程修改寄存器值
- Modbus 服务器线程立刻就能对外提供最新值

反过来也一样：

- 客户端通过 Modbus 写入寄存器
- 主线程下一次读取时就能看到更新后的值


## 13. 最直白的理解：共享数据区

你可以把 `store/server_context` 理解成一张共享表格。

### 主线程会做什么

- 读参数
- 写检测结果
- 写偏移量
- 写状态位

### Modbus 服务器线程会做什么

- 外部设备来读时，把这张表里对应位置的数据返回出去
- 外部设备来写时，把对应位置的数据改掉

所以它们的交互方式不是“函数互相调用”，而是：

- 通过共享数据区交互


## 14. 在工艺通信里的典型数据流

以当前项目场景为例，可以把流程理解成：

### 外部设备 -> 视觉程序

外部系统通过 Modbus 写入：

- 刀具参数
- 手动距离参数
- 启停状态
- 工艺配置

这些数据被写进：

- `holding_registers`
- `coils`

### 视觉程序 -> 外部设备

视觉程序把结果写回：

- 偏移量
- 抬升信号
- 运行状态
- 诊断信息

这些数据通常写进：

- `holding_registers`
- `input_registers`
- `di`

然后外部设备再通过 Modbus 读走。


## 15. 为什么这套模式适合工艺通信

工艺通信通常有几个特点：

- 数据量不大
- 更新频率固定
- 更在意稳定性和接口清晰
- 外部设备只关心地址和数据，不关心内部实现

Modbus 这种寄存器模型刚好适合这类需求：

- 把复杂逻辑抽象成地址表
- 外部系统只需要知道“哪个地址代表什么”

对工艺联调特别友好。


## 16. 当前项目中它的工程意义

在这个项目里，视觉程序不是纯算法 demo，而是接近工艺系统的一部分。

所以 Modbus 服务器的意义不是“多开一个网络服务”，而是：

- 作为视觉程序和外部工艺系统之间的标准接口层

这样做的好处是：

- PLC 不需要懂 Python
- 上位机不需要知道推理细节
- 只要按 Modbus 地址协议读写就行


## 17. 为什么说 `server_context` 不是“自己跑起来的魔法对象”

这一点要特别注意。

很多初学者会误以为：

- 创建了 `server_context`
- 它就自动开始通信了

其实不是。

`server_context` 只是一个数据上下文对象。  
它本身不会主动做任何网络监听。

只有当你执行：

```python
StartTcpServer(server_context, address=(...))
```

并且让服务器真正运行起来之后，通信才开始发生。

所以：

- `server_context` 是数据与访问上下文
- `StartTcpServer(...)` 才是启动网络服务


## 18. 主线程和服务器线程会不会互相影响

会共享数据，但不会自动“停住彼此”。

正常情况下：

- 主线程继续跑推理
- 服务器线程继续监听 Modbus

但因为它们共享同一份数据，所以要注意并发访问。


## 19. 什么是并发访问风险

例如：

- 主线程正在更新一组寄存器
- 同时外部客户端也在读这组寄存器

这时就可能出现“读到中间状态”的风险。

再比如：

- 主线程刚写到第 1 个寄存器
- 第 2 个寄存器还没写
- 客户端此时来读

那客户端拿到的数据可能不是完全一致的一组结果。

这就叫并发访问问题。


## 20. 当前这种写法能不能用

能用，而且在很多工艺项目里都很常见。

原因是：

- 大多数寄存器写入本身很快
- 数据量不大
- 即使偶尔某一帧读到中间状态，很多系统也能接受

但你要知道：

- 这不等于完全没有并发风险

如果以后系统要求更严格，就要考虑：

- 加锁
- 批量更新策略
- 双缓冲
- 状态位握手


## 21. 推荐的工艺通信理解方式

以后你看到这套结构，建议按下面的思路理解：

### 第一层：寄存器区

```python
di / co / hr / ir
```

这是“数据表”。

### 第二层：从站数据对象

```python
store = ModbusSlaveContext(...)
```

这是“把数据表组合起来”。

### 第三层：服务器上下文

```python
server_context = ModbusServerContext(...)
```

这是“给服务器使用的访问入口”。

### 第四层：线程中的 Modbus TCP 服务

```python
thread = threading.Thread(...)
thread.start()
```

这是“真正开始对外通信”。


## 22. 改成显式传参的意义

我们之前把：

```python
def start_server():
```

改成了：

```python
def start_server(server_context, host="192.168.1.24", port=5021):
```

这样做的意义是：

- 函数不再偷偷依赖 `run.py` 的全局变量
- 谁启动服务器，谁把 `server_context` 明确传进去

这样更适合工艺项目长期维护，因为：

- 结构清晰
- 方便拆模块
- 方便测试
- 不容易因为作用域问题出错


## 23. 改动前后对比

### 改动前

```python
def start_server():
    try:
        server = StartTcpServer(server_context, address=("192.168.1.24", 5021))
        server.start()
    except Exception as e:
        logger.info(f"Server connection error: {e}")
```

调用：

```python
thread = threading.Thread(target=start_server)
thread.start()
```

特点：

- 表面上不要参数
- 实际上依赖外部全局 `server_context`

### 改动后

```python
def start_server(server_context, host="192.168.1.24", port=5021):
    try:
        server = StartTcpServer(server_context, address=(host, port))
        server.start()
    except Exception as e:
        logger.info(f"Server connection error: {e}")
```

调用：

```python
thread = threading.Thread(target=start_server, args=(server_context,))
thread.start()
```

特点：

- 依赖关系明确
- 更适合工艺通信模块化维护


## 24. 以后复用时应该怎么做

如果你以后还要做类似工艺通信项目，建议保持下面这个模式：

### 4 步法

1. 先定义各类数据区
2. 用 `ModbusSlaveContext` 组合成 `store`
3. 用 `ModbusServerContext` 生成 `server_context`
4. 在线程里启动 `start_server(server_context, ...)`

这样结构最清楚。


## 25. 一句话总记忆

你可以记成：

- `store` 是数据仓库
- `server_context` 是服务器访问数据仓库的入口
- `StartTcpServer(...)` 是真正启动通信服务
- 服务器放在线程里跑
- 主程序和服务器通过共享数据区交互


## 26. 最后的工程建议

如果以后你继续扩展这套工艺通信，建议再做两件事：

### 26.1 把地址表文档化

明确说明：

- 哪个寄存器地址代表什么
- 单位是什么
- 读写方向是什么

例如：

- `hr[1]`：目标偏移量，单位 mm
- `co[3]`：启动位，布尔量
- `ir[2]`：当前检测结果

这对工艺联调非常重要。

### 26.2 区分“参数区”和“状态区”

建议逻辑上分清：

- 外部写入的参数
- 视觉程序反馈的状态

这样后续和 PLC、上位机对接时最不容易乱。
