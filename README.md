**English** | [简体中文](https://github.com/lql341/lql341/blob/master/README.zh-CN.md)

# Hi, I'm Dr. Marshall 👋

I work on **AI Infra at Zhipu AI (Z.ai)**, building infrastructure for large-scale LLM inference, and I build tools for HPC and scientific computing, connecting AI agents with real cluster workflows.

Current focus: **LLM inference infrastructure, SCNet, Slurm, Hygon DCU/HIP, and developer tools.**

[Personal site](https://lql341.github.io) · [Engineering portfolio](https://github.com/lql341/lql341.github.io)

## Featured Projects

| Project | What it does |
| --- | --- |
| [scnet-hpc](https://github.com/lql341/scnet-hpc) | Agent skill for SCNet cluster access, Slurm workflows, and Hygon DCU environments. |
| [scnet-app](https://github.com/lql341/scnet-app) | A meta-skill for adapting HPC, AI4S, and scientific applications to SCNet, producing installable application skills, cluster runtime packages, and verification evidence. |
| [dsh-scnet](https://github.com/lql341/dsh-scnet) | A community SCNet bundle for DeepSeek Harness, providing SSH/OpenAPI access, Slurm job management, file operations, and Notebook resource discovery. |
| [deepseek-harness-linux-desktop](https://github.com/lql341/deepseek-harness-linux-desktop) | Unofficial Linux x64 desktop port patch set for DeepSeek Harness, with Debian packaging and platform integration. |
| [scnet-ocrdrop](https://github.com/lql341/scnet-ocrdrop) | A Slurm-native document parsing queue with pluggable OCR backends. |
| [scientific-dcu-porting](https://github.com/lql341/scientific-dcu-porting) | A skill and engineering playbook for porting CFD/PDE and scientific computing workloads to Hygon DCU/DTK/HIP. |

## Where to Start

- **Operate a cluster or manage jobs:** [scnet-hpc](https://github.com/lql341/scnet-hpc).
- **Adapt your own scientific application:** [scnet-app](https://github.com/lql341/scnet-app).
- **Use SCNet from DeepSeek Harness:** [dsh-scnet](https://github.com/lql341/dsh-scnet).

## SCNet Ecosystem

**Cluster infrastructure → application integration → workload verification**

[scnet-hpc](https://github.com/lql341/scnet-hpc) provides the cluster foundation.
[scnet-app](https://github.com/lql341/scnet-app) builds on it to author application skills and standardize packaging and verification.
[scnet-hashcat](https://github.com/lql341/scnet-hashcat) is an engineering example of Slurm orchestration, DCU execution, packaging, and result verification; its role here is to demonstrate the integration workflow.

Related tools:

- [scnet-aichat](https://github.com/lql341/scnet-aichat) — An SSH/OpenAPI, Slurm-backed AI chat client for SCNet HPC.
- [codex-scnet-hpc](https://github.com/lql341/codex-scnet-hpc) — A Codex skill-only plugin for SCNet HPC workflows.

## AI Infra and LLM Inference

- [DeepInfer](https://github.com/lql341/DeepInfer) — My fork of DeepInfer, a high-performance, large-scale inference framework for DeepSeek models.
- [dcu-model-test](https://github.com/lql341/dcu-model-test) — Adaptation matrix for large-model inference on domestic DCUs (BW1000 / K100-AI): 21 entries across models, cards, frameworks, and precisions, with one-command reproduction, 6-tier benchmarks, and 63 documented pitfalls.

## Developer Tools

- [dsh-TUI](https://github.com/lql341/dsh-TUI) — Fork of a terminal UI plugin for DeepSeek Harness.
- [dsh-astra](https://github.com/lql341/dsh-astra) — Terminal visualization tools.

## Scientific Computing and CFD

- [OneFLOW](https://github.com/lql341/OneFLOW) — My fork of the OneFLOW CFD and multiphysics simulation project.
- [scientific-dcu-porting](https://github.com/lql341/scientific-dcu-porting) — Reusable guidance for scientific software porting to DCU/HIP.

---

*One Button Dream*
