# 训练流程记忆

## 总体目标

本文件用于建立“训练阶段 -> 脚本 -> 数据 -> 目标函数 -> 产物”的映射。

## 训练阶段总表

| 阶段 | 目标 | 主要脚本 |
| --- | --- | --- |
| Tokenizer | 训练或准备分词器 | `trainer/train_tokenizer.py` |
| Pretrain | 学语言建模能力 | `trainer/train_pretrain.py` |
| Full SFT | 学指令跟随与基础对话/工具调用格式 | `trainer/train_full_sft.py` |
| LoRA SFT | 参数高效微调 | `trainer/train_lora.py` |
| DPO | 偏好对齐 | `trainer/train_dpo.py` |
| PPO / GRPO | 强化学习式对齐 | `trainer/train_ppo.py` / `trainer/train_grpo.py` |
| Agentic RL | 多轮工具调用与智能体训练 | `trainer/train_agent.py` |
| Distillation | 蒸馏 | `trainer/train_distillation.py` |

## 数据与训练脚本的对应关系

当前仓库里已经能看到的数据示例：

- `dataset/pretrain_t2t_mini.jsonl`
- `dataset/sft_t2t_mini.jsonl`

后续阅读训练脚本时，重点补清：

- 每个脚本默认读取哪个数据文件
- 期望的样本字段是什么
- label 是如何构造的
- mask 是如何处理的
- padding / truncation 规则是什么

## 关键问题

阅读每个训练脚本时，优先回答：

1. 模型输入是什么
2. loss 在哪里算
3. optimizer / lr scheduler 如何配置
4. checkpoint 如何保存
5. 日志如何输出
6. 是否支持断点续训

## 2026-03-29 初始备注

- 训练脚本集中在 `trainer/`
- 推理与服务脚本集中在 `scripts/`
- 需要后续继续把每个脚本的参数、数据格式、训练产物补完整

