[TOC]

## PROJECT

- [github.com](https://github.com/yuanmaoxun/Awesome-RGBT-Fusion);
- [![全球 Web 图标](image/%E5%A4%9A%E6%A8%A1%E6%80%81/ODLS.b2099a11-ca12-45ce-bede-5df940e38a48)Githubhttps://github.com › VisionVerse › Awesome-RGBT](https://github.com/VisionVerse/Awesome-RGBT);
- 

## Defination

**多模态（Multimodal）** 是指系统或模型能够处理、理解或生成**多种不同类型的数据模态**（如文本、图像、音频、视频、传感器数据等），并通过这些模态的**协同与融合**实现更全面、鲁棒的信息分析或交互。

## 多模态经典论文 -模型

### Progressive Fusion for Multimodal Integration ICLR2024

来自各种来源的多模式信息的集成已被证明可以提高机器学习模型的性能。该文提出了一种称为渐进融合的迭代表示细化方法，这是一种模型无关技术，通过向后连接使早期层可以使用后期融合表示，提高了表示的表达能力。渐进融合避免了使用后期融合时出现的信息丢失，同时保留了后期融合设计的优势

![img](image/multimodal/755f3e1bf3a4002f49117bbb6b39de4e.png)

（[来源](https://blog.csdn.net/2401_84204207/article/details/143505507)）

### 传统经典融合方法

#### 1 提取特征后并转换到同一特征空间后进行特征融合

代表论文：DeepFusion:Lidar-Camera Deep Fusion for Multi-Modal 3D Object Detection

#### 2 在encoding过程中逐步融合

代表论文：DBCNet: Dynamic Bilateral Cross-Fusion Network for RGB-T Urban Scene Understanding in Intelligent Vehicles

#### 3 分别进行encoding特征提取后，融合特征图

代表论文：CEKD:Cross Ensemble Knowledge Distillation for Augmented Fine-grained Data

#### 4 在图像编码前融合

代表论文：Rethinking multi-exposure image fusion with extreme and diverse exposure levels: A robust framework based on Fourier transform and contrastive learning

#### 5 根据不同模态生成对应的策略，进行策略融合

代表论文：Multi-modal policy fusion for end-to-end autonomous driving

#### 6 分别编码两种模态，并依据结果进行对比学习

代表论文：Multi-modal contrastive mutual learning and pseudo-label re-learning for semi-supervised medical image segmentation
