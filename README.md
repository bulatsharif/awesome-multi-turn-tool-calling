# Awesome Multi-Turn Tool Calling

Curated research on multi-turn function calling, tool-using LLM agents, and agent training.

Last updated: 2026-06-19.

## Scope

This repository tracks papers and resources that are useful if you want to train or evaluate a multi-turn, tool-calling agentic model. The focus is on:

- Multi-turn and stateful function-calling benchmarks.
- Synthetic and verified tool-use data generation.
- Reinforcement learning, DPO, and agent post-training for tool use.
- Interactive environments where agents call APIs, execute code, browse, or update state.

Availability labels are intentionally practical:

- `Code`: runnable source or benchmark harness is available.
- `Dataset`: public data, trajectories, tasks, or model artifacts are available.
- `Project`: official project page links to resources, but the release may be partial.
- `Not found`: no public code or dataset was found during this pass.

## Main Table

| Year | Work | Main idea / what they did | Code / dataset |
| --- | --- | --- | --- |
| 2026 | [tau-Voice: Benchmarking Full-Duplex Voice Agents on Real-World Domains](https://arxiv.org/abs/2603.13686) | Extends tau-style agent evaluation to voice agents that must handle interruptions, turn-taking, policy following, and environment interaction in grounded tasks. | Code/tasks via [sierra-research/tau2-bench](https://github.com/sierra-research/tau2-bench) tau3 release. |
| 2026 | [tau-Knowledge: Evaluating Conversational Agents over Unstructured Knowledge](https://arxiv.org/abs/2603.04370) | Adds knowledge-grounded customer-support workflows where agents must combine document retrieval with state-changing tool calls. | Code/tasks via [sierra-research/tau2-bench](https://github.com/sierra-research/tau2-bench) tau3 release. |
| 2026 | [Training LLMs for Multi-Step Tool Orchestration with Constrained Data Synthesis and Graduated Rewards](https://arxiv.org/abs/2603.24709) | Trains models to execute dependent API sequences using a deterministic cache-backed environment and dense rewards for call validity and dependency consistency. | Code: [horizon-rl/ToolOrchestrationReward](https://github.com/horizon-rl/ToolOrchestrationReward). |
| 2026 | [MT-AgentRisk: Benchmarking and Defending Multi-Turn Safety Risks in Tool-Using Agents](https://arxiv.org/abs/2602.13379) | Studies safety degradation in multi-turn tool-use settings and evaluates attacks/defenses over longer agent interactions. | Not found. |
| 2025 | [Agent-R1: Training Powerful LLM Agents with End-to-End Reinforcement Learning](https://arxiv.org/abs/2511.14460) | Defines a modular, step-native agentic RL framework where models observe, act with tools/environments, receive feedback, and continue over multiple steps. | Code: [AgentR1/Agent-R1](https://github.com/AgentR1/Agent-R1). |
| 2025 | [PARL-MT: Learning to Call Functions in Multi-Turn Conversation with Progress Awareness](https://arxiv.org/abs/2509.23206) | Adds explicit progress summaries and future-action planning to multi-turn function-call training, then uses progress-aware RL. | Not found. |
| 2025 | [MUA-RL: Multi-turn User-interacting Agent Reinforcement Learning for Agentic Tool Use](https://arxiv.org/abs/2508.18669) | Puts LLM-simulated users into the RL loop so agents learn to clarify user needs and call tools in dynamic conversations. | Code: [zzwkk/MUA-RL](https://github.com/zzwkk/MUA-RL); Dataset: [zzwkk/MUA-RL-Dataset](https://huggingface.co/datasets/zzwkk/MUA-RL-Dataset). |
| 2025 | [Agent Lightning: Train ANY AI Agents with Reinforcement Learning](https://arxiv.org/abs/2508.03680) | Decouples existing agent runtimes from RL training, using a data interface and hierarchical credit assignment for arbitrary agent workflows. | Project/docs: [microsoft.github.io/agent-lightning](https://microsoft.github.io/agent-lightning/latest/). |
| 2025 | [tau^2-Bench: Evaluating Conversational Agents in a Dual-Control Environment](https://arxiv.org/abs/2506.07982) | Moves beyond passive user simulators: both the agent and user can act with tools in a shared dynamic telecom environment. | Code/tasks: [sierra-research/tau2-bench](https://github.com/sierra-research/tau2-bench). |
| 2025 | [T1: A Tool-Oriented Conversational Dataset for Multi-Turn Agentic Planning](https://arxiv.org/abs/2505.16986) | Provides 13.5K human-verified dialogues over 14 tools and 9 domains with inter-tool dependencies, caching, and replanning. | Code: [CapitalOne-Research/T1](https://github.com/CapitalOne-Research/T1); Dataset: [capitalone/T1](https://huggingface.co/datasets/capitalone/T1). |
| 2025 | [Reinforcing Multi-Turn Reasoning in LLM Agents via Turn-Level Credit Assignment](https://arxiv.org/abs/2505.11821) | Treats multi-turn tool use as an MDP and improves GRPO-style training with turn-level advantage estimates. | Code: [SiliangZeng/Multi-Turn-RL-Agent](https://github.com/SiliangZeng/Multi-Turn-RL-Agent). |
| 2025 | [Rethinking Stateful Tool Use in Multi-Turn Dialogues: Benchmarks and Challenges](https://aclanthology.org/2025.findings-acl.284/) | Introduces DialogTool and VirtualMobile to evaluate the full lifecycle of stateful tool use: creation, awareness, selection, execution, and role-consistent responses. | Not found. |
| 2025 | [RAGEN: Understanding Self-Evolution in LLM Agents via Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2504.20073) | Studies what makes multi-turn agent RL stable or unstable, introducing StarPO and diagnostics for reward variance, rollout design, and reasoning emergence. | Code/envs: [RAGEN-AI/RAGEN](https://github.com/RAGEN-AI/RAGEN). |
| 2025 | [ToolRL: Reward is All Tool Learning Needs](https://arxiv.org/abs/2504.13958) | Systematically studies reward design for tool selection and tool application, then trains with GRPO-style RL. | Code: [qiancheng0/ToolRL](https://github.com/qiancheng0/ToolRL). |
| 2025 | [APIGen-MT: Agentic Pipeline for Multi-Turn Data Generation via Simulated Agent-Human Interplay](https://arxiv.org/abs/2504.03601) | Generates verified multi-turn tool-use trajectories from blueprints, review loops, and simulated human-agent interactions; trains xLAM-2-fc-r models. | Project: [apigen-mt.github.io](https://apigen-mt.github.io/); Dataset/models linked there. |
| 2025 | [DiaTool-DPO: Multi-Turn Direct Preference Optimization for Tool-Augmented Large Language Models](https://arxiv.org/abs/2504.02882) | Builds paired correct/incorrect multi-turn dialogue trajectories and applies DPO to improve information gathering and tool-call rejection. | Code: [kakao/diatool-dpo](https://github.com/kakao/diatool-dpo). |
| 2025 | [Multi-Mission Tool Bench: Assessing the Robustness of LLM Agents in Dynamic Tool-Using Dialogues](https://arxiv.org/abs/2504.02623) | Evaluates robustness when related missions shift across a conversation and the agent must reuse prior dialogue state. | Not found. |
| 2025 | [ComplexFuncBench: Exploring Multi-Step and Constrained Function Calling under Long-Context Scenario](https://arxiv.org/abs/2501.10132) | Benchmarks difficult function-calling cases: multi-step calls, constraints, implicit parameter reasoning, long parameter values, and 128K context. | Code/dataset: [zai-org/ComplexFuncBench](https://github.com/zai-org/ComplexFuncBench). |
| 2025 | [The Berkeley Function Calling Leaderboard (BFCL): From Tool Use to Agentic Evaluation of Large Language Models](https://proceedings.mlr.press/v267/patil25a.html) | Standardizes function-call evaluation from AST-level single-turn calls through multi-turn, multi-step, live, memory, and web-search agentic tasks. | Code: [Gorilla BFCL](https://github.com/ShishirPatil/gorilla/tree/main/berkeley-function-call-leaderboard); Dataset: [gorilla-llm/Berkeley-Function-Calling-Leaderboard](https://huggingface.co/datasets/gorilla-llm/Berkeley-Function-Calling-Leaderboard). |
| 2025 | [LMRL Gym: Benchmarks for Multi-Turn Reinforcement Learning with Language Models](https://proceedings.mlr.press/v267/abdulhai25a.html) | Provides multi-turn RL tasks for dialogue and text games, plus baseline tooling for policy/value-based RL with LMs. | Code/dataset: [abdulhaim/LMRL-Gym](https://github.com/abdulhaim/LMRL-Gym). |
| 2025 | [NESTFUL: A Benchmark for Evaluating LLMs on Nested Sequences of API Calls](https://arxiv.org/abs/2409.03797) | Tests nested API sequences where outputs from earlier calls must be passed into later calls; includes executable samples. | Code: [IBM/NESTFUL](https://github.com/IBM/NESTFUL); Dataset: [ibm-research/nestful](https://huggingface.co/datasets/ibm-research/nestful). |
| 2025 | [HammerBench: Fine-Grained Function-Calling Evaluation in Real Mobile Device Scenarios](https://arxiv.org/abs/2412.16516) | Evaluates function calling in realistic mobile-assistant interactions with imperfect instructions and user intent shifts. | Not found in this pass. |
| 2025 | [CoALM: Can a Single Model Master Both Multi-turn Conversations and Tool Use?](https://arxiv.org/abs/2502.08820) | Builds CoALM-IT to interleave task-oriented dialogue, multi-turn ReAct reasoning, and complex API use in one model family. | Project: [CoALM](https://emrecanacikgoz.github.io/CoALM/). |
| 2024 | [Facilitating Multi-turn Function Calling for LLMs via Compositional Instruction Tuning](https://arxiv.org/abs/2410.12952) | Introduces BUTTON and BUTTONInstruct, generating compositional multi-turn function-call data from bottom-up task construction and top-down trajectory simulation. | Code/dataset: [PKU-Baichuan-MLSystemLab/BUTTON](https://github.com/PKU-Baichuan-MLSystemLab/BUTTON). |
| 2024 | [ToolSandbox: A Stateful, Conversational, Interactive Evaluation Benchmark for LLM Tool Use Capabilities](https://arxiv.org/abs/2408.04682) | Adds stateful tool execution, implicit state dependencies, user simulation, and milestone-based evaluation over arbitrary trajectories. | Code/benchmark: [apple/ToolSandbox](https://github.com/apple/ToolSandbox). |
| 2024 | [AppWorld: A Controllable World of Apps and People for Benchmarking Interactive Coding Agents](https://arxiv.org/abs/2407.18901) | Creates an executable world of everyday apps with 457 APIs and 750 tasks requiring interactive code generation and API calls. | Code/dataset: [StonyBrookNLP/appworld](https://github.com/StonyBrookNLP/appworld). |
| 2024 | [tau-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045) | Evaluates customer-service agents in dynamic user conversations with domain policies, API tools, state checks, and reliability metrics such as pass^k. | Code/data: [sierra-research/tau-bench](https://github.com/sierra-research/tau-bench); latest tasks now point to tau2/tau3. |
| 2024 | [StableToolBench: Towards Stable Large-Scale Benchmarking on Tool Learning of Large Language Models](https://arxiv.org/abs/2403.07714) | Stabilizes ToolBench-style evaluation by reducing API instability and improving reproducibility of large-scale tool-learning benchmarks. | Code/data: [THUNLP-MT/StableToolBench](https://github.com/THUNLP-MT/StableToolBench). |
| 2024 | [WebLINX: Real-World Website Navigation with Multi-Turn Dialogue](https://arxiv.org/abs/2402.05930) | Collects multi-turn user-assistant web navigation demonstrations grounded in browser actions, useful for training dialogue-conditioned tool agents. | Code/data: [McGill-NLP/weblinx](https://github.com/McGill-NLP/weblinx). |
| 2023 | [ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs](https://arxiv.org/abs/2307.16789) | Builds ToolBench and trains ToolLLaMA on API-use trajectories across many real APIs, establishing a major tool-learning baseline. | Code/data: [OpenBMB/ToolBench](https://github.com/OpenBMB/ToolBench). |
| 2023 | [MINT: Evaluating LLMs in Multi-turn Interaction with Tools and Language Feedback](https://arxiv.org/abs/2309.10691) | Evaluates agents that iteratively use tools and receive natural-language feedback across multi-turn tasks. | Code/data: [xingyaoww/mint-bench](https://github.com/xingyaoww/mint-bench). |
| 2023 | [InterCode: Standardizing and Benchmarking Interactive Coding with Execution Feedback](https://arxiv.org/abs/2306.14898) | Provides interactive coding environments where models repeatedly issue commands, observe execution feedback, and revise. | Code/data: [princeton-nlp/intercode](https://github.com/princeton-nlp/intercode). |
| 2023 | [API-Bank: A Comprehensive Benchmark for Tool-Augmented LLMs](https://arxiv.org/abs/2304.08244) | Builds tool-augmented dialogue tasks with APIs, evaluation protocols, and multi-step user requests. | Code/data: [AlibabaResearch/DAMO-ConvAI API-Bank](https://github.com/AlibabaResearch/DAMO-ConvAI/tree/main/api-bank). |
| 2023 | [Gorilla: Large Language Model Connected with Massive APIs](https://arxiv.org/abs/2305.15334) | Trains and evaluates API-call models over large API corpora, leading into the Gorilla/BFCL ecosystem. | Code/data: [ShishirPatil/gorilla](https://github.com/ShishirPatil/gorilla). |
| 2023 | [ToolAlpaca: Generalized Tool Learning for Language Models with 3000 Simulated Cases](https://arxiv.org/abs/2306.05301) | Uses self-instruct style synthesis to create diverse tool-use training cases over simulated APIs. | Code/data: [tangqiaoyu/ToolAlpaca](https://github.com/tangqiaoyu/ToolAlpaca). |
| 2023 | [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761) | Shows that language models can self-supervise API-call annotations and learn when/how to invoke tools. | Official code/data not found. |
| 2023 | [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) | Introduces interleaved reasoning/action traces for agents that think, act, observe, and revise over multi-step tasks. | Code: [ysymyth/ReAct](https://github.com/ysymyth/ReAct). |

## Watch List

Useful directions to track next:

- Agentic RL infrastructure: rollout serving, sandbox orchestration, trajectory storage, reward attribution, and evaluation reproducibility.
- Stateful evaluation: memory, mutating tools, user-driven state changes, and benchmarks that retain evidence traces.
- Training data quality: verifiable synthetic trajectories, human-verified multi-turn tasks, and leakage-resistant benchmark construction.
- Safety and policy following: multi-turn jailbreaks, delayed unsafe actions, and robust refusal/confirmation behavior around tools.
- Domain transfer: whether skills trained on tau/BFCL-style environments transfer to web, mobile, enterprise APIs, coding, and voice.

## Contributing

Please open an issue or pull request with:

- Paper title and link.
- One-sentence reason it belongs here.
- Code, dataset, model, or project links if available.
- A short summary of what the paper actually did, not just what it claims.

Prefer primary links: arXiv, ACL Anthology, OpenReview, PMLR, official project pages, official GitHub repositories, and official Hugging Face datasets/models.

## Related Lists

- [Awesome Multi-Turn LLMs](https://github.com/yubol-bobo/Awesome-Multi-Turn-LLMs)
- [Awesome Function Callings](https://github.com/Applied-Machine-Learning-Lab/Awesome-Function-Callings)
- [Awesome Agent Reinforcement Learning](https://github.com/0russwest0/Awesome-Agent-RL)
