## Runtime

**Runtime **不是“**生成”**的**东西，**而是**一套**库（**library），**用**来**运行**已经**构**建好**的 **TensorRT **Engine。也就是说：TensorRT Runtime = 一个程序库.**它**本来**就**存在**于 **TensorRT **安装**包里。

build：把模型编译成 engine,runtime：加载 engine 并运行;

**runtime **本质**是**一个  **C++/**Python**库** **。**例如**安装 **TensorRT **后**会**有：libnvinfer.so.**这个**库**里面**就**包含：**TensorRT Runtime.**所以 **runtime **并不**是**生成**的，**而是：TensorRT SDK 提供的.****

在 Python **中：**

<pre class="overflow-visible! px-0!" data-start="614" data-end="657"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼe">runtime</span><span></span><span class="ͼ8">=</span><span></span><span class="ͼe">trt</span><span class="ͼ8">.</span><span>Runtime(</span><span class="ͼe">logger</span><span>)</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>

**这里**的：Runtime就是 **TensorRT **的 ** **运行**时**对象**。**它的**作用：加载 engine。**例如：engine =runtime.deserialize_cuda_engine(engine_bytes)。这**一步**就是：engine file → GPU可执行对象**

**runtime **主要**做**三**件**事：

1 **加**载 engine

读取 engine 文件

**2 **创建**执行**上下文

context = engine.create_execution_context()

**context **的**作用：管理一次推理的状态**

**3 **启动**推理**

context.execute_v2(bindings)

**这**一步**会：调用 GPU kernel**

因为 **engine **文件**本身**只是：序列化数据。类似：保存好的程序。**需要 **runtime **来：解析、加载、执行。****

**简单**类比：

TensorRT build

```
C++源码
 ↓
编译
 ↓
exe程序
```

**TensorRT **runtime

```
操作系统运行 exe
```

所以：

```
engine = 程序
runtime = 操作系统
```

Runtime = 用来运行 TensorRT Engine 的程序库。**它**不是**生成**的，**而是：TensorRT SDK 自带的。**

## 运行时框架

**Python **API / **C++ **API / **Triton，**它们**本质**都在**做**同**一件事：调用 TensorRT Runtime。**

**区别**只是：


| 方式       | 作用                 |
| ---------- | -------------------- |
| Python API | 用 Python 调 runtime |
| C++ API    | 用 C++ 调 runtime    |
| Torch-TRT  | PyTorch 包装 runtime |
| Triton     | 服务器管理 runtime   |

**但**底层**都是：TensorRT Runtime。所以**都**叫 **runtime**。**

**因为 **runtime  **不做**优**化** **。**优**化**都在 **build **阶段**完成：kernel选择、layer fusion、precision选择、memory布局。**runtime **只**负责：执行。**所以 **runtime **非常**快。****

```
Torch-TRT
Python API
C++ API
Triton
```

其实都是  **调用 TensorRT runtime 的方式不同** 。

它们的作用是：

```
管理 engine
调度推理
管理输入输出
```

---

TensorRT 推理有两个阶段

TensorRT 和 PyTorch 最大不同是  **推理前会构建 engine** 。

整个流程：

```
模型 → TensorRT Engine → 推理
```

更完整一点：

```
ONNX / PyTorch
       ↓
Engine build（构建阶段）
       ↓
TensorRT Engine
       ↓
Runtime（运行阶段）
       ↓
GPU inference
```

两个阶段职责完全不同。

**构建阶段（Build Time）**

构建阶段做的事情：

```
解析模型
算子优化
kernel选择
精度优化
tactic search
memory规划
```

输出一个：

```
TensorRT Engine
```

这个 engine 本质是：

```
已经编译好的推理程序
```

类似：

```
C++源码 → 编译 → 可执行程序
```

---

**运行时（Runtime）**

运行时的作用非常简单：

```
加载 engine
准备输入输出
执行推理
```

流程：

```
engine file
     ↓
TensorRT runtime
     ↓
enqueue()
     ↓
GPU执行
```

注意：

```
运行时不会再优化模型
```

所有优化已经在 build 阶段完成。

---

**TensorRT Python API**

这是最直接的 runtime。

示例：

```python
runtime = trt.Runtime(logger)
engine = runtime.deserialize_cuda_engine(engine_bytes)

context = engine.create_execution_context()

context.execute_v2(bindings)
```

Python API 做的事情：

```
加载engine
绑定GPU内存
执行推理
```

特点：

```
开发方便
适合研究和机器人项目
```

---

TensorRT C++ API

和 Python API 一样，只是 C++ 实现。

示例：

```cpp
auto runtime = createInferRuntime(logger);
auto engine = runtime->deserializeCudaEngine(data, size);

auto context = engine->createExecutionContext();

context->enqueueV2(bindings, stream, nullptr);
```

特点：

```
性能更好
延迟更低
工业系统常用
```

---

Torch-TensorRT

Torch-TensorRT 是：

```
PyTorch runtime + TensorRT
```

它会：

```
把部分模型转换为 TensorRT engine
```

然后在 PyTorch 中运行。

流程：

```
PyTorch model
      ↓
compile
      ↓
TensorRT engine
      ↓
PyTorch forward
```

优点：

```
不用写 TensorRT API
```

缺点：

```
灵活性较低
```

---

Triton Inference Server

Triton 是一个：

```
推理服务器
```

结构：

```
HTTP/gRPC
      ↓
Triton server
      ↓
TensorRT runtime
      ↓
GPU
```

它提供：

```
模型管理
批处理
调度
多模型服务
```

适合：

```
在线AI服务
```

---

可以这样理解：

```
TensorRT Engine = 已编译程序
```

运行时：

| 工具       | 类比               |
| ---------- | ------------------ |
| Python API | Python程序运行exe  |
| C++ API    | C++程序运行exe     |
| Torch-TRT  | PyTorch自动调用exe |
| Triton     | 服务器管理exe      |

---

整体结构图

```
模型
 │
 │  (build)
 ▼
TensorRT Engine
 │
 │  (runtime)
 ▼
推理框架
 ├ Python API
 ├ C++ API
 ├ Torch-TensorRT
 └ Triton
 │
 ▼
GPU执行
```

---

在 Jetson 项目中最常见的 runtime

嵌入式系统通常使用：TensorRT C++ API。因为：延迟最低、可控性最高。很多机器人 / 自动驾驶系统都是这样。

---

运行时（runtime）就是：加载 TensorRT engine 并执行推理的系统

不同 runtime 的区别只是：如何管理 engine 和推理请求。

---
