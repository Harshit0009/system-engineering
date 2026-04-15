# 🚀 Harshit's Engineering & AI Learning Roadmap (C++ Edition)

> **Goal:** Deep systems engineering expertise (Distributed Systems → Cloud → HFT/Big Tech) + AI fluency for workplace relevance
> **Language:** C++ as primary systems language (you already know the basics — build on it)
> **Total Duration:** ~18 months (Technical) | 3 months (AI track, runs parallel)
> **Daily Time:** 2.5 hours/day on weekdays | 3–4 hours on weekends

---

## 📋 Table of Contents

1. [Daily Time Allocation](#daily-time-allocation)
2. [Phase 1 — Foundations](#phase-1--foundations-months-1-3)
3. [Phase 2 — Distributed Systems Core](#phase-2--distributed-systems-core-months-4-8)
4. [Phase 3 — Cloud & Infrastructure](#phase-3--cloud--infrastructure-months-9-14)
5. [Phase 4 — HFT & Performance Engineering](#phase-4--hft--performance-engineering-months-12-18)
6. [AI Track — Parallel with All Phases](#ai-track--parallel-with-all-phases)
7. [AI 3-Month Intensive Roadmap](#ai-3-month-intensive-roadmap)
8. [Master Projects List](#master-projects-list)
9. [Master Resources List](#master-resources-list)
10. [Monthly Checklists](#monthly-checklists)

---

## ⏰ Daily Time Allocation

| Block | Time | Activity |
|---|---|---|
| Block 1 | 90 min | Technical learning (current phase) |
| Block 2 | 60 min | AI track (parallel) |
| **Total Weekday** | **2.5 hrs** | |
| Saturday | 2 hrs | Project building |
| Sunday | 1–1.5 hrs | Newsletters, light reading, review |

> **Rule:** Never skip Block 1. AI track can flex on heavy days. Projects are non-negotiable on weekends.

---

## Phase 1 — Foundations (Months 1–3)

### 🎯 Learning Goals

- Understand how operating systems work — processes, threads, memory, I/O
- Understand networking deeply — every layer, TCP/IP internals
- Level up C++ from basics to serious systems-level proficiency
- Understand modern C++ (C++17/20) — RAII, move semantics, templates, smart pointers
- Understand data structures at implementation level, not just usage
- Complete 50+ LeetCode problems with pattern recognition

### 📚 Resources

#### Operating Systems
| Resource | Type | Priority |
|---|---|---|
| Operating Systems: Three Easy Pieces (ostep.org) | Book (Free) | 🔴 Must |
| CS162 Berkeley — YouTube | Course (Free) | 🔴 Must |
| The Linux Programming Interface — Kerrisk | Book (Reference) | 🟡 Important |

#### Networking
| Resource | Type | Priority |
|---|---|---|
| Computer Networks — Tanenbaum (5th ed) | Book | 🔴 Must |
| TCP/IP Illustrated Vol 1 — W. Richard Stevens | Book | 🔴 Must |
| Beej's Guide to Network Programming (beej.us) | Book (Free) | 🟡 Important |
| CS144 Stanford — YouTube | Course (Free) | 🟡 Important |

#### C++ — Core Language (Build on your existing basics)
| Resource | Type | Priority |
|---|---|---|
| **A Tour of C++ — Bjarne Stroustrup (2nd/3rd ed)** | Book | 🔴 Must — Read first, fast overview |
| **Effective Modern C++ — Scott Meyers** | Book | 🔴 Must — The most important C++ book |
| C++ Primer — Lippman (5th ed) | Book | 🟡 Important — Deep reference |
| cppreference.com | Website (Free) | 🔴 Must — Bookmark, use constantly |

> **Reading order:** Tour of C++ first (fast) → Effective Modern C++ (deep) → C++ Primer as reference

#### C++ — Advanced & Systems Level
| Resource | Type | Priority |
|---|---|---|
| **C++ Concurrency in Action — Anthony Williams (2nd ed)** | Book | 🔴 Must — Threads, atomics, lock-free |
| Modern C++ Design — Andrei Alexandrescu | Book | 🟡 Important — Templates, generic programming |
| Exceptional C++ — Herb Sutter | Book | 🟡 Important — Idioms, gotchas, best practices |
| More Exceptional C++ — Herb Sutter | Book | 🟢 Supplementary |
| CppCon YouTube Channel | Video (Free) | 🔴 Must — Bookmark, watch regularly |

#### C — Learn Basics (Needed for OS/kernel work)
| Resource | Type | Priority |
|---|---|---|
| The C Programming Language — K&R | Book | 🔴 Must — Short, read completely |
| Modern C — Jens Gustedt (Free online) | Book (Free) | 🟡 Important |

#### Algorithms & Data Structures
| Resource | Type | Priority |
|---|---|---|
| Algorithm Design Manual — Skiena | Book | 🔴 Must |
| Neetcode.io — Neetcode 150 | Practice | 🔴 Must |
| Competitive Programmer's Handbook (Free online) | Book | 🟢 Supplementary |

### 🛠️ Projects — Phase 1

All projects in C++. Use modern C++17/20 features where appropriate.

| # | Project | Teaches | Difficulty |
|---|---|---|---|
| 1 | Unix Shell in C++ | Processes, file descriptors, syscalls, fork/exec | ⭐⭐ |
| 2 | Memory Allocator (malloc/free clone) | Heap, memory layout, pointers, RAII | ⭐⭐⭐ |
| 3 | Thread Pool in C++ | std::thread, mutex, condition_variable, RAII locks | ⭐⭐⭐ |
| 4 | Simple In-Memory File System | Inodes, blocks, FS structure | ⭐⭐⭐ |
| 5 | HTTP/1.1 Server from Scratch | TCP sockets, HTTP protocol, concurrent connections | ⭐⭐ |
| 6 | TCP Chat Application | Socket programming, epoll, multiplexing | ⭐⭐ |
| 7 | DNS Resolver | UDP, binary protocols, caching | ⭐⭐⭐ |
| 8 | Network Packet Analyzer | Raw sockets, protocol internals | ⭐⭐⭐ |
| 9 | KV Store — Single Node In-Memory | C++ maps, TCP server, basic protocol design | ⭐⭐ |
| 10 | **Redis Clone (Capstone)** | Data structures, persistence, serialization, smart pointers | ⭐⭐⭐ |

> 🎯 **Phase 1 Capstone:** Redis Clone — GET, SET, EXPIRE, LPUSH, LPOP, append-only log
> ⚠️ **Use modern C++ throughout** — no raw owning pointers, use smart pointers, RAII everywhere

---

## Phase 2 — Distributed Systems Core (Months 4–8)

### 🎯 Learning Goals

- Understand consensus algorithms — implement Raft from scratch in C++
- Know CAP theorem, consistency models, replication strategies in depth
- Understand distributed transactions, clock synchronization, failure detection
- Read and understand 8–10 foundational distributed systems papers
- Build a full distributed KV store with replication and fault tolerance in C++

### 📚 Resources

#### Core Books (Read in this order)
| Resource | Type | Priority |
|---|---|---|
| Designing Data-Intensive Applications — Kleppmann | Book | 🔴 Must — Read twice |
| Understanding Distributed Systems — Vitillo | Book | 🔴 Must |
| Database Internals — Alex Petrov | Book | 🔴 Must |
| Distributed Systems — Van Steen & Tanenbaum (Free PDF) | Book | 🟡 Important |

#### Foundational Papers (Read in this order)
| Paper | Year | Why Important |
|---|---|---|
| MapReduce — Google | 2004 | Distributed data processing foundation |
| Bigtable — Google | 2006 | Distributed storage architecture |
| Dynamo — Amazon | 2007 | Consistent hashing, vector clocks, quorums |
| Kafka — LinkedIn | 2011 | Log-based messaging |
| Raft — Ongaro & Ousterhout | 2014 | Consensus — read multiple times, then implement |
| Spanner — Google | 2012 | Globally distributed SQL, TrueTime |
| Chubby — Google | 2006 | Distributed lock service |
| Zanzibar — Google | 2019 | Global authorization at scale |
| TAO — Facebook | 2013 | Distributed social graph store |

> Papers at: research.google.com | dl.acm.org | arxiv.org | adriancolyer.org (summaries)

#### Courses
| Resource | Type | Priority |
|---|---|---|
| **MIT 6.824 Distributed Systems (YouTube)** | Course (Free) | 🔴 Must — Do ALL labs |
| CMU 15-445 Database Systems (YouTube) | Course (Free) | 🔴 Must |
| CMU 15-721 Advanced Database Systems (YouTube) | Course (Free) | 🟡 Important |

> Note: MIT 6.824 labs are in Go by default. You can implement the same concepts in C++ — the learning is identical.

#### Hands-On Platforms
| Resource | Notes |
|---|---|
| Codecrafters.io | Guided Redis, Kafka, SQLite builds with test suites — C++ supported |
| github.com/codecrafters-io/build-your-own-x | Starting guides for many systems projects |

### 🛠️ Projects — Phase 2

| # | Project | Teaches | Difficulty |
|---|---|---|---|
| 11 | Persistent KV Store with WAL | Durability, crash recovery, WAL pattern | ⭐⭐⭐ |
| 12 | Bitcask Storage Engine | Append-only log, in-memory hash index | ⭐⭐⭐ |
| 13 | LSM Tree Storage Engine | How RocksDB/LevelDB work internally | ⭐⭐⭐⭐ |
| 14 | Simple Relational Database | SQL parsing, B-tree index, query execution | ⭐⭐⭐⭐ |
| 15 | Gossip Protocol | Failure detection, eventual consistency | ⭐⭐⭐ |
| 16 | Pub/Sub System | Event-driven architecture | ⭐⭐⭐ |
| 17 | Message Queue (baby Kafka) | Log-based messaging, consumer groups | ⭐⭐⭐⭐ |
| 18 | **Raft Consensus Implementation** | Leader election, log replication, membership | ⭐⭐⭐⭐⭐ |
| 19 | **Distributed KV Store (Capstone)** | Everything — Raft + LSM + networking in C++ | ⭐⭐⭐⭐⭐ |

> 🎯 **Phase 2 Capstone:** Distributed KV Store — 3-node cluster, Raft consensus, fault tolerant, persistent
> ⚠️ **Raft is the most important project in the entire roadmap. Do not skip it.**

---

## Phase 3 — Cloud & Infrastructure (Months 9–14)

### 🎯 Learning Goals

- Understand Kubernetes internals — scheduler, etcd, control plane, not just kubectl
- Build production-grade infrastructure tooling
- Understand eBPF, service meshes, observability systems
- Design and implement cloud-scale storage and networking
- Understand SRE practices — SLOs, error budgets, incident management

### 📚 Resources

#### Kubernetes
| Resource | Type | Priority |
|---|---|---|
| Kubernetes in Action — Marko Luksa (2nd ed) | Book | 🔴 Must |
| Kubernetes The Hard Way — Kelsey Hightower (GitHub) | Tutorial (Free) | 🔴 Must |
| Programming Kubernetes — Hausenblas & Schimanski | Book | 🟡 Important |

#### Cloud Internals (AWS)
| Resource | Type | Priority |
|---|---|---|
| AWS Well-Architected Framework Whitepaper (Free) | Paper | 🔴 Must |
| AWS re:Invent YouTube — "Under the Hood" talks | Video (Free) | 🔴 Must |
| AWS Whitepapers — S3, DynamoDB, VPC internals | Papers (Free) | 🟡 Important |

#### Reliability & SRE
| Resource | Type | Priority |
|---|---|---|
| Site Reliability Engineering — Google (sre.google/books, Free) | Book | 🔴 Must |
| The SRE Workbook — Google (sre.google/books, Free) | Book | 🟡 Important |
| Release It — Michael Nygard | Book | 🟡 Important |

#### Observability
| Resource | Type | Priority |
|---|---|---|
| Observability Engineering — Charity Majors | Book | 🔴 Must |
| Distributed Systems Observability — Sridharan (Free) | Book | 🟡 Important |

#### Infrastructure as Code
| Resource | Type | Priority |
|---|---|---|
| Terraform Up and Running — Brikman | Book | 🔴 Must |
| HashiCorp Learn Platform (developer.hashicorp.com) | Tutorials (Free) | 🟡 Important |

#### eBPF (Cutting Edge)
| Resource | Type | Priority |
|---|---|---|
| Learning eBPF — Liz Rice | Book | 🟡 Important |
| BPF Performance Tools — Brendan Gregg | Book (Reference) | 🟢 Supplementary |

### 🛠️ Projects — Phase 3

| # | Project | Teaches | Difficulty |
|---|---|---|---|
| 20 | Container Runtime from Scratch | Linux namespaces, cgroups, how Docker works | ⭐⭐⭐⭐ |
| 21 | Mini Container Orchestrator | Kubernetes scheduler thinking | ⭐⭐⭐⭐ |
| 22 | Load Balancer (L4 + L7) | Networking, load distribution, health checks | ⭐⭐⭐ |
| 23 | Distributed Rate Limiter | Token bucket, sliding window, distributed coordination | ⭐⭐⭐⭐ |
| 24 | API Gateway | Rate limiting, auth, circuit breaker, routing | ⭐⭐⭐⭐ |
| 25 | Service Mesh / Sidecar Proxy | How Istio/Envoy work | ⭐⭐⭐⭐ |
| 26 | Distributed Task Scheduler | Job scheduling, fault tolerance | ⭐⭐⭐⭐ |
| 27 | Distributed Tracing System | Baby Jaeger — trace propagation, spans | ⭐⭐⭐⭐ |
| 28 | Metrics & Alerting System | Time-series storage, aggregation | ⭐⭐⭐⭐ |
| 29 | CDN Simulation | Edge caching, cache invalidation, consistent hashing | ⭐⭐⭐⭐ |
| 30 | **Object Storage System (Capstone)** | Baby S3 — chunking, replication, metadata | ⭐⭐⭐⭐⭐ |

> 🎯 **Phase 3 Capstone:** Object Storage System — multi-node, replication, chunking large files

---

## Phase 4 — HFT & Performance Engineering (Months 12–18)

### 🎯 Learning Goals

- Think at microsecond and nanosecond level
- Write lock-free data structures correctly in C++
- Master C++ memory model — std::atomic, memory orders, acquire/release/seq_cst
- Understand CPU architecture — caches, branch prediction, SIMD
- Understand kernel bypass networking — DPDK, RDMA concepts
- Build a production-quality order book and market data feed handler
- Understand financial market microstructure

> **Note:** C++ is the dominant HFT language. You are learning the exact right language for this phase. Firms like Citadel, Jump Trading, Optiver, Tower Research all run C++ in their trading systems.

### 📚 Resources

#### Performance Engineering
| Resource | Type | Priority |
|---|---|---|
| **Systems Performance — Brendan Gregg (2nd ed)** | Book | 🔴 Must — The absolute bible |
| **The Art of Writing Efficient Programs — Fedor Pikus** | Book | 🔴 Must — C++ focused, perfect for HFT |
| Computer Architecture: A Quantitative Approach — H&P | Book | 🟡 Important |
| Brendan Gregg's Website (brendangregg.com) | Blog (Free) | 🔴 Must — Bookmark permanently |

#### C++ Concurrency & Lock-Free (Phase 4 deep dive)
| Resource | Type | Priority |
|---|---|---|
| **C++ Concurrency in Action — Anthony Williams (2nd ed)** | Book | 🔴 Must — If you read it in Phase 1, re-read chapters 5–7 |
| **The Art of Multiprocessor Programming — Herlihy & Shavit** | Book | 🟡 Important |
| Memory Barriers: A Hardware View — Paul McKenney (Free) | Paper | 🔴 Must |
| **CppCon talks — lock-free programming (YouTube)** | Video (Free) | 🔴 Must |

> Key CppCon talks to watch:
> - "atomic Weapons" — Herb Sutter (2012) — best talk on the C++ memory model ever
> - "Lock-Free Programming" — Fedor Pikus (2017)
> - "C++ atomics, from basic to advanced" — Fedor Pikus (2017)
> - "The Continuing Education of a C++ Programmer" — various

#### HFT Domain Knowledge
| Resource | Type | Priority |
|---|---|---|
| Trading and Exchanges — Larry Harris | Book | 🔴 Must |
| High Frequency Trading — Irene Aldridge | Book | 🟡 Important |
| HFT arxiv papers (arxiv.org) | Papers | 🟢 Supplementary |

#### C++ for HFT Specifically
| Resource | Type | Priority |
|---|---|---|
| **Optimizing Software in C++ — Agner Fog (Free PDF)** | Book (Free) | 🔴 Must — Best micro-optimization reference |
| **C++ High Performance — Andrist & Sehr** | Book | 🔴 Must — Modern C++ performance patterns |
| What Every Programmer Should Know About Memory — Drepper (Free) | Paper | 🔴 Must |

> Agner Fog's free PDF at agner.org/optimize — one of the best free technical resources anywhere

### 🛠️ Projects — Phase 4

| # | Project | Teaches | Difficulty |
|---|---|---|---|
| 31 | Lock-Free Queue in C++ (SPSC + MPMC) | std::atomic, memory orders, cache line padding | ⭐⭐⭐⭐ |
| 32 | Lock-Free Hash Map | CAS loops, ABA problem, hazard pointers | ⭐⭐⭐⭐⭐ |
| 33 | Benchmarking Framework (like Google Benchmark) | Rigorous measurement, CPU frequency scaling | ⭐⭐⭐ |
| 34 | CPU Profiler (sampling-based) | perf events, signal handlers, flame graphs | ⭐⭐⭐⭐ |
| 35 | Memory Profiler | Allocation tracking, leak detection, instrumentation | ⭐⭐⭐⭐ |
| 36 | Market Data Feed Handler | Binary FIX/ITCH protocol parsing, high throughput | ⭐⭐⭐⭐⭐ |
| 37 | UDP Multicast Receiver | Zero-copy concepts, UDP internals, kernel bypass intro | ⭐⭐⭐⭐ |
| 38 | **Low Latency Order Book (Capstone)** | Cache line alignment, memory pooling, pre-allocation | ⭐⭐⭐⭐⭐ |

> 🎯 **Phase 4 Capstone:** Low Latency Order Book — nanosecond performance, benchmarked with flame graphs, fully documented
> ⚠️ This is your HFT calling card project. Polish it completely.

---

## AI Track — Parallel with All Phases

> Run this alongside your technical phases. 60 min/day.

### Where AI Maps to Your Technical Learning

| Technical Track | AI Connection |
|---|---|
| Distributed Systems | Distributed training — how models train across 1000s of GPUs |
| Cloud Infrastructure | ML platforms — model serving infrastructure on Kubernetes |
| C++ Systems Programming | CUDA kernels (written in C++), inference optimization |
| Low Latency / HFT | Real-time inference, model optimization, latency budgets |
| Kubernetes/Cloud | MLOps, Kubeflow, training pipelines |

> **Note:** CUDA is C++ — your C++ skills transfer directly to GPU programming and ML infrastructure

### AI Resources (All Phases)

#### Foundations (Phase 1–2)
| Resource | Type | Priority |
|---|---|---|
| **Andrej Karpathy — Neural Networks: Zero to Hero (YouTube)** | Video (Free) | 🔴 Must — Best ML resource alive |
| Andrej Karpathy — Intro to Large Language Models (YouTube) | Video (Free) | 🔴 Must |
| Deep Learning — Goodfellow et al (deeplearningbook.org, Free) | Book | 🟡 Chapters 1–6 |

#### ML Systems (Phase 2–3)
| Resource | Type | Priority |
|---|---|---|
| CS294 Machine Learning Systems — Berkeley (Free) | Course | 🔴 Must |
| MLSys Seminars — Stanford (YouTube, Free) | Video | 🟡 Important |
| Paper: Attention Is All You Need — Vaswani 2017 | Paper | 🔴 Must |
| Paper: Efficiently Scaling Transformer Inference — Google 2022 | Paper | 🟡 Important |

#### GPU & CUDA (Phase 3–4) — C++ advantage here
| Resource | Type | Priority |
|---|---|---|
| **Programming Massively Parallel Processors — Kirk & Hwu** | Book | 🟡 Important |
| NVIDIA CUDA Programming Guide (Free) | Reference | 🟡 Important |
| CppCon — GPU programming talks (YouTube) | Video (Free) | 🟡 Important |

### AI Projects (Weave into phases)

| # | Project | Phase | Language | Difficulty |
|---|---|---|---|---|
| AI-1 | Neural Network from scratch — no PyTorch | Phase 1–2 | C++ or Python | ⭐⭐⭐ |
| AI-2 | Autograd engine — baby PyTorch | Phase 2 | C++ | ⭐⭐⭐⭐ |
| AI-3 | Distributed training simulation — AllReduce gradient sync | Phase 3 | C++ | ⭐⭐⭐⭐ |
| AI-4 | Inference Server with batching and latency optimization | Phase 3–4 | C++ | ⭐⭐⭐⭐ |
| AI-5 | KV Cache for LLM inference | Phase 4 | C++ | ⭐⭐⭐⭐⭐ |

---

## AI 3-Month Intensive Roadmap

> For workplace AI fluency — run parallel with Phase 1. 60 min/day.

---

### Month 1 — AI Foundations & Tooling

#### Week 1–2: How LLMs Actually Work

**Daily: 60 min AI track**

Topics:
- How large language models work conceptually
- Tokens, context windows, temperature
- Why LLMs hallucinate and their real limitations
- How embeddings work

Resources:
- Andrej Karpathy — Intro to Large Language Models (1 hr YouTube — watch twice)
- Andrej Karpathy — How I use LLMs (YouTube — recent, very practical)
- Subscribe: The Batch newsletter by Andrew Ng (thebatch.deeplearning.ai)
- Read: Lilian Weng's blog post on LLM Agents (lilianweng.github.io)

Hands-on:
- Set up Claude, ChatGPT, Gemini accounts
- Use them daily for real work — code review, docs, explanations
- Start using Cursor or GitHub Copilot for your Phase 1 C++ projects
- Notice where AI fails vs excels with C++ specifically

#### Week 3–4: Agentic AI Deep Dive

Topics:
- ReAct pattern — how agents reason and act
- Tool use / function calling
- Multi-agent systems
- RAG — Retrieval Augmented Generation
- MCP — Model Context Protocol (emerging standard)

Resources:
- DeepLearning.AI short courses (deeplearning.ai/short-courses — Free):
  - AI Agents in LangGraph ← most important
  - Building Agentic RAG with LlamaIndex
  - Multi AI Agent Systems with crewAI
- Anthropic docs — tool use and agents section (docs.anthropic.com)
- Paper: ReAct — Synergizing Reasoning and Acting in LLMs

Hands-on Project:
- Build a simple AI agent with LangChain/LangGraph
- Give it one tool (web search or calculator)
- Observe it reason and use the tool

---

### Month 2 — Landscape + Building Real Things

#### Week 5–6: The AI Landscape

Topics:
- Major AI labs — Anthropic, OpenAI, Google DeepMind, Meta AI
- Key models — Claude, GPT-4o, Gemini, Llama — differences and tradeoffs
- Where AI is genuinely useful vs overhyped

Resources:
- Podcast: Lex Fridman — Sam Altman, Dario Amodei, Karpathy, LeCun episodes
- Podcast: Latent Space (most technical, best for engineers)
- Podcast: No Priors
- YouTube: Yannic Kilcher — paper explanations and AI news

Follow on X/Twitter:
- @karpathy — Andrej Karpathy
- @ylecun — Yann LeCun
- @swyx — AI engineering commentary
- @simonw — Simon Willison, very practical

#### Week 7–8: RAG & Building with AI APIs

Topics:
- How RAG works — chunking, embedding, vector search, retrieval
- Vector databases — what they are and when to use them
- Prompt engineering that matters — structured outputs, chain of thought
- Evaluating AI outputs

Resources:
- DeepLearning.AI: Building Systems with ChatGPT API (Free)
- DeepLearning.AI: LangChain for LLM Application Development (Free)
- Simon Willison's blog (simonwillison.net) — read recent posts
- LangChain and LlamaIndex documentation — getting started guides

Month 2 Project — **RAG System:**
- Index your company's documentation or a codebase
- Build a chat interface to ask questions about it
- Stack: Python + LangChain + ChromaDB + Claude API
- **This is the one to demo to leadership**

---

### Month 3 — Advanced Agents + Staying Current System

#### Week 9–10: Advanced Agent Patterns

Topics:
- LangGraph deeply — stateful multi-step agents
- Multi-agent orchestration patterns
- Agent memory — short term, long term, episodic
- Human-in-the-loop patterns
- MCP (Model Context Protocol) deeply — modelcontextprotocol.io
- Agent evaluation

Resources:
- LangGraph documentation — read completely
- Anthropic's MCP documentation (modelcontextprotocol.io)
- Eugene Yan's blog (eugeneyan.com) — agents and RAG posts
- Search arxiv: "LLM agent design patterns 2024" — read 2–3 survey papers

Month 3 Project — **Agentic Coding Assistant:**
- Agent that reads a codebase, understands a bug report, suggests a fix
- Tools: file reading, code execution, search
- More impressive than a chatbot — shows real agentic thinking

#### Week 11–12: Build Your Staying-Current System

**This is the most important week of the 3 months.**

Weekly AI update routine (45 min/week total):

| Day | Activity | Time |
|---|---|---|
| Monday | Read The Batch newsletter | 15 min |
| Wednesday | Check Hugging Face papers page | 15 min |
| Friday | Skim Simon Willison's blog + AI Twitter | 15 min |

Monthly deeper update (2 hrs/month):
- Listen to 2 Latent Space podcast episodes
- Read 1 important paper from that month
- Try one new AI tool or model

**Newsletters to subscribe to (all free):**
| Newsletter | URL | Frequency |
|---|---|---|
| The Batch — Andrew Ng | thebatch.deeplearning.ai | Weekly |
| TLDR AI | tldr.tech/ai | Daily, 5 min |
| Import AI — Jack Clark | importai.substack.com | Weekly |
| The Rundown AI | therundown.ai | Daily |

**Blogs to bookmark:**
| Blog | URL | Focus |
|---|---|---|
| Simon Willison | simonwillison.net | Practical AI engineering |
| Lilian Weng | lilianweng.github.io | Technical AI research |
| Eugene Yan | eugeneyan.com | ML engineering |
| Brendan Gregg | brendangregg.com | Systems + performance |
| Agner Fog | agner.org/optimize | C++ optimization |

**For breaking news:**
- Hugging Face Daily Papers: huggingface.co/papers
- arxiv cs.AI and cs.LG sections
- AI Twitter (curate carefully — noisy)

### The 3 AI Projects That Tell a Story

| Month | Project | What it Shows |
|---|---|---|
| Month 1 | AI-Powered CLI tool using Claude API | API usage, prompt engineering, practical thinking |
| Month 2 | RAG system over company docs/codebase | Embeddings, vector search, real application — **demo to leadership** |
| Month 3 | Agentic workflow for engineering tasks | Tool use, multi-step reasoning, real engineering judgment |

---

## Master Projects List

### Recommended: Pick 6–8 and build them deeply

> A few polished projects beat 20 half-finished ones in every interview.
> All projects in C++ unless noted.

| # | Project | Phase | Difficulty | Priority |
|---|---|---|---|---|
| 1 | Unix Shell in C++ | 1 | ⭐⭐ | High |
| 2 | Memory Allocator | 1 | ⭐⭐⭐ | High |
| 3 | Thread Pool in C++ | 1 | ⭐⭐⭐ | High |
| 4 | HTTP Server from Scratch | 1 | ⭐⭐ | High |
| 5 | DNS Resolver | 1 | ⭐⭐⭐ | Medium |
| 6 | Redis Clone | 1 | ⭐⭐⭐ | High |
| 7 | LSM Tree Storage Engine | 2 | ⭐⭐⭐⭐ | Very High |
| 8 | Message Queue (baby Kafka) | 2 | ⭐⭐⭐⭐ | High |
| 9 | **Raft Consensus** | 2 | ⭐⭐⭐⭐⭐ | Critical |
| 10 | **Distributed KV Store** | 2 | ⭐⭐⭐⭐⭐ | Critical |
| 11 | Container Runtime | 3 | ⭐⭐⭐⭐ | High |
| 12 | Load Balancer | 3 | ⭐⭐⭐ | High |
| 13 | Distributed Tracing System | 3 | ⭐⭐⭐⭐ | Medium |
| 14 | **Object Storage System** | 3 | ⭐⭐⭐⭐⭐ | Very High |
| 15 | Lock-Free Queue in C++ | 4 | ⭐⭐⭐⭐ | High |
| 16 | Lock-Free Hash Map in C++ | 4 | ⭐⭐⭐⭐⭐ | High |
| 17 | **Low Latency Order Book** | 4 | ⭐⭐⭐⭐⭐ | Critical for HFT |
| AI-1 | Neural Net from Scratch | 1–2 | ⭐⭐⭐ | High |
| AI-2 | RAG System | AI Month 2 | ⭐⭐⭐ | High |
| AI-3 | Agentic Coding Assistant | AI Month 3 | ⭐⭐⭐⭐ | High |

---

## Master Resources List

### Priority Legend
- 🔴 Must Read — Do not skip
- 🟡 Very Important — Read when relevant
- 🟢 Supplementary — Good to have

| Priority | Resource | Phase | Type |
|---|---|---|---|
| 🔴 | OSTEP (ostep.org) | 1 | Book Free |
| 🔴 | TCP/IP Illustrated — Stevens | 1 | Book |
| 🔴 | A Tour of C++ — Stroustrup | 1 | Book |
| 🔴 | **Effective Modern C++ — Scott Meyers** | 1 | Book |
| 🔴 | C++ Concurrency in Action — Williams | 1 + 4 | Book |
| 🔴 | K&R C Programming Language | 1 | Book |
| 🔴 | Algorithm Design Manual — Skiena | 1 | Book |
| 🔴 | **DDIA — Martin Kleppmann** | 2 | Book |
| 🔴 | **MIT 6.824 Labs** | 2 | Course Free |
| 🔴 | Database Internals — Petrov | 2 | Book |
| 🔴 | Kubernetes in Action — Luksa | 3 | Book |
| 🔴 | SRE Book — Google (Free) | 3 | Book Free |
| 🔴 | Systems Performance — Gregg | 4 | Book |
| 🔴 | Art of Writing Efficient Programs — Pikus | 4 | Book |
| 🔴 | **Optimizing Software in C++ — Agner Fog (Free)** | 4 | Book Free |
| 🔴 | Trading and Exchanges — Harris | 4 | Book |
| 🔴 | Memory Barriers — McKenney (Free) | 4 | Paper Free |
| 🔴 | Karpathy Neural Net Zero to Hero | AI | Video Free |
| 🟡 | C++ Primer — Lippman | 1 | Book |
| 🟡 | Modern C++ Design — Alexandrescu | 1 | Book |
| 🟡 | Exceptional C++ — Herb Sutter | 1 | Book |
| 🟡 | CS144 Stanford (YouTube) | 1 | Course Free |
| 🟡 | Understanding Distributed Systems | 2 | Book |
| 🟡 | CMU 15-445 (YouTube) | 2 | Course Free |
| 🟡 | Kubernetes The Hard Way | 3 | Tutorial Free |
| 🟡 | Learning eBPF — Liz Rice | 3 | Book |
| 🟡 | Art of Multiprocessor Programming | 4 | Book |
| 🟡 | C++ High Performance — Andrist & Sehr | 4 | Book |
| 🟡 | What Every Programmer Should Know About Memory (Free) | 4 | Paper Free |
| 🟡 | CS294 ML Systems — Berkeley | AI | Course Free |
| 🟢 | The Linux Programming Interface | 1 | Book |
| 🟢 | CMU 15-721 (YouTube) | 2 | Course Free |
| 🟢 | Observability Engineering | 3 | Book |
| 🟢 | Programming CUDA — Kirk & Hwu | AI | Book |

---

## Monthly Checklists

---

### Month 1 Checklist

#### Technical (Phase 1)
- [ ] Start OSTEP — read Virtualization section (chapters 1–20)
- [ ] Start Computer Networks — Tanenbaum, chapters 1–3
- [ ] Read K&R C — complete the book
- [ ] Read A Tour of C++ — Stroustrup (fast read, ~1 week)
- [ ] Start Effective Modern C++ — chapters 1–4 (types, auto, modern syntax)
- [ ] Start Neetcode 150 — Arrays, Hashing, Two Pointers sections
- [ ] Set up C++ development environment — CMake, clang/gcc, clangd, sanitizers (ASAN, UBSAN)
- [ ] **Build Project 1:** Unix Shell in C++
- [ ] **Build Project 5:** HTTP Server in C++ (basic, no frameworks)

#### AI Track (Month 1)
- [ ] Watch Karpathy — Intro to Large Language Models
- [ ] Watch Karpathy — How I use LLMs
- [ ] Subscribe to The Batch newsletter
- [ ] Subscribe to TLDR AI
- [ ] Set up Claude, ChatGPT, Gemini accounts
- [ ] Install Cursor or GitHub Copilot — use for C++ coding
- [ ] Take DeepLearning.AI: AI Agents in LangGraph course
- [ ] Take DeepLearning.AI: Multi AI Agent Systems with crewAI
- [ ] Read Lilian Weng's LLM Agents post
- [ ] **Build AI Project:** Simple agent with one tool (LangGraph)

---

### Month 2 Checklist

#### Technical (Phase 1 continued)
- [ ] Finish OSTEP — Concurrency section (chapters 25–35)
- [ ] Read TCP/IP Illustrated — chapters 1–10
- [ ] Effective Modern C++ — chapters 5–7 (rvalue refs, move semantics, lambdas)
- [ ] Neetcode 150 — Stack, Binary Search, Sliding Window sections
- [ ] Start Beej's Guide to Network Programming
- [ ] Read cppreference.com entries for smart pointers (unique_ptr, shared_ptr)
- [ ] **Build Project 2:** Memory Allocator in C++
- [ ] **Build Project 3:** Thread Pool (std::thread, mutex, condition_variable)
- [ ] **Build Project 6:** TCP Chat Application

#### AI Track (Month 1 wrap-up + Month 2 start)
- [ ] Take DeepLearning.AI: Building Agentic RAG with LlamaIndex
- [ ] Read ReAct paper
- [ ] Start following @karpathy, @simonw, @swyx on Twitter
- [ ] Subscribe to Import AI newsletter
- [ ] Start listening to Latent Space podcast (2 episodes)
- [ ] Take DeepLearning.AI: Building Systems with ChatGPT API
- [ ] Take DeepLearning.AI: LangChain for LLM Application Development
- [ ] **Build AI Project:** RAG system over docs or codebase (Month 2 project)
- [ ] Demo RAG system — document what you built

---

### Month 3 Checklist

#### Technical (Phase 1 wrap-up)
- [ ] Finish OSTEP — Persistence section (chapters 36–50)
- [ ] Read TCP/IP Illustrated — chapters 11–20
- [ ] Effective Modern C++ — chapters 8 onward (tweaks and misc)
- [ ] Start C++ Concurrency in Action — chapters 1–4 (threading basics)
- [ ] Neetcode 150 — Trees, Heap/Priority Queue sections
- [ ] **Build Project 4:** In-Memory File System
- [ ] **Build Project 7:** DNS Resolver
- [ ] **Build Project 9:** KV Store — Single Node In-Memory
- [ ] **Build Project 10 (Capstone):** Redis Clone — GET, SET, EXPIRE, LPUSH, persistence
- [ ] Phase 1 review — write notes/blog post on what you learned

#### AI Track (Month 3)
- [ ] Read LangGraph documentation completely
- [ ] Read MCP documentation at modelcontextprotocol.io
- [ ] Read 2 Eugene Yan blog posts on agents
- [ ] Search and read 1 arxiv survey paper on LLM agents
- [ ] Subscribe to The Rundown AI
- [ ] Bookmark: simonwillison.net, lilianweng.github.io, eugeneyan.com
- [ ] **Build AI Project:** Agentic coding assistant (Month 3 project)
- [ ] Set up weekly 45-minute AI update routine permanently
- [ ] Can explain LLMs, agents, RAG, MCP clearly to non-engineers

---

### Month 4 Checklist

#### Technical (Phase 2 begins)
- [ ] Start DDIA — chapters 1–4 (data models, storage engines, encoding)
- [ ] Read MapReduce paper (Google 2004)
- [ ] Read Bigtable paper (Google 2006)
- [ ] Watch MIT 6.824 — first 5 lectures
- [ ] Start CMU 15-445 — first 4 lectures
- [ ] Neetcode 150 — Graphs section
- [ ] **Build Project 11:** Persistent KV Store with WAL
- [ ] **Build Project 12:** Bitcask Storage Engine in C++

#### AI Track (ongoing)
- [ ] Watch 2 Karpathy Neural Net Zero to Hero videos
- [ ] Read weekly newsletters (Monday/Wednesday/Friday routine)
- [ ] Listen to 2 Latent Space episodes
- [ ] **Build AI-1:** Neural network from scratch in C++ (no frameworks)

---

### Month 5 Checklist

#### Technical (Phase 2)
- [ ] DDIA — chapters 5–7 (replication, partitioning, transactions)
- [ ] Read Dynamo paper (Amazon 2007)
- [ ] Read Kafka paper (LinkedIn 2011)
- [ ] Watch MIT 6.824 — lectures 6–10
- [ ] Complete MIT 6.824 Lab 1 (MapReduce)
- [ ] Neetcode 150 — Dynamic Programming section
- [ ] **Build Project 13:** LSM Tree Storage Engine in C++
- [ ] **Build Project 16:** Pub/Sub System

#### AI Track (ongoing)
- [ ] Finish Karpathy Neural Net Zero to Hero series
- [ ] Start CS294 ML Systems Berkeley — first 3 lectures
- [ ] Read Attention Is All You Need paper
- [ ] Read weekly newsletters + 2 podcast episodes
- [ ] **Build AI-2:** Autograd engine in C++

---

### Month 6 Checklist

#### Technical (Phase 2)
- [ ] DDIA — chapters 8–9 (distributed systems trouble, consistency/consensus)
- [ ] Read Raft paper — read twice
- [ ] Watch MIT 6.824 — lectures 11–15
- [ ] Complete MIT 6.824 Lab 2 (Raft) ← **Most important lab**
- [ ] Start Understanding Distributed Systems — chapters 1–8
- [ ] **Build Project 17:** Message Queue (baby Kafka) in C++
- [ ] **Start Project 18:** Raft Consensus Implementation in C++

#### AI Track (ongoing)
- [ ] Finish CS294 ML Systems — first half
- [ ] Read Efficiently Scaling Transformer Inference paper
- [ ] Read weekly newsletters + 2 podcast episodes

---

### Month 7 Checklist

#### Technical (Phase 2)
- [ ] Finish DDIA
- [ ] Read Spanner paper (Google 2012)
- [ ] Read Chubby paper (Google 2006)
- [ ] Complete MIT 6.824 Lab 3 (KV Store on Raft)
- [ ] Finish Raft implementation in C++
- [ ] Start Database Internals — Part 1 (storage engines)
- [ ] **Finish Project 18:** Raft Consensus
- [ ] **Start Project 19:** Distributed KV Store

#### AI Track (ongoing)
- [ ] Finish CS294 ML Systems
- [ ] Read TAO Facebook paper
- [ ] Read weekly newsletters + 2 podcast episodes

---

### Month 8 Checklist

#### Technical (Phase 2 wrap-up)
- [ ] Finish Database Internals — Part 2 (distributed systems)
- [ ] Read Zanzibar paper (Google 2019)
- [ ] Complete MIT 6.824 Lab 4 (Sharded KV)
- [ ] CMU 15-445 — complete all lectures
- [ ] **Complete Project 19 (Capstone):** Distributed KV Store — 3 node, Raft, C++
- [ ] Phase 2 review — document projects with design decisions written up

#### AI Track (ongoing)
- [ ] Read weekly newsletters
- [ ] **Build AI-3:** Distributed training simulation with AllReduce in C++
- [ ] Monthly: try one new AI tool

---

### Months 9–14 (Phase 3 — check off as you go)

#### Cloud & Infrastructure
- [ ] Read Kubernetes in Action — chapters 1–10
- [ ] Complete Kubernetes The Hard Way
- [ ] Read AWS Well-Architected Framework
- [ ] Watch 10 AWS re:Invent "Under the Hood" talks
- [ ] Read SRE Book — complete
- [ ] Start Learning eBPF
- [ ] Read Terraform Up and Running
- [ ] **Build Project 20:** Container Runtime from Scratch (C++)
- [ ] **Build Project 21:** Mini Container Orchestrator
- [ ] **Build Project 22:** Load Balancer (L4 + L7) in C++
- [ ] **Build Project 23:** Distributed Rate Limiter
- [ ] **Build Project 24:** API Gateway
- [ ] **Build Project 25:** Service Mesh / Sidecar Proxy
- [ ] **Build Project 27:** Distributed Tracing System
- [ ] **Build Project 29:** CDN Simulation
- [ ] **Build Project 30 (Capstone):** Object Storage System (baby S3) in C++
- [ ] **Build AI-4:** Inference Server with batching in C++

---

### Months 12–18 (Phase 4 — check off as you go)

#### HFT & Performance
- [ ] Read Systems Performance — Gregg, first half
- [ ] Read Art of Writing Efficient Programs — Pikus
- [ ] Read Trading and Exchanges — Harris
- [ ] Re-read C++ Concurrency in Action — chapters 5–7 (memory model, lock-free)
- [ ] Read Memory Barriers paper — Paul McKenney
- [ ] Read Optimizing Software in C++ — Agner Fog (free PDF)
- [ ] Read What Every Programmer Should Know About Memory — Drepper
- [ ] Watch CppCon "atomic Weapons" — Herb Sutter
- [ ] Watch CppCon lock-free programming — Fedor Pikus (2017)
- [ ] Watch CppCon "C++ atomics, from basic to advanced" — Pikus
- [ ] Read Systems Performance — second half
- [ ] Bookmark and study brendangregg.com tools
- [ ] **Build Project 31:** Lock-Free Queue in C++ (SPSC + MPMC)
- [ ] **Build Project 32:** Lock-Free Hash Map in C++
- [ ] **Build Project 33:** Benchmarking Framework
- [ ] **Build Project 34:** CPU Profiler
- [ ] **Build Project 36:** Market Data Feed Handler (FIX/ITCH binary parsing)
- [ ] **Build Project 37:** UDP Multicast Receiver
- [ ] **Build Project 38 (Capstone):** Low Latency Order Book — benchmarked, flame graphs, documented
- [ ] **Build AI-5:** KV Cache for LLM inference in C++

---

## 🏁 End State — What You Will Be Able to Do

After completing this roadmap you will be able to:

**Technical:**
- Design distributed systems at the level of big tech senior engineers
- Implement consensus algorithms, storage engines, distributed coordination from scratch
- Write modern, idiomatic, production-quality C++17/20
- Write lock-free, cache-efficient, nanosecond-aware C++ code
- Build and operate production cloud infrastructure
- Read and understand any systems paper in the field

**AI:**
- Explain LLMs, agents, RAG, and MCP clearly to any audience
- Build production AI features — RAG systems, agentic workflows, API integrations
- Understand ML infrastructure at a systems level — and contribute to it using C++
- Stay current with AI developments without overwhelming effort

**Career:**
- Competitive for senior engineering roles at big tech (Google, Meta, Amazon, Microsoft)
- Competitive for systems/infrastructure roles at Anthropic, OpenAI, Cloudflare
- Credible candidate for HFT firms (Citadel, Jump Trading, Optiver, Tower Research, DRW)
- Portfolio of 6–8 deep, documented C++ projects showing real engineering judgment

---

> 💡 **Final Reminder:** C++ is the right choice for your goals. Own it completely. The engineers who get HFT roles don't just know C++ — they understand the machine underneath it. That's what this roadmap builds.
>
> Don't collect resources — consume them deeply. One book read slowly with a project built alongside it is worth ten books skimmed. The MIT 6.824 labs alone, if completed fully, will put you ahead of 95% of engineers interviewing at big tech.

---

*Last updated: April 2026*
