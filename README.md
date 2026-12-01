# Satyam Sharma

Founding AI Engineer at técrave. I build real-time AI systems that hold up in production.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_Live-8E75B2?logo=googlegemini&logoColor=white)

## Highlights

I lead the engineering team on aperture's AI voice interviewer (4,500+ interviews, 20+ enterprise clients):

- **99.8%** of started interviews complete, on a Gemini Live voice session layer with a recovery-ladder state machine
- Stored recordings rose from **74% to 99%** after a dual-path audio pipeline and an S3, Lambda, FFmpeg transcode pipeline
- Two-pass LLM evaluation engine (evidence, then STAR scoring) with **28** prompt-injection guardrail patterns
- Production AWS as code with Terraform (auto-scaling cluster, audit logging, threat detection in **3** regions), with **45** alert rules paging on-call and test-gated deploys with automatic rollback

## Research

**[duplexresume](https://github.com/SatyamDev803/duplexresume)**: resuming a full-duplex speech language model after a dropped connection ([preprint](https://github.com/SatyamDev803/duplexresume/blob/main/paper/duplexresume.pdf), [DOI](https://doi.org/10.5281/zenodo.24713103))

- Exact KV-cache save and restore for NVIDIA PersonaPlex 7B: reconnects in **31 ms** instead of 677 ms, and **0 of 154** restored sessions greeted the user again (vs 97 of 100 restarts)
- A hybrid that restores the cache and adds a fact summary kept **58%** of early facts after the model's memory window, on par with a text summary (56%)
- 333 sessions on A100 GPUs (21 GPU hours), with the code and every run record open

## Projects

| Project | What it is | Stack |
|---|---|---|
| [meridian](https://github.com/SatyamDev803/meridian) | Market maker for BTCUSD perpetuals on Delta Exchange testnet: inventory-aware post-only quoting, 12 live risk checks | Python, FastAPI, Next.js |
| [risklayer](https://github.com/SatyamDev803/risklayer) | The check an AI agent runs before it moves money on HSK Chain, paid agent to agent through HSP | TypeScript |
| [RedeemNow](https://github.com/SatyamDev803/RedeemNow) | Instant USDC liquidity for tokenized real-world assets, priced by risk | TypeScript, Solidity |
| [TalentAI](https://github.com/SatyamDev803/TalentAI) | Five FastAPI microservices with a LangGraph RAG pipeline, ChromaDB matching and an XGBoost ranking ensemble | Python, Ray, Redis |
| [CryptexAI](https://github.com/SatyamDev803/CryptexAI) | LSTM, GRU and attention-Transformer price forecasting tuned with Optuna | TensorFlow, FastAPI, React |

## Hackathons

| Event | Project | Result |
|---|---|---|
| ETHGlobal Mumbai 2026 | [Earlyout](https://github.com/EarlyOut/earlyout) (team of three) | Arc prize: Best DeFi / Onchain Finance App |
| Monad Blitz Mumbai V4 | [RedeemNow](https://github.com/SatyamDev803/RedeemNow) | 5th place |
| Monad Blitz Mumbai V2 | monad-id (with Shreyas Thakur) | 4th place |

[Website](https://satyamdev803.github.io) · [LinkedIn](https://www.linkedin.com/in/satyam-sharma16)
