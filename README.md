# Shreyans Chowdry

I study Computer Science and Engineering (Data Science) at VIT Vellore, graduating in 2028. I’m looking for an internship in backend engineering, distributed systems or ML infrastructure.

[Résumé](public/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/shreyans-chowdry) · [Email](mailto:chowdryshreyans20@gmail.com)

## Selected work

### [RaftKV](https://github.com/shreyans-chowdry/raftkv) · Go, gRPC

I built a replicated key-value store and tested it under partitions, crashes and message loss. Porcupine checked 996,744 operations across 500 seeded runs. On a single VM, five processes handled 12,138 operations/s at 64 clients. [Benchmark protocol and results](https://github.com/shreyans-chowdry/raftkv/tree/main/benchmarks/results)

### [TinyInfer](https://github.com/shreyans-chowdry/tinyinfer) · Python, PyTorch

I implemented continuous batching and paged KV caching for TinyLlama. At 16 concurrent requests on a Tesla T4, FP16 reached 455 tokens/s versus 222 for Hugging Face static batching. INT8 saved weight memory but ran slower. [T4 comparison](https://github.com/shreyans-chowdry/tinyinfer/blob/main/bench/results/m8_t4/summary.md)

### [PGARA](https://github.com/shreyans-chowdry/pgara) · Compilers

I built the MiniC frontend, generated intermediate code and developed the web interface. I also worked on block frequencies and transition matrices for profile-guided register allocation. [Experiment design](https://github.com/shreyans-chowdry/pgara/tree/main/results)

### [Tailroom](https://github.com/shreyans-chowdry/tailroom) · Financial data science

Can a model predict the frequency of large losses yet miss clusters of bad days? I compared three models over 9,067 trading days and built an interactive report that decomposes losses by industry. [Report preview](https://github.com/shreyans-chowdry/tailroom/blob/main/preview.png)

## Streaming and applied ML

[StreamGuard](https://github.com/shreyans-chowdry/streamguard) compares fraud classifiers on a chronological split. I replayed 284,807 transactions through Redpanda, restarted the scorer from Redis and checked both ONNX models against offline predictions. Every classification matched. On the chronological test set, both models caught 39 of 52 frauds, with 10 and 5 false alarms respectively.

Other projects include [ChronoDB](https://github.com/shreyans-chowdry/chronodb), [QueueForge](https://github.com/shreyans-chowdry/queueforge) and [CodeAtlas](https://github.com/shreyans-chowdry/codeatlas).
