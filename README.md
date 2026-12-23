### Hi, I'm Bartek 👋

I build LLM agents and RAG systems, and I measure whether they actually work.
My engineering thesis is a real-time neural noise suppressor for voice chat.

**Projects**

- **[audioai-denoiser](https://github.com/byterpp/audioai-denoiser)** *(thesis, work in progress)*: real-time
  microphone noise suppression (keyboard, mouse, fans, reverb) for Discord. A PyTorch re-implementation of RNNoise
  adapted to 16 kHz and trained from scratch, with its own audio engine, GUI and evaluation on unseen speakers and
  noises. Beats the original RNNoise on my test set (e.g. 16.9 vs 14.4 dB SI-SDR with keyboard noise) at ~9% of
  one CPU core.
- **[llm-inference-engine](https://github.com/byterpp/llm-inference-engine)**: an LLM inference server from scratch in
  PyTorch, with OpenAI and Ollama APIs: continuous batching, paged KV cache with prefix sharing, speculative decoding and
  grammar-constrained JSON. 4,500 tokens/s with 64 users (Qwen3-0.6B, RTX 4070 SUPER), and doc-qa-rag runs on it unchanged.
- **[repo-fixer-agent](https://github.com/byterpp/repo-fixer-agent)**: a coding agent and a reviewer agent that fix
  bugs in Python repositories, plus an 11-task benchmark with hidden tests. qwen3.6:35b solves 11/11 locally,
  qwen3:8b 4/11, and the trajectories show exactly why the small model fails (edit loops, search loops).
- **[doc-qa-rag](https://github.com/byterpp/doc-qa-rag)**: question answering over documents with hybrid
  search (BM25 + embeddings), checked citations, honest "I don't know", retrieval metrics (hit@k, MRR) and an MCP server.
- **[szukacz-zdjec](https://github.com/byterpp/szukacz-zdjec)**: private photo search in Polish, fully local: finds
  pictures by what is in them, by text on them and by date (SigLIP 2, OCR, SQLite). Measuring it on 3,600 photos exposed
  two ranking flaws, and fixing them raised top-10 accuracy for short queries from 66% to 82%.
- **[pomocnik-pracy](https://github.com/byterpp/pomocnik-pracy)**: compares job ads (Polish or English) with a CV, using
  explicit rules instead of a model: every match comes with a quote from the CV or a reason, and gaps are listed. Reads
  ads from five job boards, tracks applications and reminders. Plain Python, no dependencies.
- **[co-ugotowac](https://github.com/byterpp/co-ugotowac)**: "what can I cook?" in Polish: matches the food at home with
  988 recipes, works out which purchases make the most new dishes possible, and estimates calories, macros and salt from
  kitchen measures. Plain Python, no dependencies.
- **[ml-experiment-agent](https://github.com/byterpp/ml-experiment-agent)**: a tool-calling agent that analyses
  neural network training runs: compares runs, detects divergence, overfitting and underfitting, and plots metrics.
- **[ramie-robota](https://github.com/byterpp/ramie-robota)** ([live](https://byterpp.github.io/ramie-robota/)): a robot arm
  that taught itself to grasp: PPO written from scratch in PyTorch, 8,192 arms at once in MuJoCo Warp, 24 minutes on an
  RTX 4070 SUPER. It delivers 96% of toys in 8 seconds, 95% while someone interferes. The network runs in the browser on
  the same physics (WebAssembly), so you can hand it toys or snatch them away.
- **[polska-z-lotu-ptaka](https://github.com/byterpp/polska-z-lotu-ptaka)** ([live](https://byterpp.github.io/polska-z-lotu-ptaka/)):
  a flight over real lidar terrain of Poland in the browser, at sunrise, above the mist or in snow. Streaming levels of
  detail, a physically based sky, mountain shadows and volumetric mist, written on top of three.js.
- **[ewolucja-stworkow](https://github.com/byterpp/ewolucja-stworkow)** ([live](https://byterpp.github.io/ewolucja-stworkow/)):
  a 3D browser game in which people nobody taught to walk evolve until they can run and box. Physics, evolution and
  skinned bodies written from scratch in JavaScript on top of three.js, with Web Workers doing the learning.
- **[cztery-suwy](https://github.com/byterpp/cztery-suwy)** ([live](https://byterpp.github.io/cztery-suwy/)): an
  interactive landing page for a fictional car workshop, with a procedural four-stroke engine in three.js. Scrolling
  turns the crank, the price list is an exploded view, and all sound is synthesised in the browser.

The agent projects run fully locally with open models through Ollama, have tests that run without any model,
and include evaluations with the real results, including the failures.

**Stack:** Python, PyTorch, signal processing (STFT, real-time audio), LLM tool calling, RAG, MCP, Ollama, pytest
