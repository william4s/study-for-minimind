# 代码阅读日志

本文件用于记录每次阅读代码的阶段性理解。

## 2026-03-29

### 本次目标
- 先搭建长期阅读记录骨架

### 已定位的核心文件
- `model/model_minimind.py`
- `dataset/lm_dataset.py`
- `trainer/train_pretrain.py`
- `trainer/train_full_sft.py`
- `trainer/train_dpo.py`
- `trainer/train_grpo.py`
- `trainer/train_agent.py`
- `trainer/rollout_engine.py`
- `scripts/chat_api.py`

### 当前理解
- 这个仓库把训练阶段拆得比较清楚，适合按阶段学习
- 根目录 `README.md` 提供了项目全局视角
- 真正需要深入啃的是 `model/`、`dataset/`、`trainer/`

### 下一次建议阅读顺序
1. `model/model_minimind.py`
2. `dataset/lm_dataset.py`
3. `trainer/train_pretrain.py`

### 待回答问题
- 模型 forward 的输入输出结构具体是什么
- 训练数据在 dataset 层是否已经做好 label 对齐
- 推理脚本和训练脚本共用哪些配置

## 模板

```md
## 日期

### 阅读文件
- `path/to/file.py`

### 我确认的事实
- ...

### 我当前的理解
- ...

### 还没搞懂的地方
- ...

### 下次继续看什么
- ...
```

