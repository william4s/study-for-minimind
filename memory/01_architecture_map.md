# 模型结构地图

## 阅读目标

本文件用于回答三个问题：

1. 模型由哪些核心模块组成
2. 模块之间如何连接
3. 每个模块在训练与推理中承担什么职责

## 第一层：宏观结构

建议先从 `model/model_minimind.py` 补齐以下内容：

- Token Embedding
- Position / RoPE 相关逻辑
- Attention
- MLP / FFN
- Dense 与 MoE 的差异
- Norm
- LM Head
- generate / KV cache 相关实现

## 第二层：需要补的阅读清单

### 模块与职责

- `model/model_minimind.py`
  - 记录模型主类
  - 记录 forward 输入输出
  - 记录 loss 在哪里算
  - 记录 generate 路径

- `model/model_lora.py`
  - 记录 LoRA 注入方式
  - 记录哪些层被替换
  - 记录训练参数如何冻结/解冻

## 第三层：阅读记录模板

## 2026-03-29

### 已确认
- 仓库的主模型实现位于 `model/model_minimind.py`
- LoRA 相关实现位于 `model/model_lora.py`

### 待补充
- Attention 的张量形状流转
- RoPE 的具体接入点
- KV cache 的保存与复用方式
- Dense 与 MoE 的前向差异

## 建议记录方式

每次读完一个模块，按下面格式补充：

```md
## 日期

### 文件
- `model/model_minimind.py`

### 模块
- Attention

### 作用
- ...

### 输入输出
- 输入张量形状：
- 输出张量形状：

### 关键实现
- ...

### 我的疑问
- ...
```

