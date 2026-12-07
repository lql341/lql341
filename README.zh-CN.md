[English](https://github.com/lql341) | **简体中文**

# 你好，我是 Dr. Marshall 👋

我现在在智谱（Zhipu AI / Z.ai）从事 AI Infra 工作，构建大规模 LLM 推理基础设施；同时开发面向高性能计算（HPC）和科学计算的工具，让 AI 智能体接入实际的集群工作流程。

目前关注：**大模型推理基础设施、SCNet、Slurm、海光 DCU/HIP，以及开发者工具。**

[个人网站](https://lql341.github.io) · [工程作品与技术报告](https://github.com/lql341/lql341.github.io)

## 代表项目

| 项目 | 简介 |
| --- | --- |
| [scnet-hpc](https://github.com/lql341/scnet-hpc) | 面向 SCNet 集群访问、Slurm 工作流程和海光 DCU 环境的智能体技能。 |
| [scnet-app](https://github.com/lql341/scnet-app) | 将 HPC、AI4S 和科学软件接入 SCNet 的元技能，生成可安装的应用技能、集群运行包及验证证据。 |
| [dsh-scnet](https://github.com/lql341/dsh-scnet) | 面向 DeepSeek Harness 的社区 SCNet 工具包，提供 SSH/OpenAPI 接入、Slurm 任务管理、文件操作和 Notebook 资源发现。 |
| [deepseek-harness-linux-desktop](https://github.com/lql341/deepseek-harness-linux-desktop) | DeepSeek Harness 的非官方 Linux x64 桌面移植补丁集，包含 Debian 打包和平台集成。 |
| [scnet-ocrdrop](https://github.com/lql341/scnet-ocrdrop) | 基于 Slurm 调度的文档解析队列，支持可插拔的 OCR 后端。 |
| [scientific-dcu-porting](https://github.com/lql341/scientific-dcu-porting) | 将 CFD/PDE 及科学计算任务移植到海光 DCU/DTK/HIP 的技能与工程实践指南。 |

## 从哪里开始

- **操作集群、管理任务：** [scnet-hpc](https://github.com/lql341/scnet-hpc)。
- **适配自己的科学应用：** [scnet-app](https://github.com/lql341/scnet-app)。
- **在 DeepSeek Harness 中使用 SCNet：** [dsh-scnet](https://github.com/lql341/dsh-scnet)。

## SCNet 工具体系

**集群基础设施 → 应用接入 → 任务验证**

[scnet-hpc](https://github.com/lql341/scnet-hpc) 提供集群基础能力。
[scnet-app](https://github.com/lql341/scnet-app) 在此基础上编写应用技能，并规范打包和验证流程。
[scnet-hashcat](https://github.com/lql341/scnet-hashcat) 是 Slurm 任务编排、DCU 执行、打包及结果验证的工程示例，用于演示应用接入流程。

相关工具：

- [scnet-aichat](https://github.com/lql341/scnet-aichat) — 通过 SSH/OpenAPI 接入 SCNet HPC、由 Slurm 调度支持的 AI 对话客户端。
- [codex-scnet-hpc](https://github.com/lql341/codex-scnet-hpc) — 面向 SCNet HPC 工作流程、仅包含技能的 Codex 插件。

## AI Infra 与大模型推理

- [DeepInfer](https://github.com/lql341/DeepInfer) — 我维护的 DeepInfer Fork，面向 DeepSeek 模型的高性能大规模推理框架。
- [dcu-model-test](https://github.com/lql341/dcu-model-test) — 国产 DCU（BW1000 / K100-AI）大模型推理适配总仓：21 条目 × 模型/卡型/框架/精度，含一键复现、6 档基准、63 条踩坑与官方产物。

## 开发者工具

- [dsh-TUI](https://github.com/lql341/dsh-TUI) — DeepSeek Harness 终端界面插件的 Fork。
- [dsh-astra](https://github.com/lql341/dsh-astra) — 终端可视化工具。

## 科学计算与计算流体力学（CFD）

- [OneFLOW](https://github.com/lql341/OneFLOW) — 我维护的 OneFLOW CFD 与多物理场仿真项目 Fork。
- [scientific-dcu-porting](https://github.com/lql341/scientific-dcu-porting) — 面向 DCU/HIP 科学软件移植的可复用指南。

---

*One Button Dream*
