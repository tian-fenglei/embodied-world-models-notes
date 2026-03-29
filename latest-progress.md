# 最新进展（2024-2025）

## 1. 具身世界模型开始形成明确研究版图
- 2025 年的综述性工作把领域分成：
  - 模型架构
  - 训练范式
  - 应用场景
  - 评估体系
- 这意味着该方向已经从探索期进入梳理期。

## 2. 代表性方向：Embodied World Models for Decision Making
- 关注点：把 world model 变成决策工具，而不仅是视觉生成器。
- 重点主题：
  - model-based RL
  - 长程规划
  - sim2real
  - VLA
  - autonomous driving

## 3. 代表性论文 / keynote / oral 主题
- Video Prediction for Robot Actions
- Envisioning Embodied Environments with Action Condition
- Structuring and Dissecting Planning Representations and Paradigms in VLA Models
- Robotic World Model: A Neural Network Simulator for Robust Policy Optimization in Robotics

## 4. 与 LLM 的融合更务实
- LLM 更多承担：任务分解、常识推理、语言指令理解、程序生成。
- World Model 更多承担：环境演化、行动后果预测、规划滚动。
- 组合趋势是：语言负责“想什么”，世界模型负责“会发生什么”。

## 5. 数据和评测成为瓶颈
- 机器人数据远少于语言数据。
- 数据质量、动作覆盖、物理一致性不足。
- 评测还没有统一标准，尤其是：
  - 下游策略收益
  - 规划可靠性
  - 物理真实性
  - 风险控制

## 6. 产业相关信号
- 自动驾驶与机器人是 world model 最可能率先规模落地的两个领域。
- humanoid / embodied AI 创业和投资继续升温。
