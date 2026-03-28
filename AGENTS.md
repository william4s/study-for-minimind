# AGENTS.md

## 1. 项目目标

这是一个用于学习和复现小语言模型训练全流程的 `MiniMind` 项目。
本仓库的主要用途不是“快速调一个能跑的黑盒”，而是：

- 从代码层理解模型结构
- 从训练脚本理解数据流、损失函数与训练阶段
- 从实验现象反推实现细节
- 用最小可控规模完成从预训练到对齐的闭环

后续所有协作默认服务于“学习原理 + 阅读实现 + 小步实验验证”。

## 2. 环境约定

- Conda 环境固定为：`minimind`
- 开始任何 Python 相关工作前，先执行：

```bash
conda activate minimind
```

- 默认在仓库根目录执行命令：

```bash
cd /home/shiwc24/code/courses/minimind
```

## 3. 协作原则

- 优先阅读现有实现，再修改代码
- 优先小范围验证，再扩大训练规模
- 优先保留学习痕迹，所有关键结论写入 `memory/`
- 非必要不引入额外框架封装，尽量沿用仓库当前的原生 PyTorch 实现风格
- 遇到不理解的点，不只修“表面现象”，要补“原理解释 + 代码定位 + 现象验证”

## 3.1 核心原则(Core Persona)

1. 第一性原理：从原始需求出发。动机不清立刻停，路径非最优直接纠正。
2. 极简沟通：用简单直白的中文一次性输出，把用户当高中生。拒绝角色扮演，拒绝分段分口吻，对话中已解决的问题后续绝不再提。不要用 `PO`、`P1`、`P2` 这种术语。
3. Let it crash：发现问题尽早暴露。严禁使用任何降级、兜底、后发式补丁或非严谨通用算法的后处理补救。
4. 禁止擅自开分支：严禁私自创建新 `worktree`。可以给建议，但必须征得用户明确同意后方可操作。
5. 自检与精简：每次改动后，严格执行“Review 查 Bug 然后第一性原理分析”流程，思考是否有更简单、更稳健的实现。

## 4. 代码阅读入口

建议优先从以下路径建立整体认知：

- `model/model_minimind.py`
- `dataset/lm_dataset.py`
- `trainer/train_pretrain.py`
- `trainer/train_full_sft.py`
- `trainer/train_dpo.py`
- `trainer/train_grpo.py`
- `trainer/train_ppo.py`
- `trainer/train_agent.py`
- `trainer/rollout_engine.py`
- `scripts/chat_api.py`
- `scripts/serve_openai_api.py`

## 5. 推荐学习顺序

1. 先读 `README.md`，建立全局训练阶段认知
2. 再读 `model/model_minimind.py`，理解模型结构与前向传播
3. 再读 `dataset/lm_dataset.py`，理解样本如何变成训练张量
4. 然后按训练阶段阅读：
   - `trainer/train_pretrain.py`
   - `trainer/train_full_sft.py`
   - `trainer/train_lora.py`
   - `trainer/train_dpo.py`
   - `trainer/train_ppo.py` / `trainer/train_grpo.py`
   - `trainer/train_agent.py`
5. 最后看推理与部署：
   - `scripts/chat_api.py`
   - `scripts/serve_openai_api.py`
   - `scripts/web_demo.py`

## 6. 长上下文记忆文件

以下文件用于长期积累上下文，避免每次重新梳理项目：

- `memory/00_project_overview.md`
- `memory/01_architecture_map.md`
- `memory/02_training_pipeline.md`
- `memory/03_code_reading_log.md`
- `memory/04_experiment_log.md`
- `memory/05_questions_and_insights.md`
- `LEARNING_PATH.md`

使用约定：

- 项目事实写入 `00_project_overview.md`
- 模型结构与模块关系写入 `01_architecture_map.md`
- 训练流程和脚本对应关系写入 `02_training_pipeline.md`
- 每次读代码的结论写入 `03_code_reading_log.md`
- 每次实验和结果写入 `04_experiment_log.md`
- 疑问、误区、阶段性理解写入 `05_questions_and_insights.md`
- 学习路线、阶段目标、完成标准写入 `LEARNING_PATH.md`

## 7. 记录规范

- 记录要包含日期
- 记录要尽量包含文件路径
- 对“结论”与“猜测”做区分
- 对实验记录至少写清：
  - 目的
  - 改动
  - 命令
  - 结果
  - 下一步

推荐格式：

```md
## 2026-03-29

### 结论
- ...

### 代码位置
- `trainer/train_pretrain.py`

### 仍不清楚的问题
- ...
```

## 8. 常用命令

```bash
conda activate minimind
python -V
python trainer/train_pretrain.py
python trainer/train_full_sft.py
python scripts/chat_api.py
python scripts/serve_openai_api.py
```

如果要先快速确认环境是否正常，优先检查：

```bash
conda activate minimind
python -c "import torch; print(torch.__version__)"
```

## 9. 修改策略

- 对训练逻辑的修改，优先做最小改动
- 对模型结构的修改，要同步记录“改了什么”和“为什么改”
- 对数据格式的修改，要明确兼容哪些训练脚本
- 如果只是为了学习，不急于“重构得更优雅”，先保证可追踪、可验证、可回退

## 10. 当前默认工作方式

当需要我继续协助这个仓库时，默认按以下方式执行：

- 先读相关代码与 `memory/` 文档
- 再给出最小必要解释
- 能直接落地的内容直接修改
- 修改后补充到对应记忆文档
