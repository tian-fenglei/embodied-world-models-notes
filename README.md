# 具身智能与 World Model 资料整理

这是一个面向中文读者的资料整理仓库，梳理 **具身智能（Embodied Intelligence / Embodied AI）** 与 **World Model** 的发展脉络、关键范式、最新进展与延伸阅读。

## 这份整理回答什么问题

- 具身智能和 World Model 各自是什么
- 它们的发展脉络如何演化
- 2024-2025 的最新趋势是什么
- 关键论文、项目、工作坊和综述有哪些
- 适合继续深入阅读的入口在哪里

## 核心结论

1. **World Model 已经从“预测视频”走向“支持决策”**
   - 早期强调环境建模与序列预测
   - 近年更关注规划、控制、交互式生成与长期决策

2. **具身智能正在从“感知-控制”走向“认知-行动一体化”**
   - LLM / MLLM 负责语义理解、任务分解、推理
   - World Model 负责环境动力学、未来状态预测、规划支持
   - VLA（Vision-Language-Action）是当前重要融合方向

3. **2024-2025 的明显趋势**
   - 视频生成式世界模型更强，开始服务于机器人与自动驾驶
   - 3D / 多模态 / 动作条件的 world model 更受关注
   - 评测从静态生成质量转向“能否帮助策略学习和决策”
   - 数据瓶颈仍然是具身智能的主要限制

## 发展脉络（简版）

### 1) 起源：认知科学与模型化思维
- World Model 的思想最初来自认知科学：智能体需要在脑中“模拟世界”来做推理与规划。
- 这类思想后来进入强化学习与机器人学。

### 2) 强化学习阶段：可预测的环境动力学
- 代表方向：model-based RL
- 目标：学习环境动态，在内部滚动预测，用更少交互完成学习
- 这一阶段重点是样本效率与规划能力

### 3) 表征学习阶段：潜空间中的世界建模
- 将高维视觉输入压缩到 latent space 中建模
- 代表思路包括 latent dynamics、self-supervised prediction、JEPA 类方法
- 优点是更高效，适合复杂视觉场景

### 4) 生成式阶段：从预测走向生成
- 生成式视频模型、交互式场景生成模型开始承担 world model 的角色
- 重点不只是“预测下一帧”，而是“生成可控、可交互、符合物理规律的未来”

### 5) 具身智能融合阶段：服务机器人与真实世界行动
- World Model 成为具身智能体的“内部模拟器”
- 与语言模型、视觉模型、动作模型耦合，形成认知与行动统一框架
- 重点从离线评测转向真实任务、长程规划、操作与安全

## 最新进展（2024-2025）

### A. 具身世界模型开始系统化
- 2025 年已有系统综述开始从：
  - 模型架构
  - 训练范式
  - 应用场景
  - 评估体系
  四个维度整理具身世界模型。
- 这说明领域正从“点状工作”进入“框架化整理”阶段。

### B. 重点从“看起来像视频”转向“对决策有用”
- 新工作更强调：
  - action-conditioned prediction
  - long-horizon planning
  - policy evaluation reliability
  - downstream data augmentation
- 评价不再只看画面质量，也看是否能帮助策略优化。

### C. VLA 与 world model 深度融合
- 视觉-语言-动作模型成为机器人研究热点。
- World Model 为 VLA 提供：
  - 环境演化预测
  - 任务执行的未来想象
  - 对动作后果的推演

### D. 3D / 场景级 / 物理约束建模受到重视
- 仅靠 2D 视频预测已不够。
- 研究逐步转向：
  - 3D 场景建模
  - 物理一致性约束
  - 可操作对象与接触建模
  - 更强的 sim2real 迁移

### E. 自动驾驶与机器人是最重要的落地方向
- 自动驾驶：高频、连续决策，对未来轨迹与交互预测需求强
- 机器人：需要在真实物理世界里做长程规划与精细操作

## 代表性资料

### 综述 / 系统整理
- **Embodied AI: From LLMs to World Models**（IEEE, 2025）
- **具身世界模型综述**（清华团队，2025）
- **Embodied World Models for Decision Making**（工作坊与论文集合）

### 关键方向
- Model-based reinforcement learning
- Latent world models / latent dynamics
- Video generation as world models
- VLA models for robotics
- Sim2Real / physical consistency
- World model for autonomous driving

### 相关工作坊 / 会议材料
- NeurIPS 2025 Workshop: Embodied World Models for Decision Making

## 推荐阅读顺序

1. 先看 `timeline.md`，快速建立脉络
2. 再看 `latest-progress.md`，了解最近一年发生了什么
3. 然后看 `reading-list.md`，按方向深入
4. 最后看 `references.md`，跳到原始来源

## 说明

- 本仓库是面向学习与追踪趋势的资料整理，不是原始研究论文。
- 内容以公开资料为基础，适合做入门、汇报、选题和进一步检索的起点。

