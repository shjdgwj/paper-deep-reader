# Paper Deep Reader

面向单篇学术论文的精读 Skill，从直观解释进入数学建模、公式推导、定理证明和图表分析。适用于数学、统计、信号处理、算法及其他相关领域，默认用中文讲解。

本版为 **2.0.0**。Skill 本身是一份 Markdown 指令，无需运行附带脚本；论文读取、图片查看和计算由所用 Agent 提供。

## 安装

1. 下载本仓库，或运行：

   ```bash
   git clone https://github.com/shjdgwj/paper-deep-reader.git
   ```

2. 将仓库内的 `skills/paper-deep-reader/` 文件夹复制到 Agent 的 Skills 目录。Pi 的全局目录为 `~/.pi/agent/skills/`。
3. 重启 Agent 或重新加载 Skills。

安装后，目标目录应包含 `paper-deep-reader/SKILL.md`。其他支持 `SKILL.md` 的 Agent 可按各自的安装方式加载。

## 使用

提供论文全文及需要的附录，再提出阅读要求。例如：

> 使用 paper-deep-reader 精读这篇论文。从零背景讲起，用同一个最小算例走通核心方法，逐步推导关键公式，并结合原文图表解释实验证据。

也可以缩小范围：

> 使用 paper-deep-reader，只讲清公式（12）到公式（16）的推导。解释每个符号、矩阵维度和每一步使用的数学依据。

默认完整报告包含核心思想、背景与动机、核心方法、实验与结果、贡献与影响、结论六部分。支持速览、定点讲解、审稿和复现分析。

## 文件

- [`skills/paper-deep-reader/SKILL.md`](skills/paper-deep-reader/SKILL.md)：完整 Skill 指令。
- [`plugin.json`](plugin.json)：通用插件描述。
- [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json)：Codex 插件描述，指向 `skills/`。

## 来源

本版融合 Paper Deep Reader 的教学结构[^1]与 Paper Reading 的数学分析要求[^2]，并加入反防御性写作约束。具体融合说明保留在 Skill 末尾，上游版权与许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

[^1]: Linwei-Chen， [Paper Deep Reader](https://github.com/Linwei-Chen/paper-deep-reader-skill)。
[^2]: ddhh-gif， [Paper Reading](https://github.com/ddhh-gif/paper-reading-skill)。
