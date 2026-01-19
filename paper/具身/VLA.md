

[TOC]



***

## EgoVLA: Learning Vision-Language-Action Models from Egocentric Human Videos  [2025  Robotics  ]

ROBPTIC 2025

**一、问题本质：**

> 机器人操作（manipulation）学习严重依赖**大规模真实机器人数据**，但
> 👉 真实机器人 + 专家遥操作 = **成本高、规模受限、任务多样性不足**

**关键反问：**

> 人类每天在真实世界中完成了海量、复杂、精细的操作行为，
> **能否直接从“人类第一视角视频”中学到可迁移的操作策略？**

论文给出的答案是：**可以，但必须解决“人–机具身差异”问题。**

------

二、核心思想

> **先用“人类第一视角视频”训练一个 Vision–Language–Action 模型，
> 再通过“统一动作空间 + 少量机器人数据微调”，
> 把“人类操作能力”迁移到类人机器人上。**

作者把这条路线称为 **EgoVLA（Egocentric Vision-Language-Action）**。

------

三、整体技术路线

Step 1：不用机器人，先学“人类怎么动”

- 数据来源：**人类第一视角（egocentric）视频**
- 输入：
  - 第一视角 RGB 视频（连续帧）
  - 语言指令（如 *“put it in the drawer”*）
  - 人类手腕 + 手部姿态（MANO 表示）
- 输出：
  - **未来一段时间内的人类手腕轨迹 + 手指关节动作**

👉 本质：**学习“看到什么 + 听到什么 → 手该怎么动”**

------

Step 2：Vision-Language-Action（VLA）模型结构

EgoVLA 是一个**标准但很关键的 VLA 设计**：

- Backbone：预训练 VLM（NVILA-2B）
- 输入：
  - 多帧 egocentric 视觉
  - 语言指令
  - 当前手部状态
  - **Action Query Tokens（用于预测未来动作序列）**
- 输出：
  - **未来 1 秒（30Hz）的动作序列**
    - 手腕 6DoF（位置 + rot6D）
    - 手部 MANO 参数（15 维 PCA）

👉 这是一个**“动作序列预测模型”**，而不是单步控制。

------

Step 3：关键创新一 —— 统一动作空间（Unified Action Space）整篇论文**最核心的技术点之一**。

- 人类手 ≠ 机器人手
- 人类关节 ≠ 机器人关节
- 但：**“指尖在 3D 空间中的运动意图”是高度相似的**

作者的做法：

- 使用 **MANO 手模型**作为**人–机的中间表示**
- 统一为：
  - 手腕 6DoF 位姿
  - MANO 手指参数（通过指尖 3D 位置约束）

这样做的好处：

- 人类动作 → MANO
- 机器人动作 → MANO
- **模型始终在同一个“抽象动作空间”中学习**

👉 这是“具身差异对齐”的关键工程设计。

------

Step 4：人 → 机器人迁移（Retargeting + IK）

在机器人执行阶段：

1. **手腕**
   - MANO / 人类手腕 → 机器人末端位姿
   - 使用 IK 求解机械臂关节角
2. **手指**
   - MANO 参数 → 指尖 3D 位置
   - 小 MLP 映射到机器人手关节

作者验证：

- 指尖误差极小（$(5\times10^{-5}) $m）
- 不会破坏任务可行性

------

Step 5：少量机器人数据微调

一个非常重要、也很“实事求是”的结论：

> **EgoVLA 不能 zero-shot 直接控制机器人**

原因包括：

- 外观差异
- 相机位姿差异
- 动力学与执行误差

解决方式：

- 使用 **少量机器人示范（≈100 条/任务）**
- 在**同一 VLA 架构上继续微调**

👉 人类数据 = 强先验
👉 机器人数据 = 最终落地对齐

------

四、实验设计与结果解读

1️⃣ 仿真基准：Ego Humanoid Manipulation Benchmark

- 平台：NVIDIA Isaac Sim
- 机器人：Unitree H1 + 灵巧手
- 任务：
  - **短时任务**（如推箱子、翻杯子）
  - **长时任务**（插罐→取罐→整理）

------

2️⃣ 对比方法

- **ACT**：每个任务一个专家模型（传统 imitation learning）
- **EgoVLA-NoPretrain**：不使用人类视频，只用机器人数据
- **EgoVLA**：完整方法

------

3️⃣ 核心实验结论

✅ 人类视频预训练显著提升性能

- **短任务 & 长任务均显著优于 baseline**
- 尤其在：
  - 精细操作
  - 多阶段长时任务

✅ 泛化能力更强

- 在**未见过的背景 / 桌面 / 物体位置**
- EgoVLA 的成功率下降明显更小

❌ 没有机器人微调 → 0 成功率

这点作者明确承认，非常重要：

> EgoVLA ≠ “纯视频学会机器人”
> 而是 **“极大减少机器人数据需求”**

------

五、价值

1️⃣ 对 VLA / 具身智能的意义

- 把 **“人类视频”正式引入 VLA 训练闭环**

- 证明：

  > **动作空间对齐 + 少量微调 > 大规模纯机器人数据**

这是对 OpenVLA / RT-2 路线的一个**重要补充方向**。

------

2️⃣ 对“世界模型 / 语义-物理分离”的启示

这篇论文其实给了一个很工程化的答案：

