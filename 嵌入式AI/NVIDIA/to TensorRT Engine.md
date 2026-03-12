
把 **ONNX → TensorRT Engine** 不只有 `trtexec` 一种方式。工程里常见有  **4类方法** ，按“开发灵活度”从低到高排列如下：

| 方法                | 场景                 | 特点         |
| ------------------- | -------------------- | ------------ |
| `trtexec`         | 快速测试 / benchmark | 最简单       |
| TensorRT Python API | 开发部署脚本         | 最常用       |
| TensorRT C++ API    | 高性能系统           | 生产环境常见 |
| DeepStream / Triton | 服务化推理           | 完整系统     |

---

1 使用 TensorRT Python API（最常见）

很多工程会直接写 Python 构建 engine，而不是用 `trtexec`。

基本流程：

```python
import tensorrt as trt

logger = trt.Logger(trt.Logger.WARNING)
builder = trt.Builder(logger)
network = builder.create_network(
    1 << int(trt.NetworkDefinitionCreationFlag.EXPLICIT_BATCH)
)

parser = trt.OnnxParser(network, logger)

with open("model.onnx", "rb") as f:
    parser.parse(f.read())

config = builder.create_builder_config()
config.set_memory_pool_limit(trt.MemoryPoolType.WORKSPACE, 1 << 30)

engine = builder.build_engine(network, config)

with open("model.engine", "wb") as f:
    f.write(engine.serialize())
```

优点：

```text
可控性高
支持动态shape
方便自动化部署
```

很多 Jetson 项目都会这样做。

---

2 使用 TensorRT C++ API

如果是  **工业部署** ，很多项目会直接使用 C++。

流程类似：

```
ONNX
 ↓
OnnxParser
 ↓
NetworkDefinition
 ↓
Builder
 ↓
Engine
```

示例：

```cpp
auto parser = nvonnxparser::createParser(*network, logger);
parser->parseFromFile("model.onnx", 1);

auto engine = builder->buildEngineWithConfig(*network, *config);
```

优点：

```
性能更好
部署更稳定
生产系统常用
```

缺点：

```
开发复杂
```

---

3 使用 Torch-TensorRT

如果模型来自 PyTorch，可以直接：

```
PyTorch → TensorRT
```

不用先导 ONNX。

示例：

```python
import torch_tensorrt

trt_model = torch_tensorrt.compile(
    model,
    inputs=[torch_tensorrt.Input((1,3,224,224))],
    enabled_precisions={torch.float16}
)
```

优点：

```
避免 ONNX 兼容问题
开发简单
```

缺点：

```
算子支持有限
`

---

# 4 使用 Polygraphy

NVIDIA 提供的一个工具，用于：

```

ONNX → TensorRT

```

命令：

```

polygraphy convert model.onnx --output model.engine

```

优点：

```

调试ONNX / TensorRT非常方便

```

---

# 5 使用 DeepStream 自动转换

在 DeepStream 中：

只要配置：

```

onnx-file=model.onnx

```

DeepStream 会自动：

```

ONNX → TensorRT engine

```

配置示例：

```

[property]
onnx-file=model.onnx
model-engine-file=model.engine
network-mode=2

```

适合：

```

视频AI应用

```

---

# 6 Triton Inference Server

如果是服务化部署：

```

Triton

```

可以直接加载：

```

model.onnx

```

Triton 会自动构建 TensorRT engine。

---

# 7 实际工程最常见方案

一般项目会选：

### 开发阶段

```

trtexec

```

### 部署阶段

```

TensorRT Python API

```

### 生产系统

```

TensorRT C++

8 一个实际建议（Jetson 项目）

如果在做 **Jetson / 嵌入式部署**：

建议使用：

TensorRT Python API

```

因为：

```

可控性强
方便调试
支持动态shape

很多机器人项目都是这样做。

除了 `trtexec`，常见 ONNX → TensorRT 方法：

TensorRT Python API （最常用）
TensorRT C++ API （生产系统）
Torch-TensorRT （PyTorch直接转换）
Polygraphy （调试工具）
DeepStream / Triton （服务化推理）
