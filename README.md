### Hi, I'm Bartek 👋

Final-semester Automation and Robotics student at Opole University of Technology, looking for a junior AI / software
engineering role. I build LLM systems and train neural networks, and I measure whether they actually work.

[![A robot arm that taught itself to grasp, putting toys into a box](https://raw.githubusercontent.com/byterpp/ramie-robota/main/docs/praca.jpg)](https://byterpp.github.io/ramie-robota/)

*A robot arm that taught itself to grasp. [Hand it a toy in your browser](https://byterpp.github.io/ramie-robota/).*

### Start here

| Project | What it is | Result |
|---|---|---|
| **[audioai-denoiser](https://github.com/byterpp/audioai-denoiser)** | Engineering thesis, in progress: real-time microphone noise suppression, trained from scratch in PyTorch | 16.9 dB SI-SDR vs 14.4 for the original RNNoise (speech + keyboard, my test set), about 9% of one CPU core |
| **[ramie-robota](https://github.com/byterpp/ramie-robota)** · [live](https://byterpp.github.io/ramie-robota/) | Reinforcement learning: PPO from scratch, 8,192 simulated arms at once | Delivers 96% of toys, 95% with interference, after 24 minutes of training on one GPU |
| **[llm-inference-engine](https://github.com/byterpp/llm-inference-engine)** | LLM server from scratch: continuous batching, paged KV cache, speculative and constrained decoding | 4,500 tokens/s with 64 users (Qwen3-0.6B, RTX 4070 SUPER) |
| **[repo-fixer-agent](https://github.com/byterpp/repo-fixer-agent)** | A coding agent and a reviewer agent that fix bugs, judged by hidden tests | qwen3.6:35b solves 11 of 11 tasks, qwen3:8b 4 of 11, with an analysis of why |

### More AI

- **[llm-distillation](https://github.com/byterpp/llm-distillation)**: a language model made smaller by removing layers
  and distilling from the original. With 20 of 28 layers it picks the same next token 80% of the time and is 31% faster
- **[doc-qa-rag](https://github.com/byterpp/doc-qa-rag)**: questions about documents, with hybrid search, checked citations,
  an honest "I don't know" and an MCP server
- **[szukacz-zdjec](https://github.com/byterpp/szukacz-zdjec)**: private photo search in Polish by content, text and date.
  Fixing two ranking flaws raised top-10 accuracy for short queries from 66% to 82%
- **[ml-experiment-agent](https://github.com/byterpp/ml-experiment-agent)**: an agent that reads neural network training runs
  and detects divergence, overfitting and underfitting

### In the browser

- **[polska-z-lotu-ptaka](https://github.com/byterpp/polska-z-lotu-ptaka)** · [live](https://byterpp.github.io/polska-z-lotu-ptaka/):
  a flight over real lidar terrain of Poland, at sunrise, above the mist or in snow
- **[ewolucja-stworkow](https://github.com/byterpp/ewolucja-stworkow)** · [live](https://byterpp.github.io/ewolucja-stworkow/):
  people nobody taught to walk evolve until they can run and box
- **[cztery-suwy](https://github.com/byterpp/cztery-suwy)** · [live](https://byterpp.github.io/cztery-suwy/):
  a landing page driven by a procedural four-stroke engine

### Everyday tools

Plain Python, no dependencies, everything stays on your computer.

- **[pomocnik-pracy](https://github.com/byterpp/pomocnik-pracy)**: compares job ads with a CV and tracks applications
- **[co-ugotowac](https://github.com/byterpp/co-ugotowac)**: what can I cook with what I have, from 988 Polish recipes

**Stack:** Python, PyTorch, CUDA, reinforcement learning, signal processing, LLM agents, RAG, MCP, Ollama, JavaScript,
three.js, pytest, GitHub Actions
