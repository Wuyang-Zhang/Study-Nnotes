
# AI Hardware & Inference Deployment Notes

## 1. Two Major AI Ecosystems

| Ecosystem | Company | Hardware | Inference Engine |
|---|---|---|---|
| NVIDIA | NVIDIA | GPU / Jetson | TensorRT |
| Huawei | Huawei | Ascend / Atlas | CANN / ATC |

These ecosystems are largely independent.

---

## 2. NVIDIA AI Stack

Typical deployment pipeline:

PyTorch → ONNX → TensorRT → CUDA → GPU / Jetson

Components:

- **PyTorch / TensorFlow** – Training frameworks
- **ONNX** – Model exchange format
- **TensorRT** – Inference optimization engine
- **CUDA** – GPU compute API
- **GPU / Jetson** – Hardware execution

TensorRT optimizations include:

- Operator fusion
- Kernel selection
- FP16 / INT8 quantization
- Memory optimization

---

## 3. Huawei Ascend AI Stack

Typical pipeline:

PyTorch / MindSpore → ONNX → ATC → OM model → Ascend chip

Key components:

- **MindSpore** – Huawei deep learning framework
- **CANN** – Compute Architecture for Neural Networks
- **ATC** – Ascend Tensor Compiler
- **ACL** – Runtime API

---

## 4. Atlas Development Boards

Atlas devices are Huawei AI hardware platforms.

Examples:

| Device | Type |
|---|---|
| Atlas 200 DK | Edge AI developer board |
| Atlas 300 | AI inference accelerator |
| Atlas 800 | AI training server |

Comparable to:

Jetson (NVIDIA edge AI devices)

---

## 5. What Is an Operator (Operator / Op)

Operators are basic computation units in deep learning.

Examples:

- Conv
- MatMul
- ReLU
- Softmax
- BatchNorm

A model is essentially a **computation graph of operators**.

---

## 6. Ascend Operator Categories

### Mathematical Operators
Add, Sub, Mul, Div, Exp, Log

### Tensor Operators
Reshape, Transpose, Concat, Slice, Gather

### Neural Network Operators
Conv2D, MatMul, BatchNorm, LayerNorm, Softmax, ReLU

### Transformer Operators
Attention, MultiHeadAttention, FlashAttention

### Image Operators
Resize, Crop, Pad, Interpolate

Total operator count roughly **400–600**.

---

## 7. Why Model Conversion Can Fail on Ascend

Deployment pipeline:

PyTorch → ONNX → ATC → OM

ATC must map ONNX operators to Ascend operators.

If unsupported:

"Unsupported operator" error occurs.

Common problematic operators:

- grid_sample
- roi_align
- deform_conv
- nms

Solutions:

1. Replace operator
2. Decompose operator
3. Implement custom operator

---

## 8. Custom Operators in Ascend

If CANN lacks an operator, custom operators can be implemented.

Development approaches:

### TBE Operator
Python DSL → compile → AI Core kernel

### Ascend C Operator
C/C++ kernel for AI Core

### CPU Operator
Runs on CPU (slow but simple)

Development steps:

1. Define operator interface
2. Implement kernel logic
3. Register operator
4. Compile
5. Integrate into model

---

## 9. Why GPUs Support "Any" Operator

GPUs are **general-purpose parallel computers**.

Execution model:

Operator → CUDA kernel → GPU execution

Developers can implement new kernels directly in CUDA.

Therefore GPU theoretically supports any operator.

---

## 10. Why Ascend Feels More Restricted

Ascend execution model:

Model → computation graph → compiler → hardware execution

Operators must comply with compiler constraints.

Therefore:

- Theoretically supports any operator
- Practically limited by development complexity

---

## 11. GPU vs Ascend Architecture Philosophy

| Feature | GPU | Ascend |
|---|---|---|
| Design goal | General compute | AI specialized |
| Flexibility | High | Lower |
| Efficiency | High | Very high |
| Development difficulty | Low | Higher |

---

## 12. Why AI Workloads Are Mostly Matrix Multiplication

Core neural network equation:

Y = W X + b

Most heavy computation:

Matrix multiplication (MatMul)

Examples:

| Model | Main Computation |
|---|---|
| CNN | Convolution → MatMul |
| Transformer | MatMul |
| Diffusion | MatMul |

Over **90% of FLOPs** in modern models come from MatMul.

---

## 13. AI Hardware Matrix Units

| Chip | Matrix Unit |
|---|---|
| NVIDIA GPU | Tensor Core |
| Ascend | Cube Unit |
| Google TPU | Matrix Unit |

These specialized units accelerate matrix multiplication.

---

## 14. CPU vs GPU

| Feature | CPU | GPU |
|---|---|
| Core count | Low | Very high |
| Single-core performance | High | Lower |
| Control logic | Strong | Weak |
| Parallelism | Limited | Massive |

AI workloads benefit from GPU parallelism.

---

## 15. GPU Internal Structure

GPU contains multiple **SM (Streaming Multiprocessor)** units.

Each SM includes:

- CUDA cores
- Tensor cores
- Registers
- Shared memory

Tensor cores accelerate matrix operations.

---

## 16. Ascend Internal Structure

Ascend AI Core contains:

- Cube Unit (matrix computation)
- Vector Unit (vector operations)
- Scalar Unit (control)

Cube Unit handles:

- MatMul
- Convolution

---

## 17. Key Concept Summary

Deep learning systems ultimately reduce to:

Model → Operators → Matrix Multiplication → Hardware Acceleration

Most AI accelerators are essentially **matrix multiplication machines**.