- **语义 & 意图**：由 VLM + 人类视频学到
- **物理 & 可执行性**：通过 IK、retargeting、机器人微调解决

👉 不是“端到端吞一切”，而是**模块化对齐**

------

3️⃣ 局限性

- 需要高质量 **手/腕姿态标注的人类视频**
- 仍然需要机器人数据
- zero-shot 迁移能力有限

现实世界机器人下非常合理的取舍。

***

**World Model / Planner / Controller”** 三段式j解构

***

World Model：

在 EgoVLA 里，“世界模型”不是显式的 dynamics 模型（不会单独预测物体状态、接触、动力学参数），而是**隐式世界模型**：由 VLM backbone 在 token 空间里形成对场景与意图的表征。

World Model 的输入

- **视觉历史**：当前帧 + 前 5 帧（1 秒历史）EgoVLA Learning Vision-Language…
- **语言指令**：强调“立即要执行的行为”，偏 skill execution，而非高层规划EgoVLA Learning Vision-Language…
- **（训练/推理可用的）本体感**：手腕位姿、手部参数，经 MLP 处理后送入后续模块

World Model 产出（以“可供规划/控制使用”的形式）

- VLM 把视觉+语言+状态编码为**可驱动动作生成的隐空间表征**（latent features），再交给 action head 生成动作

“建模”：

- **可供操作的语义结构**：物体/容器/开合关系、目标区域（如“抽屉里/抽屉外”）、以及“下一步手应该往哪里去”的可供性线索。
- **短期时序结构**：因为输入是视觉历史而不是单帧，并且输出未来序列（见 Planner），所以世界模型必须在表征里编码“正在发生的交互进程”。

***

Planner：

**Action Head + Action Query Tokens**：它做的是**短时域（1s）动作序列规划**，输出“未来要怎么动”的轨迹片段。

Planner 的形式

- **Transformer action head（约 300M 参数，6 层 encoder，hidden size 1536）**EgoVLA Learning Vision-Language…
- 用 **Action Query Tokens** 作为“要预测未来动作序列”的查询机制；论文里用词表最后 H=30 个 token 作为 query

Planner 的输出（关键）

- 预测未来 1 秒的动作序列（30Hz，30 steps）：$At=[at,…,at+H]A_t=[a_t,\dots,a_{t+H}]At=[at,…,at+H]$EgoVLA Learning Vision-Language…
- 动作空间是**人类腕+手**：
  - 手腕：相机坐标系下的 3D 平移 + rot6D 旋转EgoVLA Learning Vision-Language…
  - 手：MANO 的 15 维 PCA 参数EgoVLA Learning Vision-Language…
- 论文明确：EgoVLA “给视觉历史、语言、当前手姿态 → 预测未来几步的人类动作”，再通过 IK/retargeting 转成机器人动作

planner/controller 语义上

这是一个**局部 MPC 风格**的 planner：每次滚动预测一个短 horizon 的“动作轨迹片段”，但不显式求解约束优化（约束被“学习进网络参数”+“后端控制器”承担）。

语言在这里更像“局部目标/操作模式选择器”（立即要做什么），而不是长程任务分解

***

Controller

显式的、工程化的控制链：把 Planner 输出的“人类动作轨迹”可靠地落到机器人 DOF 与低层控制上

(A) 统一动作空间：人–机之间的“接口协议”

- 核心是 **Unified Action Space**：用 MANO 参数作为人手与机器人手的共享表示
- 对机器人手：通过优化 MANO 参数，使其产生的指尖位置匹配机器人手指尖位置（SmoothL1 等）
- 这样可以在不改架构的情况下，用机器人示范直接 fine-tune

(B) 腕部控制：轨迹 → 末端位姿 → IK → 关节

- 预测的 wrist pose 先做 3D 变换对齐坐标系，再用 IK 解算机械臂关节角
- 推理时也同样：wrist pose → end-effector pose → IK

(C) 手指控制：MANO → 指尖关键点 → MLP → 手指关节

- MANO 参数先前向运动学得到 3D hand keypoints / fingertip positions，再用轻量 MLP 映射到机器人手指关节命令
- 论文给出该映射的指尖误差量级与有效性说明

(D) 最底层：执行与控制频率

- benchmark 中：手臂用末端控制（end-effector control），手用 PD joint control；控制频率 30Hz

***

三段之间“共享知识”的机制

语义在 planner，物理在 controller，中间怎么共享知识

它主要靠 **两个接口**：

接口 1：统一动作空间（MANO）把“意图”变成“可执行几何”

- Planner 输出的不是抽象离散动作，而是**几何可解释的腕位姿 + 手形参数**
- Controller 把它映射到机器人 DOF（IK + retargeting）
- 把“语义选择的动作方式”压缩成一个跨具身可对齐的几何中间层

接口 2：短时域轨迹序列（1 秒、30Hz）把“计划”变成“控制友好信号”

- Planner 直接给出未来序列（而不是单步），让 Controller 可以稳定跟踪、抗抖动，并在执行侧处理动态误差（尤其是手臂/手指控制）

***

**World Model（隐式）**：VLM 把 egocentric 视觉历史 + 指令编码成“当前交互进程与可供性”的表征

**Planner（学习式局部规划）**：action head 在统一动作空间里生成未来 1 秒的“腕+手”轨迹序列

**Controller（显式可解释）**：用 MANO 统一空间 + IK/retargeting + PD，把轨迹可靠落到机器人关节