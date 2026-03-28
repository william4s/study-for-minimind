# 项目总览记忆

## 项目定位

`MiniMind` 是一个面向学习与复现的小语言模型项目，强调：

- 从 0 理解模型结构
- 从 0 理解训练链路
- 用极小模型规模降低实验成本
- 尽量用原生 PyTorch 实现关键算法

## 当前仓库中的关键目录

- `model/`：模型结构、LoRA 相关实现、Tokenizer 配置
- `dataset/`：数据集定义与示例数据
- `trainer/`：预训练、SFT、DPO、PPO、GRPO、Agentic RL 等训练脚本
- `scripts/`：推理、转换、评估、服务接口、Web Demo
- `minimind-3/`：模型发布物与配置文件
- `images/`：README 配图

## 当前学习重点

建议聚焦以下主线：

1. 模型结构如何实现
2. 数据如何组织成训练输入
3. 不同训练阶段的损失函数分别是什么
4. 推理阶段如何复用训练得到的模型与 tokenizer

## 当前环境约定

- Conda 环境：`minimind`
- 工作目录：`/home/shiwc24/code/courses/minimind`

## 常见入口文件

- `README.md`
- `model/model_minimind.py`
- `dataset/lm_dataset.py`
- `trainer/train_pretrain.py`
- `trainer/train_full_sft.py`
- `trainer/train_dpo.py`
- `trainer/train_grpo.py`
- `trainer/train_agent.py`

## 维护方式

本文件只记录“稳定事实”，不记录临时推测。

