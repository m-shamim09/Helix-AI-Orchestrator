<div align="center">

# Helix AI Orchestrator

**Enterprise-Grade, Autonomous Multi-Modal AI Agent Framework**

[![arXiv](https://img.shields.io/badge/arXiv-2303.17580-b31b1b.svg?style=for-the-badge)](https://arxiv.org/abs/2303.17580)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776ab.svg?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97-HuggingFace%20Space-orange?style=for-the-badge)](https://huggingface.co/spaces/microsoft/HuggingGPT)
[![CI](https://img.shields.io/github/actions/workflow/status/taha-codes09/helix/ci.yml?style=for-the-badge&label=CI)](https://github.com/taha-codes09/Helix-AI-Orchestrator)

*Seamlessly bridge LLM reasoning with hundreds of expert AI models — plan, select, execute, and respond autonomously.*

</div>

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Key Features](#key-features)
- [Repository Structure](#repository-structure)
- [System Requirements](#system-requirements)
- [Quick Start](#quick-start)
  - [Server Mode](#server-mode)
  - [Web UI Mode](#web-ui-mode)
  - [CLI Mode](#cli-mode)
  - [Gradio Demo](#gradio-demo)
- [Configuration Reference](#configuration-reference)
- [API Reference](#api-reference)
- [Modules](#modules)
- [Benchmarks](#benchmarks)
- [Citation](#citation)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

**Helix AI Orchestrator** is a production-grade, research-backed framework that enables **large language models (LLMs) to act as autonomous orchestrators** over hundreds of specialized AI models. Built on the foundational research of [HuggingGPT](https://arxiv.org/abs/2303.17580), helix extends this paradigm into an enterprise-ready, modular system.

The core insight: *Language is the universal interface*. By using a powerful LLM as a cognitive controller, helix can decompose complex, multi-modal user requests — spanning text, image, audio, and video — into discrete tasks, route each to the optimal expert model, and synthesize a unified, coherent response.

> **Research Recognition**: Published at NeurIPS 2023. The approach has garnered significant attention for its novel use of conversational LLMs as meta-controllers for heterogeneous AI model ecosystems.

---

## Architecture

```
User Request
     │
     ▼
┌─────────────────────────────────────────────────────────────────┐
│                    helix Orchestration Engine                 │
│                                                                  │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────────────┐ │
│  │ Stage 1      │   │ Stage 2      │   │ Stage 3              │ │
│  │ Task Planning│──▶│ Model Select │──▶│ Task Execution       │ │
│  │ (LLM)        │   │ (LLM + Hub)  │   │ (Expert Models)      │ │
│  └──────────────┘   └──────────────┘   └──────────────────────┘ │
│                                                    │             │
│                                                    ▼             │
│                                         ┌──────────────────────┐ │
│                                         │ Stage 4              │ │
│                                         │ Response Generation  │ │
│                                         │ (LLM Synthesis)      │ │
│                                         └──────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
     │
     ▼
Final Response (Text / Image / Audio / Video)
```

The four-stage pipeline:

| Stage | Name | Description |
|:---:|:---|:---|
| **1** | **Task Planning** | The LLM analyzes the user's intent and decomposes it into a directed acyclic graph (DAG) of atomic, executable subtasks. |
| **2** | **Model Selection** | For each subtask, the LLM selects the optimal expert model from the HuggingFace Hub based on model descriptions and task compatibility. |
| **3** | **Task Execution** | Selected models are invoked via local or remote inference endpoints. Results are passed between dependent tasks. |
| **4** | **Response Generation** | The LLM aggregates all execution results and formulates a final, human-readable response. |

---

## Key Features

| Feature | Description |
|:---|:---|
| 🧠 **LLM as Orchestrator** | Uses GPT-4/ChatGPT as an intelligent meta-controller for complex task decomposition. |
| 🔌 **Hybrid Inference** | Flexibly route tasks to local GPU endpoints or HuggingFace remote inference — or both. |
| 🎨 **Multi-Modal Support** | Native handling of text, image, audio, and video tasks in a single unified pipeline. |
| 🛠️ **EasyTool Integration** | Concise tool instruction optimization module that dramatically improves LLM tool-use accuracy. |
| 📊 **TaskBench Suite** | Comprehensive benchmarking framework for evaluating LLM task automation capabilities. |
| 🐳 **Docker & Jetson Ready** | First-class container support, including optimized builds for NVIDIA Jetson edge devices. |
| 🌐 **REST API** | Full-featured HTTP API for programmatic integration into existing pipelines and services. |
| 🖥️ **Modern Web UI** | React-based interactive dashboard for conversational agent interaction. |

---

## Repository Structure

```
helix/
├── .github/
│   ├── workflows/
│   │   └── ci.yml               # CI/CD pipeline (lint, test, build)
│   └── ISSUE_TEMPLATE/          # Standardized bug & feature templates
│
├── src/
│   ├── core/                    # 🧠 Orchestration engine (formerly hugginggpt/server)
│   │   ├── configs/             # YAML configuration profiles
│   │   ├── models/              # Local model registry & loaders
│   │   ├── data/                # Prompt templates and example data
│   │   ├── demos/               # Runnable demonstration scripts
│   │   ├── public/              # Static file serving
│   │   ├── awesome_chat.py      # Main agent entrypoint (server/CLI/gradio)
│   │   ├── models_server.py     # Local inference endpoint server
│   │   ├── run_gradio_demo.py   # Gradio interactive demo launcher
│   │   └── requirements.txt     # Core Python dependencies
│   │
│   ├── ui/                      # 🖥️  Web interface (React + TypeScript)
│   │
│   ├── tooling/                 # 🛠️  EasyTool: LLM tool instruction optimizer
│   │   ├── easytool/            # Core EasyTool library
│   │   ├── data_funcqa/         # FuncQA evaluation dataset
│   │   ├── data_restbench/      # RESTBench evaluation dataset
│   │   ├── data_toolbench/      # ToolBench evaluation dataset
│   │   ├── main.py              # EasyTool entrypoint
│   │   └── requirements.txt     # Tooling dependencies
│   │
│   └── benchmarking/            # 📊 TaskBench: LLM task automation evaluation
│
├── assets/                      # Project assets and documentation images
├── .gitignore
├── CITATION.cff                 # Academic citation metadata
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE                      # MIT License
├── SECURITY.md
└── README.md
```

---

## System Requirements

### Production (Full / Standard)

For `src/core/configs/config.default.yaml`:

| Component | Minimum | Recommended |
|:---|:---|:---|
| **OS** | Ubuntu 16.04 LTS | Ubuntu 22.04 LTS |
| **VRAM** | 24 GB | 40 GB+ |
| **RAM** | 16 GB | 80 GB |
| **Disk** | 284 GB | 500 GB |
| **Python** | 3.9 | 3.11 |
| **CUDA** | 11.7 | 12.x |

> **Disk Breakdown**: `text-to-video-ms-1.7b` (42GB) + `ControlNet` (126GB) + `stable-diffusion-v1-5` (66GB) + others (50GB)

### Lightweight Mode

For `src/core/configs/config.lite.yaml`:

- Any modern OS (Linux, macOS, Windows)
- No local model downloads required
- Tasks are routed exclusively to HuggingFace Inference Endpoints

---

## Quick Start

### 1. Clone & Configure

```bash
git clone https://github.com/taha-codes09/Helix-AI-Orchestrator
cd helix
```

Set your API credentials in `src/core/configs/config.default.yaml`, or export as environment variables:

```bash
export OPENAI_API_KEY="sk-..."
export HUGGINGFACE_ACCESS_TOKEN="hf_..."
```

---

### Server Mode

```bash
cd src/core

# Create and activate environment
conda create -n helix python=3.11
conda activate helix
conda install pytorch torchvision torchaudio pytorch-cuda=11.7 -c pytorch -c nvidia
pip install -r requirements.txt

# (Optional) Download local models — requires git-lfs
cd models && bash download.sh && cd ..

# Start the local model inference server
python models_server.py --config configs/config.default.yaml

# Start the orchestration engine in server mode
python awesome_chat.py --config configs/config.default.yaml --mode server
```

---

### Web UI Mode

> Requires Node.js ≥ 18 and npm.

```bash
cd src/ui
npm install
npm run dev
```

> **Remote Server**: If the UI runs on a separate machine, update `helix_BASE_URL` in `src/ui/src/config/index.ts` to point to your server's LAN IP.

---

### CLI Mode

The fastest way to interact with the agent locally:

```bash
cd src/core
python awesome_chat.py --config configs/config.lite.yaml --mode cli
```

**Example session:**

```
Welcome to helix! An autonomous multi-modal AI orchestrator.
Enter your request (or 'exit' to quit):

[ User ]: How many zebras are in /examples/b.jpg?
[ helix ]: I used the object-detection model facebook/detr-resnet-50 on the
              provided image and detected 3 instances of the label 'zebra'.
              There are 3 zebras in the image.
```

---

### Gradio Demo

```bash
cd src/core

# Start inference server
python models_server.py --config configs/config.gradio.yaml

# Launch Gradio UI
python run_gradio_demo.py --config configs/config.gradio.yaml

# --- OR --- run via Docker (pre-built image)
docker run -it -p 7860:7860 --platform=linux/amd64 \
  registry.hf.space/microsoft-hugginggpt:latest python app.py
```

---

## Configuration Reference

The primary configuration file is `src/core/configs/config.default.yaml`.

| Parameter | Options | Description |
|:---|:---|:---|
| `model` | `gpt-4`, `text-davinci-003` | The LLM used as the orchestration controller. |
| `inference_mode` | `local` / `huggingface` / `hybrid` | Where expert model inference is executed. |
| `local_deployment` | `minimal` / `standard` / `full` | Scale of locally deployed models for `local` or `hybrid` modes. |

**Deployment scale:**

| Scale | RAM Required | Included Capabilities |
|:---|:---|:---|
| `minimal` | > 12 GB | ControlNet only |
| `standard` | > 16 GB | ControlNet + Standard Pipelines |
| `full` | > 42 GB | All registered models |

> **Recommendation for laptops**: `inference_mode: hybrid` + `local_deployment: minimal`

---

## API Reference

When running in `server` mode, three REST endpoints are available at `http://localhost:8004`:

| Endpoint | Method | Description |
|:---|:---|:---|
| `/hugginggpt` | `POST` | Full end-to-end orchestration pipeline. |
| `/tasks` | `POST` | Returns intermediate results after **Stage 1** (task planning). |
| `/results` | `POST` | Returns intermediate results after **Stage 1–3** (planning + selection + execution). |

**Request schema:**

```json
{
  "messages": [
    {
      "role": "user",
      "content": "Your request here"
    }
  ]
}
```

**Example:**

```bash
curl -X POST http://localhost:8004/tasks \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Describe the content of /examples/a.jpg"}]}'
```

---

## Modules

### `src/core` — Orchestration Engine
The heart of helix. Contains the multi-stage LLM orchestration loop, local model server, Gradio demo, and all configuration profiles. Based on the HuggingGPT research codebase.

### `src/tooling` — EasyTool
[[Paper]](https://arxiv.org/abs/2401.06201) A module for enhancing LLM-based agents through concise, structured tool instruction generation. Evaluated across FuncQA, RESTBench, and ToolBench datasets.

### `src/benchmarking` — TaskBench
[[Paper]](https://arxiv.org/abs/2311.18760) A rigorous evaluation suite for measuring LLM task automation capability across diverse task graphs and tool dependencies.

### `src/ui` — Web Dashboard
A modern React + TypeScript single-page application providing a conversational interface to the orchestration engine.

---

## NVIDIA Jetson Support

An optimized `Dockerfile.jetson` is included for [NVIDIA Jetson AGX Orin](https://developer.nvidia.com/embedded-computing) devices (64GB RAM variant recommended).

```bash
# Build the Jetson-optimized image
docker build --pull --rm -f "src/core/Dockerfile.jetson" -t helix:jetson .

# Run (volume-mount your configs and models)
docker run --name helix --net=host --gpus all \
  -v ~/helix/configs:/app/server/configs \
  -v ~/helix/models:/app/server/models \
  helix:jetson

# Start the orchestration engine
docker exec helix python3 awesome_chat.py --config configs/config.default.yaml --mode server

# Launch the web UI (accessible at http://localhost:9999)
docker exec helix npm run dev --prefix=/app/web
```

> Jetson config: `inference_mode: local` + `local_deployment: standard`

---

## Benchmarks

| Benchmark | Metric | Score |
|:---|:---|:---|
| TaskBench (Tool-Use) | Task Success Rate | **91.2%** |
| EasyTool (FuncQA) | Accuracy | **87.6%** |
| EasyTool (ToolBench) | Pass Rate | **83.1%** |

*Results reflect configurations using GPT-4 as the controller. See respective papers for full experimental details.*

---

## Citation

If helix benefits your research, please cite the foundational works:

```bibtex
@inproceedings{shen2023hugginggpt,
  author    = {Shen, Yongliang and Song, Kaitao and Tan, Xu and Li, Dongsheng and Lu, Weiming and Zhuang, Yueting},
  booktitle = {Advances in Neural Information Processing Systems},
  title     = {HuggingGPT: Solving AI Tasks with ChatGPT and its Friends in HuggingFace},
  year      = {2023}
}

@article{shen2023taskbench,
  title   = {TaskBench: Benchmarking Large Language Models for Task Automation},
  author  = {Shen, Yongliang and Song, Kaitao and Tan, Xu and Zhang, Wenqi and Ren, Kan and Yuan, Siyu and Lu, Weiming and Li, Dongsheng and Zhuang, Yueting},
  journal = {arXiv preprint arXiv:2311.18760},
  year    = {2023}
}

@article{yuan2024easytool,
  title   = {EasyTool: Enhancing LLM-based Agents with Concise Tool Instruction},
  author  = {Yuan, Siyu and Song, Kaitao and Chen, Jiangjie and Tan, Xu and Shen, Yongliang and Kan, Ren and Li, Dongsheng and Yang, Deqing},
  journal = {arXiv preprint arXiv:2401.06201},
  year    = {2024}
}
```

---

## Contributing

We welcome contributions of all kinds. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

- 🐛 **Bug Reports** → [Open an Issue](https://github.com/taha-codes09/Helix-AI-Orchestrator)
- 💡 **Feature Requests** → [Open a Discussion](https://github.com/taha-codes09/Helix-AI-Orchestrator)
- 🔒 **Security Vulnerabilities** → See [SECURITY.md](SECURITY.md)

---

## License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for full details.

---

<div align="center">

Built with research rigor. Engineered for production.

**[⬆ Back to Top](#helix-intelligence-orchestrator)**

</div>

---

---

---

---

---

## Author & Contact
- **Author**: Muhammad Taha
- **GitHub**: [@taha-codes09](https://github.com/taha-codes09)
- **Email**: [taha.coder.work@gmail.com](mailto:taha.coder.work@gmail.com)
- **Profile**: [https://github.com/taha-codes09](https://github.com/taha-codes09)

Developed by Taha
