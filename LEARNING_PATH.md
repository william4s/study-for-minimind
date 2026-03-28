# MiniMind 学习路径规划

## 学习目标

目标不是只会运行命令，而是建立下面这条完整认知链：

数据 -> Tokenizer -> 模型结构 -> 前向传播 -> loss -> 训练脚本 -> 推理接口 -> 对齐阶段

最终希望你能做到：

- 能独立解释主模型结构
- 能独立跑通最小训练流程
- 能看懂不同训练阶段为什么要分开
- 能对一个小改动做出可验证实验
- 能把项目迁移到自己的小数据集上

## 阶段 1：建立全局地图

### 目标

先知道仓库里有什么、每个目录做什么、训练全链路有哪些阶段。

### 建议阅读

- `README.md`
- `dataset/dataset.md`
- `AGENTS.md`
- `memory/00_project_overview.md`
- `memory/02_training_pipeline.md`

### 完成标准

- 能口头说明 `model/`、`dataset/`、`trainer/`、`scripts/` 分别负责什么
- 能说出 Pretrain、SFT、DPO、GRPO、Agentic RL 的大致区别

## 阶段 2：啃透模型结构

### 目标

读懂主模型代码，不要求一次掌握所有细节，但要建立前向传播主线。

### 建议阅读

- `model/model_minimind.py`
- `model/model_lora.py`
- `memory/01_architecture_map.md`

### 重点问题

- token 是怎样变成 hidden states 的
- attention 在哪里实现
- rope 在哪里接入
- lm head 如何得到 logits
- loss 是在哪里计算的

### 完成标准

- 能从输入 token 讲到输出 logits
- 能指出 attention、mlp、norm、lm head 的代码位置

## 阶段 3：读懂数据与预训练

### 目标

弄清楚样本是如何被编码、padding、mask、送进模型的。

### 建议阅读

- `dataset/lm_dataset.py`
- `dataset/pretrain_t2t_mini.jsonl`
- `trainer/train_pretrain.py`
- `memory/03_code_reading_log.md`

### 重点问题

- dataset 返回哪些字段
- labels 是复制 input_ids 还是另行构造
- truncation 的位置和规则是什么
- batch collate 是如何做的

### 完成标准

- 能解释预训练脚本的数据流
- 能独立修改一个小参数并理解影响

## 阶段 4：读懂 SFT 与 LoRA

### 目标

理解“继续训练”与“参数高效微调”的差异。

### 建议阅读

- `trainer/train_full_sft.py`
- `trainer/train_lora.py`
- `model/model_lora.py`

### 重点问题

- full finetune 和 lora finetune 的参数更新范围有什么不同
- instruction 数据的 label mask 怎么做
- chat template 如何影响训练样本

### 完成标准

- 能解释为什么同样是 SFT，还要区分 full 和 LoRA
- 能跑通一次最小 SFT 或 LoRA 流程

## 阶段 5：读懂偏好对齐与强化学习

### 目标

把 DPO、PPO、GRPO、Agentic RL 的实现边界搞清楚。

### 建议阅读

- `trainer/train_dpo.py`
- `trainer/train_ppo.py`
- `trainer/train_grpo.py`
- `trainer/train_agent.py`
- `trainer/rollout_engine.py`

### 重点问题

- 每种方法的训练样本长什么样
- 奖励或偏好信号在哪里进入训练
- rollout engine 负责什么
- 为什么 Agentic RL 比普通 SFT 更复杂

### 完成标准

- 能说清每个脚本解决什么问题
- 能画出至少一条从输入到 reward/loss 的流程

## 阶段 6：推理、评估与服务

### 目标

把训练得到的模型真正用起来。

### 建议阅读

- `scripts/chat_api.py`
- `scripts/serve_openai_api.py`
- `scripts/web_demo.py`
- `eval_llm.py`
- `scripts/eval_toolcall.py`

### 完成标准

- 能本地跑通一次推理
- 能解释 tokenizer、模型权重、生成配置之间的关系
- 能说明服务接口与训练脚本之间复用了什么

## 建议学习节奏

### 第 1 周

- 建立全局目录认知
- 阅读 README
- 建立记忆文档使用习惯

### 第 2 周

- 精读 `model/model_minimind.py`
- 画出模型前向主线

### 第 3 周

- 精读 `dataset/lm_dataset.py` 和 `train_pretrain.py`
- 跑通最小预训练或最小推理

### 第 4 周

- 阅读 SFT / LoRA
- 对比不同训练阶段的数据和 loss

### 第 5 周及以后

- 进入 DPO / PPO / GRPO / Agentic RL
- 一边读一边做小实验

## 学习方法建议

- 不要求第一次就读完整个文件，先抓主干
- 每看完一个文件，必须写一句“这个文件到底负责什么”
- 每遇到一个不懂的函数，先定位它的输入输出，再看细节
- 每完成一个阶段，都做一次最小运行验证

## 输出物要求

学习过程中至少持续维护这些文档：

- `memory/01_architecture_map.md`
- `memory/03_code_reading_log.md`
- `memory/04_experiment_log.md`
- `memory/05_questions_and_insights.md`

如果这四个文件持续更新，你对项目的理解会越来越稳，而不是每次重新开始。
