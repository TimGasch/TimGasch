# Hi, I'm Tim

I'm a 16-year-old solo developer from Germany. I train tiny neural networks from scratch and optimize local LLM inference on consumer hardware. My goal is to run AI agents efficiently and privately, entirely on-device.

[GitHub](https://github.com/TimGasch) · [Hugging Face](https://huggingface.co/TimGasch) · German, English & Polish

## Currently building

### [Stoker](https://github.com/TimGasch/stoker) — Local LLM Inference Engine

I'm building Stoker in C++20 and Vulkan to run local LLMs on AMD Radeon RDNA 3 GPUs under Windows. It supports GGUF models, speculative decoding and an OpenAI-compatible API.

### Saccade-2 — Tiny GUI Grounding Models

Given a screenshot and an instruction like “Click the settings icon,” a Saccade model predicts where to click. For Saccade-2, I'm testing new architectures to improve accuracy while keeping the models small and fast enough for real-time interaction.

**Previous releases** · [Saccade-1 6M](https://huggingface.co/TimGasch/saccade-1-6m) · [Saccade-1 29M](https://huggingface.co/TimGasch/saccade-1-29m) · [Saccade-1.1 6M](https://huggingface.co/TimGasch/saccade-1.1-6m)

### Modular LLM Harness — Agent Infrastructure

I'm building an experimental harness for running LLM agents. I want to be able to swap one component at a time, so I can test how a different model, tool or context management strategy changes an agent's behavior.

## Other projects & research

| Project | Description |
| --- | --- |
| [Fovea](https://github.com/TimGasch/fovea) | Local GUI grounding and MCP integration for coding agents |
| [llama.cpp RDNA3](https://github.com/TimGasch/llamacpp-mtp-speculative-rdna3) | Experimental speculative decoding optimizations for AMD GPUs |
| FoveaBench-Real | Tests whether predicted clicks land on the right UI element in real screenshots |
| Tool-Calling Benchmark | Evaluates multi-step tool use across five difficulty levels |

## Technologies

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-292929?style=flat-square&logo=rust&logoColor=white) ![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)

**AI & Compute**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Vulkan](https://img.shields.io/badge/Vulkan-AC162C?style=flat-square&logo=vulkan&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![AMD](https://img.shields.io/badge/AMD-ED1C24?style=flat-square&logo=amd&logoColor=white)

## 🐈 Beyond the code

My home server runs a local voice assistant that usually responds in 2–3 seconds, including speech recognition, LLM inference and speech synthesis.

It also handles one of my most important computer vision tasks — letting me know when my cat is waiting at the front door.

---

*I'm open to collaborations on local AI, efficient inference, computer-use agents and machine learning research.*
