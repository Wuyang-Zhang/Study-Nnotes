## pip / conda 安装 PyTorch 时的 CUDA 逻辑

1. **显卡驱动（NVIDIA Driver）**
   - 必须自己安装，且版本要足够新。
   - 驱动一般是 **向后兼容** 的：新驱动可以跑旧版本的 CUDA Runtime。
   - pip/conda 都 **不会安装驱动**。
2. **CUDA Runtime（运行时库）**
   - pip 的 `torch==x.x.x+cuXXX` 轮子里已经**打包了对应的 CUDA 运行库**（比如 cuBLAS、cuDNN）。
   - conda 会额外安装一个 `cudatoolkit` 包，本质上也是运行时库。
   - 所以，**不需要手动安装完整的 CUDA Toolkit**，只要驱动够新，就能跑。
3. **什么时候需要安装 CUDA Toolkit（完整工具包）**
   - 当你要 **编译自定义 CUDA 算子**（需要 `nvcc`）或者 **从源码编译 PyTorch/其他库** 的时候。
   - 否则日常使用 PyTorch 官方的预编译包（pip/conda）完全不用管系统 CUDA Toolkit。

用 `pip install torch==1.10.0+cu113 ...`
 → pip 会下一个带 **CUDA 11.3 runtime** 的 wheel。
 → 前提：系统驱动 ≥ 465（支持 CUDA 11.3）。
 → 不需要再装 CUDA Toolkit 11.3。

用 `conda install pytorch==1.10.0 cudatoolkit=11.3 -c pytorch`
 → conda 会装 PyTorch + `cudatoolkit 11.3`（运行时库）。
 → 同样只依赖你的驱动。

无论 pip 还是 conda，只要显卡驱动够新，就能跑。不会自动装驱动，但会自动装运行时。除非要编译 CUDA 代码，才需要安装系统级 CUDA Toolkit。

编译 **自定义 CUDA 算子** 时，最关键的是三件事的“版本匹配”：

系统里安装的 CUDA Toolkit（含 nvcc）要与安装的 PyTorch 编译所用的 CUDA 版本一致（同主次版本，如 11.6 ↔ 11.6），并使用与该 CUDA 版本兼容的编译器（GCC/MSVC）

用 pip/conda 自带的 `cudatoolkit` 运行库**不够**，编译必须装“系统级 CUDA Toolkit”

## 必须匹配的东西

1. **PyTorch 的 CUDA 版本 ↔ 本机 CUDA Toolkit 版本（nvcc）**

- 用代码查看 PyTorch 是用哪版 CUDA 编译的：

  ```
  import torch; print(torch.__version__, torch.version.cuda)
  # 例子输出: 1.12.1  11.6
  ```

- 则应安装 **CUDA Toolkit 11.6**（同主次版本）。跨小补丁一般可行（如 11.6.x）。

1. **编译器版本与 CUDA 的兼容性**

- **Linux**：GCC 版本要在该 CUDA 版本支持列表内（例如 CUDA 11.6 常配 GCC 9/10；太新如 GCC 12 可能不被支持）。

- **Windows**：MSVC 版本需与该 CUDA 版本兼容（CUDA 11.x 通常要求 VS2019 的 MSVC 工具链；过旧/过新都可能报错）。

  > 不同 CUDA 支持的编译器版本表可查 NVIDIA 官方文档；实操中遵循“同代/相邻代”最稳。

1. **GPU 架构 (Compute Capability)**

- 通过 `TORCH_CUDA_ARCH_LIST` 或在 `extra_compile_args` 中设置 `-gencode`。
- 例：Ampere（RTX 30 系）为 `8.6`，Turing（RTX 20）为 `7.5`，Pascal（10 系）为 `6.1` 等。

------

## 典型组合示例

- `torch==1.8.1+cu111` → **CUDA Toolkit 11.1**，GCC 9/10（Linux）/ VS2019（Win）
- `torch==1.12.1+cu116` → **CUDA Toolkit 11.6**，GCC 9/10/11（取决于发行）/ VS2019
- `torch==2.0.1+cu118` → **CUDA Toolkit 11.8**，更偏向 **C++17**（编译扩展时要支持）

> 老版本例子：`torch==1.4.0+cu92` → **CUDA Toolkit 9.2**，Windows 通常需 VS2017 工具链；Linux 建议 GCC 7/8。

- **看 `torch.version.cuda` → 安装同版本 CUDA Toolkit**
- **用与该 CUDA 版本兼容的 GCC/MSVC**
- **设好 CUDA 路径与架构**
- **用 `torch.utils.cpp_extension` 来编译**

## 实操清单（强烈建议逐项自检）

1. **查 PyTorch CUDA 版本**

   ```
   import torch; print("torch:", torch.__version__, "cuda:", torch.version.cuda)
   ```

2. **安装相同版本的 CUDA Toolkit（系统级）**

   - Linux：从 NVIDIA 官方安装对应版本；安装后确保 `nvcc --version` 显示正确。
   - Windows：装对应版本的 CUDA Toolkit（会带合适的 MSVC 集成），并在 “x64 原生工具命令行” 中编译。

3. **设置环境变量（如需要）**

   - Linux：

     ```
     export CUDA_HOME=/usr/local/cuda-11.6
     export PATH=$CUDA_HOME/bin:$PATH
     export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
     ```

   - Windows（举例）：在“系统环境变量”或编译终端里把 `CUDA_PATH` 指到对应版本。

4. **指定架构（可选但推荐）**

   ```
   export TORCH_CUDA_ARCH_LIST="7.5;8.6"   # 按你的 GPU 来
   ```

5. **编译方式**

   - `setup.py`/`pyproject.toml`（`setuptools` + `torch.utils.cpp_extension.CUDAExtension`）

   - 或**更简洁**的即时编译：

     ```
     from torch.utils.cpp_extension import load
     mod = load(
         name="myop",
         sources=["myop.cpp", "myop_kernel.cu"],
         verbose=True
     )
     ```

6. **常见报错与对策**

   - `nvcc fatal : Unsupported gpu architecture 'compute_XX'`
      → 架构号错了；改 `TORCH_CUDA_ARCH_LIST`/`-gencode`。
   - `unsupported gcc version` / `MSVC toolset not found`
      → 换到该 CUDA 支持的编译器版本。
   - `undefined reference` / `cannot find -lcudart`
      → `CUDA_HOME/LD_LIBRARY_PATH` 未配置好。
   - 与 **conda 的 cudatoolkit** 冲突：
      → **编译用系统 CUDA**，运行仍可依赖 conda 的 `cudatoolkit`；但路径要确保优先找到你要的库版本。