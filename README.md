# Awesome Multi-Turn Tool-Calling Agent Training

Curated research on training multi-turn function-calling and tool-using LLM agents.

Last updated: 2026-06-19.

## Scope

This repository tracks papers and resources that are useful if you want to train a multi-turn, tool-calling agentic model.

Included:

- Reinforcement learning, DPO, SFT, distillation, and hybrid post-training methods for tool-using agents.
- Multi-turn tool-use data generation, filtering, and dataset evolution.
- Training environments and rollout infrastructure built for agent RL.
- Datasets intended for training or fine-tuning tool-calling agents.

Out of scope for the main table:

- Pure evaluation benchmarks and leaderboards.
- Safety benchmark papers without a training method.
- Prompting-only agent papers without model training.
- Agent frameworks that do not contribute data, environments, or training algorithms.

Availability labels are intentionally practical:

- `Code`: runnable source, training scripts, or framework code is available.
- `Dataset`: public trajectories, prompts, tasks, or training data are available.
- `Model`: trained model weights or adapters are available.
- `Project`: official project page exists, but the release may be partial.
- `Not found`: no public artifact was found during this pass.

## Main Table

| Date | Work | Main idea / what they did | Code / dataset / model |
| --- | --- | --- | --- |
| 2026-06 | [RODS: Reward-Driven Online Data Synthesis for Multi-Turn Tool-Use Agents](https://arxiv.org/abs/2606.19047) | Closes the loop between GRPO training and data generation: uses rollout reward variance to find capability-boundary tasks, synthesizes structurally matched multi-turn variants, and maintains a dynamic replay buffer. | Not found. |
| 2026-06 | [PACT: Privileged Trace Co-Training for Multi-Turn Tool-Use Agents](https://arxiv.org/abs/2606.16215) | Uses expert traces only during optimization, not rollout-time prompting; combines trace-conditioned RL, component-aware SFT, and prompt-only anchoring for multi-turn tool-use learning. | Project: [pact-project-page](https://zhenbangdu.github.io/pact-project-page); code not found. |
| 2026-06 | [State-Grounded Multi-Agent Synthetic Data Generation for Tool-Augmented LLMs](https://arxiv.org/abs/2606.16307) | Introduces StateGen, a four-role synthetic data platform with user simulator, agent, state-grounded tool simulator, and judge; a structured state manager enforces backend-grounded tool responses across turns. | Not found. |
| 2026-04 | [Multi-Turn Reinforcement Learning for Tool-Calling Agents with Iterative Reward Calibration](https://arxiv.org/abs/2604.02869) | Applies MT-GRPO plus GTPO to customer-service tool calling; calibrates per-turn rewards from rollout discriminativeness so dense rewards align with useful advantages. | Paper says code, analysis, and recipes are released; link not found. |
| 2026-03 | [Training LLMs for Multi-Step Tool Orchestration with Constrained Data Synthesis and Graduated Rewards](https://arxiv.org/abs/2603.24709) | Builds a deterministic cache-backed API environment from real responses and trains with graduated rewards for call validity, argument correctness, and dependency-respecting orchestration. | Code: [horizon-rl/ToolOrchestrationReward](https://github.com/horizon-rl/ToolOrchestrationReward). |
| 2026-03 | [ProRL Agent: Rollout-as-a-Service for RL Training of Multi-Turn LLM Agents](https://arxiv.org/abs/2603.18815) | Decouples agent rollouts from the RL trainer behind an HTTP service, with sandboxed multi-turn environments for software engineering, math, STEM, and coding tasks. | Code: [NVIDIA-NeMo/ProRL-Agent-Server](https://github.com/NVIDIA-NeMo/ProRL-Agent-Server). |
| 2026-01 | [From Failure to Mastery: Generating Hard Samples for Tool-use Agents](https://arxiv.org/abs/2601.01498) | Generates harder tool-use training samples from failure patterns and erroneous environment responses so models learn recovery and robustness rather than only easy successful trajectories. | Dataset: [Bingguang/HardGen](https://huggingface.co/datasets/Bingguang/HardGen); code referenced via [BingguangHao/FunReason](https://github.com/BingguangHao/FunReason). |
| 2025-11 | [Agent-R1: Training Powerful LLM Agents with End-to-End Reinforcement Learning](https://arxiv.org/abs/2511.14460) | Provides a modular, step-native agentic RL framework where the model observes an environment, acts through tools, receives feedback, and continues over multi-step trajectories. | Code: [AgentR1/Agent-R1](https://github.com/AgentR1/Agent-R1). |
| 2025-11 | [SkyRL-Agent: Efficient RL Training for Multi-turn LLM Agent](https://arxiv.org/abs/2511.16108) | Introduces an efficient asynchronous training stack for long-horizon agents; trains SA-SWE-32B from Qwen3-32B purely with RL using a tool-enhanced software-engineering recipe. | Code: [novasky-ai/skyrl](https://github.com/novasky-ai/skyrl). |
| 2025-11 | [LoopTool: Closing the Data-Training Loop for Robust LLM Tool Calls](https://arxiv.org/abs/2511.09148) | Iteratively synthesizes tool-call data, trains a model, mines its failures, and evolves the dataset/model loop so an 8B model can surpass its larger data generator on tool-call tasks. | Code: [Rednote-ExperienceAI-Lab/LoopTool](https://github.com/Rednote-ExperienceAI-Lab/LoopTool). |
| 2025-11 | [Empowering Multi-Turn Tool-Integrated Agentic Reasoning with Group Turn Policy Optimization](https://arxiv.org/abs/2511.14846) | Proposes GTPO for multi-turn tool-integrated reasoning: turn-level rewards, return-based advantage estimation, and self-supervised reward shaping to avoid sparse trajectory-only signals. | Not found. |
| 2025-10 | [TOUCAN: Synthesizing 1.5M Tool-Agentic Data from Real-World MCP Environments](https://arxiv.org/abs/2510.01179) | Creates 1.5M synthetic tool-agent trajectories from 495 real MCP servers and 2,000+ tools, covering multi-turn, multi-step, parallel, sequential, and edge-case tool use. | Code: [TheAgentArk/Toucan](https://github.com/TheAgentArk/Toucan); Dataset: [Agent-Ark/Toucan-1.5M](https://huggingface.co/datasets/Agent-Ark/Toucan-1.5M). |
| 2025-10 | [AgentRL: Scaling Agentic Reinforcement Learning with a Multi-Turn, Multi-Task Framework](https://arxiv.org/abs/2510.04206) | Builds a scalable asynchronous generation-training pipeline with a unified function-call API, containerized environments, cross-policy sampling, and task advantage normalization. | Code: [THUDM/AgentRL](https://github.com/THUDM/AgentRL). |
| 2025-10 | [GEM: A Gym for Agentic LLMs](https://arxiv.org/abs/2510.01051) | Provides a gym-style environment simulator for experience-based LLM training, with async vectorized execution, wrappers, integrated tools, and examples for multiple RL frameworks. | Code: [axon-rl/gem](https://github.com/axon-rl/gem). |
| 2025-09 | [PARL-MT: Learning to Call Functions in Multi-Turn Conversation with Progress Awareness](https://arxiv.org/abs/2509.23206) | Adds explicit progress summaries and future-action plans to multi-turn function-call training, then uses progress-aware RL to reduce context redundancy and improve long-horizon coherence. | Not found. |
| 2025-09 | [Tool-R1: Sample-Efficient Reinforcement Learning for Agentic Tool Use](https://arxiv.org/abs/2509.12867) | Trains LLMs to use user-defined tools and Python libraries through executable code, variable sharing across steps, outcome rewards, and a dynamic queue of high-quality trajectories. | Code: [YBYBZhang/Tool-R1](https://github.com/YBYBZhang/Tool-R1). |
| 2025-09 | [AgentGym-RL: Training LLM Agents for Long-Horizon Decision Making through Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2509.08755) | Trains agents from scratch across diverse interactive environments with ScalingInter-RL, gradually increasing interaction horizons to balance exploitation and exploration. | Code: [WooooDyy/AgentGym-RL](https://github.com/WooooDyy/AgentGym-RL); Dataset: [AgentGym/AgentGym-RL-Data-ID](https://huggingface.co/datasets/AgentGym/AgentGym-RL-Data-ID). |
| 2025-08 | [MUA-RL: Multi-turn User-interacting Agent Reinforcement Learning for Agentic Tool Use](https://arxiv.org/abs/2508.18669) | Puts LLM-simulated users inside the RL loop so agents learn both conversation management and tool invocation under evolving user intent. | Code: [zzwkk/MUA-RL](https://github.com/zzwkk/MUA-RL); Dataset: [zzwkk/MUA-RL-Dataset](https://huggingface.co/datasets/zzwkk/MUA-RL-Dataset). |
| 2025-08 | [Agent Lightning: Train ANY AI Agents with Reinforcement Learning](https://arxiv.org/abs/2508.03680) | Decouples existing agent execution from RL optimization through a unified data interface and hierarchical credit assignment for arbitrary agent workflows. | Project/docs: [microsoft.github.io/agent-lightning](https://microsoft.github.io/agent-lightning/latest/); code linked from project. |
| 2025-05 | [T1: A Tool-Oriented Conversational Dataset for Multi-Turn Agentic Planning](https://arxiv.org/abs/2505.16986) | Provides 13.5K human-verified dialogues over 14 tools and 9 domains with inter-tool dependencies, caching, memory, and dynamic replanning signals for planner training. | Code: [CapitalOne-Research/T1](https://github.com/CapitalOne-Research/T1); Dataset: [capitalone/T1](https://huggingface.co/datasets/capitalone/T1). |
| 2025-05 | [Reinforcing Multi-Turn Reasoning in LLM Agents via Turn-Level Credit Assignment](https://arxiv.org/abs/2505.11821) | Treats multi-turn tool use as an MDP and adds turn-level advantage estimation to GRPO-style training for better credit assignment across tool interactions. | Code: [SiliangZeng/Multi-Turn-RL-Agent](https://github.com/SiliangZeng/Multi-Turn-RL-Agent). |
| 2025-04 | [RAGEN: Understanding Self-Evolution in LLM Agents via Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2504.20073) | Introduces StarPO and RAGEN to study multi-turn agent RL stability, rollout structure, reward variance, and reasoning emergence in interactive environments. | Code/envs: [RAGEN-AI/RAGEN](https://github.com/RAGEN-AI/RAGEN). |
| 2025-04 | [ToolRL: Reward is All Tool Learning Needs](https://arxiv.org/abs/2504.13958) | Systematically studies reward design for tool selection and tool application, then trains tool-use policies with GRPO-style RL. | Code: [qiancheng0/ToolRL](https://github.com/qiancheng0/ToolRL). |
| 2025-04 | [OTC: Optimal Tool Calls via Reinforcement Learning](https://arxiv.org/abs/2504.14870) | Optimizes for accurate answers with minimal necessary tool calls, targeting the tendency to over-call or under-call tools during reasoning. | Not found. |
| 2025-04 | [ReTool: Reinforcement Learning for Strategic Tool Use in LLMs](https://arxiv.org/abs/2504.11536) | Trains models to strategically invoke a code interpreter during reasoning; includes a cold-start data pipeline and RL over code-augmented trajectories. | Code: [ReTool-RL/ReTool](https://github.com/ReTool-RL/ReTool). |
| 2025-04 | [APIGen-MT: Agentic Pipeline for Multi-Turn Data Generation via Simulated Agent-Human Interplay](https://arxiv.org/abs/2504.03601) | Generates verified multi-turn trajectories from task blueprints, reviewer loops, and simulated human-agent interactions; trains xLAM-2-fc-r function-calling models. | Project: [apigen-mt.github.io](https://apigen-mt.github.io/); Dataset/models linked there. |
| 2025-04 | [DiaTool-DPO: Multi-Turn Direct Preference Optimization for Tool-Augmented Large Language Models](https://arxiv.org/abs/2504.02882) | Builds paired correct/incorrect dialogue trajectories and applies DPO to improve clarification, information gathering, and tool-call rejection behavior. | Code: [kakao/diatool-dpo](https://github.com/kakao/diatool-dpo). |
| 2025-03 | [Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning](https://arxiv.org/abs/2503.09516) | Trains models with RL to interleave reasoning and multiple search calls, using retrieved-token masking and outcome rewards for stable multi-turn search behavior. | Code: [PeterGriffinJin/Search-R1](https://github.com/PeterGriffinJin/Search-R1). |
| 2025-03 | [Magnet: Multi-turn Tool-use Data Synthesis and Distillation via Graph Translation](https://arxiv.org/abs/2503.07826) | Synthesizes multi-turn tool-use training trajectories by translating graph-modeled function signature paths into user queries and executable function calls. | Not found. |
| 2025-02 | [CoALM: Can a Single Model Master Both Multi-turn Conversations and Tool Use?](https://arxiv.org/abs/2502.08820) | Builds CoALM-IT to interleave task-oriented dialogue, multi-turn ReAct-style reasoning, and API use, then trains CoALM models across sizes. | Project: [CoALM](https://emrecanacikgoz.github.io/CoALM/). |
| 2024-10 | [Facilitating Multi-turn Function Calling for LLMs via Compositional Instruction Tuning](https://arxiv.org/abs/2410.12952) | Introduces BUTTON and BUTTONInstruct, generating compositional multi-turn function-call data from bottom-up task construction and top-down trajectory simulation. | Code/dataset: [PKU-Baichuan-MLSystemLab/BUTTON](https://github.com/PKU-Baichuan-MLSystemLab/BUTTON). |
| 2024-02 | [WebLINX: Real-World Website Navigation with Multi-Turn Dialogue](https://arxiv.org/abs/2402.05930) | Collects multi-turn user-assistant web navigation demonstrations grounded in browser actions, useful for supervised training of dialogue-conditioned web/tool agents. | Code/data: [McGill-NLP/weblinx](https://github.com/McGill-NLP/weblinx). |
| 2023-07 | [ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs](https://arxiv.org/abs/2307.16789) | Builds ToolBench and trains ToolLLaMA on API-use trajectories across many real APIs, establishing a major tool-learning training baseline. | Code/data: [OpenBMB/ToolBench](https://github.com/OpenBMB/ToolBench). |
| 2023-06 | [ToolAlpaca: Generalized Tool Learning for Language Models with 3000 Simulated Cases](https://arxiv.org/abs/2306.05301) | Uses self-instruct-style synthesis to create diverse simulated tool-use training cases for generalized tool learning. | Code/data: [tangqiaoyu/ToolAlpaca](https://github.com/tangqiaoyu/ToolAlpaca). |
| 2023-05 | [Gorilla: Large Language Model Connected with Massive APIs](https://arxiv.org/abs/2305.15334) | Trains API-call models over large API corpora and established an early large-scale recipe for function-calling model training. | Code/data: [ShishirPatil/gorilla](https://github.com/ShishirPatil/gorilla). |
| 2023-02 | [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761) | Shows self-supervised API-call annotation and filtering so language models learn when and how to invoke tools from their own generated candidates. | Official code/data not found. |

## Watch List

Useful training directions to track next:

- Online data generation loops that adapt to the current policy's failure boundary.
- Turn-level credit assignment for long-horizon tool calls.
- State-grounded synthetic tool simulators that prevent hallucinated tool results during data generation.
- Rollout infrastructure that separates environment execution from GPU-heavy RL optimization.
- Cold-start data recipes for moving from SFT to RL without overfitting to synthetic traces.
- Transfer from one tool family to another: customer support, code, web, search, MCP servers, desktop, mobile, and enterprise APIs.

## Contributing

Please open an issue or pull request with:

- Paper title and link.
- One-sentence reason it belongs here.
- Code, dataset, model, or project links if available.
- A short summary of what the paper actually did for training.

Prefer primary links: arXiv, ACL Anthology, OpenReview, PMLR, official project pages, official GitHub repositories, and official Hugging Face datasets/models.

## Related Lists

- [Awesome Multi-Turn LLMs](https://github.com/yubol-bobo/Awesome-Multi-Turn-LLMs)
- [Awesome Function Callings](https://github.com/Applied-Machine-Learning-Lab/Awesome-Function-Callings)
- [Awesome Agent Reinforcement Learning](https://github.com/0russwest0/Awesome-Agent-RL)
