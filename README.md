# Hi, I'm Tim 👋

I'm a 16-year-old student and solo developer from Germany. I train small models that help AI agents use desktop apps and browsers, and I work on making local LLMs faster on AMD GPUs.

## How does a local agent know where to click?

An agent can decide to open Settings and still miss the gear icon. I built [Fovea](https://github.com/TimGasch/fovea) to handle that step. Give it a screenshot and an instruction like *“Click the settings icon”* and it returns a point on the screen. Coding agents can use it locally through an MCP server.

- **Saccade** is my family of GUI grounding models trained from scratch. I'm currently working on new versions of Saccade that perform significantly better than the previous releases. The released weights are on Hugging Face for [Saccade-1 6M](https://huggingface.co/TimGasch/saccade-1-6m), [Saccade-1 29M](https://huggingface.co/TimGasch/saccade-1-29m) and [Saccade-1.1 6M](https://huggingface.co/TimGasch/saccade-1.1-6m).
- **FoveaBench-Real** is my benchmark for testing whether a predicted click lands on the intended element in real Windows and browser screenshots.

## Local inference and evaluation

I experiment with [speculative decoding in llama.cpp](https://github.com/TimGasch/llamacpp-mtp-speculative-rdna3) using Vulkan on AMD RDNA 3. I also compare how quantization affects memory use, generation speed and output quality.

To see how well small models like Gemma and Qwen handle longer tasks, I built a tool-calling benchmark with five difficulty levels based on the number of calls required.

## At home

My home server runs a voice assistant that usually answers in 2–3 seconds, including speech recognition, LLM inference and speech synthesis. It also handles a very specific computer vision task — letting me know when my cat is waiting at the front door. 🐈

I also build desktop automation tools for small businesses. I'm open to collaborating on local AI, agent tooling and reproducible benchmarks.

[Models and datasets on Hugging Face](https://huggingface.co/TimGasch) · German, Polish & English
