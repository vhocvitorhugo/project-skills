# 11 — IA, Agentes & Engenharia de Prompt

> Agentes/orquestração, prompts/contexto, RAG/memória, LLMs/MLOps e criação de skills.

**Total nesta categoria:** 259 skills em 5 subpastas

[← Voltar ao índice principal](../README.md)

## Subpastas

| Subpasta | Qtd. |
| :--- | :---: |
| [`agentes-e-orquestracao/`](./agentes-e-orquestracao/) | 74 |
| [`criacao-de-skills-e-meta/`](./criacao-de-skills-e-meta/) | 25 |
| [`llms-e-mlops/`](./llms-e-mlops/) | 118 |
| [`prompts-e-contexto/`](./prompts-e-contexto/) | 31 |
| [`rag-memoria-e-embeddings/`](./rag-memoria-e-embeddings/) | 22 |

## `agentes-e-orquestracao`

| Skill | Descrição |
| :--- | :--- |
| [`aas-compose-stack`](./agentes-e-orquestracao/aas-compose-stack/SKILL.md) | Preserve the coding agent's explicit AAS skill selection as a validated stack and optional evidence. |
| [`agent-creator`](./agentes-e-orquestracao/agent-creator/SKILL.md) | Create custom AI subagents with proper plugin structure, persona generation, and companion routing skills. |
| [`agent-evaluation`](./agentes-e-orquestracao/agent-evaluation/SKILL.md) | Evaluate agent behavior with versioned cases and explicit verifiers. Use when comparing agent or prompt changes, reproducing failures, or ru... |
| [`agent-evaluation-reporting`](./agentes-e-orquestracao/agent-evaluation-reporting/SKILL.md) | Use when summarizing agent evaluations where autonomous, assisted, failed, timed-out, or invalid outcomes must remain distinct and comparabl... |
| [`agent-framework-azure-ai-py`](./agentes-e-orquestracao/agent-framework-azure-ai-py/SKILL.md) | Build persistent agents on Azure AI Foundry using the Microsoft Agent Framework Python SDK. |
| [`agent-manager-skill`](./agentes-e-orquestracao/agent-manager-skill/SKILL.md) | Manage multiple local CLI agents via tmux sessions (start/stop/monitor/assign) in an explicitly authorized workspace. |
| [`agent-memory`](./agentes-e-orquestracao/agent-memory/SKILL.md) | A hybrid memory system that provides persistent, searchable knowledge management for AI agents. |
| [`agent-memory-discipline`](./agentes-e-orquestracao/agent-memory-discipline/SKILL.md) | Rules for when an agent should recall from long-term memory before acting and when it should save decisions, corrections and failures afterw... |
| [`agent-memory-mcp`](./agentes-e-orquestracao/agent-memory-mcp/SKILL.md) | A hybrid memory system that provides persistent, searchable knowledge management for AI agents (Architecture, Patterns, Decisions). |
| [`agent-memory-systems`](./agentes-e-orquestracao/agent-memory-systems/SKILL.md) | Design tenant-scoped memory, retrieval and retention for agents. Use when planning RAG, conversation history, vector stores or remembering a... |
| [`agent-orchestration-improve-agent`](./agentes-e-orquestracao/agent-orchestration-improve-agent/SKILL.md) | Systematic improvement of existing agents through performance analysis, prompt engineering, and continuous iteration. |
| [`agent-orchestration-multi-agent-optimize`](./agentes-e-orquestracao/agent-orchestration-multi-agent-optimize/SKILL.md) | Optimize multi-agent systems with coordinated profiling, workload distribution, and cost-aware orchestration. Use when improving agent perfo... |
| [`agent-orchestrator`](./agentes-e-orquestracao/agent-orchestrator/SKILL.md) | Meta-skill que orquestra todos os agentes do ecossistema. Scan automatico de skills, match por capacidades, coordenacao de workflows multi-s... |
| [`agent-self-scheduling`](./agentes-e-orquestracao/agent-self-scheduling/SKILL.md) | Schedule AI agent runs with cron, loops, or external clocks while avoiding unsafe tight autonomous timers. |
| [`agent-squad`](./agentes-e-orquestracao/agent-squad/SKILL.md) | Main agent orchestrator that coordinates a specialized squad of agents |
| [`agent-tool-builder`](./agentes-e-orquestracao/agent-tool-builder/SKILL.md) | Tools are how AI agents interact with the world. A well-designed |
| [`ai-engineer`](./agentes-e-orquestracao/ai-engineer/SKILL.md) | Build production-ready LLM applications, advanced RAG systems, and intelligent agents. Implements vector search, multimodal AI, agent orches... |
| [`ai-engineering-toolkit`](./agentes-e-orquestracao/ai-engineering-toolkit/SKILL.md) | Overview of six AI engineering workflows: prompt evaluation (8-dimension scoring), context budget planning, RAG pipeline design, agent secur... |
| [`autonomous-agent-patterns`](./agentes-e-orquestracao/autonomous-agent-patterns/SKILL.md) | Design patterns for building autonomous coding agents, inspired by [Cline](https://github.com/cline/cline) and [OpenAI Codex](https://github... |
| [`bdi-mental-states`](./agentes-e-orquestracao/bdi-mental-states/SKILL.md) | This skill should be used when the user asks to "model agent mental states", "implement BDI architecture", "create belief-desire-intention m... |
| [`context-agent`](./agentes-e-orquestracao/context-agent/SKILL.md) | Agente de contexto para continuidade entre sessoes. Salva resumos, decisoes, tarefas pendentes e carrega briefing automatico na sessao segui... |
| [`context-compression`](./agentes-e-orquestracao/context-compression/SKILL.md) | When agent sessions generate millions of tokens of conversation history, compression becomes mandatory. The naive approach is aggressive com... |
| [`context-engineering`](./agentes-e-orquestracao/context-engineering/SKILL.md) | Optimizes agent context setup. Use when starting a new session, when agent output quality degrades, when switching between tasks, or when yo... |
| [`context-management-context-restore`](./agentes-e-orquestracao/context-management-context-restore/SKILL.md) | Resume interrupted project work from a handoff and current checkout evidence; reconcile completed work, pending changes and existing user co... |
| [`crewai`](./agentes-e-orquestracao/crewai/SKILL.md) | Design role-based agents, tasks, crews, and flows with CrewAI. |
| [`evaluation`](./agentes-e-orquestracao/evaluation/SKILL.md) | Build evaluation frameworks for agent systems. Use when testing agent performance systematically, validating context engineering choices, or... |
| [`goal-instruction-writer`](./agentes-e-orquestracao/goal-instruction-writer/SKILL.md) | Preview, draft, refine, or audit durable agent Goals with acceptance evidence, drift controls, proportional verification, and bounded waitin... |
| [`goal-loop`](./agentes-e-orquestracao/goal-loop/SKILL.md) | Draft and explain persistent goal-loop prompts for long-running agent work with clear stop conditions. |
| [`grok-build`](./agentes-e-orquestracao/grok-build/SKILL.md) | Delegate well-specified implementation tasks to xAI's Grok Build CLI running headlessly while the orchestrating agent plans, writes task spe... |
| [`hierarchical-agent-memory`](./agentes-e-orquestracao/hierarchical-agent-memory/SKILL.md) | Scoped CLAUDE.md memory system that reduces context token spend. Creates directory-level context files, tracks savings via dashboard, and ro... |
| [`idea-evaluator`](./agentes-e-orquestracao/idea-evaluator/SKILL.md) | Evaluates an idea by hosting a multi-turn debate between a Pro and Con agent, delivering a final verdict on whether it's worth pursuing. |
| [`lambda-lang`](./agentes-e-orquestracao/lambda-lang/SKILL.md) | Native agent-to-agent language for compact multi-agent messaging. A shared tongue agents speak directly, not a translation layer. 340+ atoms... |
| [`langchain-architecture`](./agentes-e-orquestracao/langchain-architecture/SKILL.md) | Master the LangChain framework for building sophisticated LLM applications with agents, chains, memory, and tool integration. |
| [`langgraph`](./agentes-e-orquestracao/langgraph/SKILL.md) | Expert in LangGraph - the production-grade framework for building |
| [`llm-application-dev-langchain-agent`](./agentes-e-orquestracao/llm-application-dev-langchain-agent/SKILL.md) | You are an expert LangChain agent developer specializing in production-grade AI systems using LangChain 0.1+ and LangGraph. |
| [`loop-library`](./agentes-e-orquestracao/loop-library/SKILL.md) | Find, compare, adapt, and design bounded AI-agent feedback loops with explicit checks, stop rules, guardrails, and handoffs. |
| [`loopy`](./agentes-e-orquestracao/loopy/SKILL.md) | Discover, find, compare, audit, repair, adapt, craft, run, debrief, and prepare repeatable AI-agent loops for publication. |
| [`manage-skills`](./agentes-e-orquestracao/manage-skills/SKILL.md) | Discover, list, create, edit, toggle, copy, move, and delete AI agent skills across 11 tools (Cursor, Claude, Agents, Windsurf, Copilot, Cod... |
| [`memory-handoff`](./agentes-e-orquestracao/memory-handoff/SKILL.md) | Portable session handoff across agent CLIs: read a project's handoff file at session start, rewrite it at session end, so the next session s... |
| [`moyu`](./agentes-e-orquestracao/moyu/SKILL.md) | Anti-over-engineering guardrail that activates when an AI coding agent expands |
| [`multi-agent-architect`](./agentes-e-orquestracao/multi-agent-architect/SKILL.md) | Design and optimize production-grade multi-agent systems with LangGraph, LangChain, and DeepAgents for complex AI workflows. |
| [`multi-agent-brainstorming`](./agentes-e-orquestracao/multi-agent-brainstorming/SKILL.md) | Simulate a structured peer-review process using multiple specialized agents to validate designs, surface hidden assumptions, and identify fa... |
| [`multi-agent-patterns`](./agentes-e-orquestracao/multi-agent-patterns/SKILL.md) | This skill should be used when the user asks to "design multi-agent system", "implement supervisor pattern", "create swarm architecture", "c... |
| [`multi-agent-task-orchestrator`](./agentes-e-orquestracao/multi-agent-task-orchestrator/SKILL.md) | Route tasks to specialized AI agents with anti-duplication, quality gates, and 30-minute heartbeat monitoring |
| [`odw`](./agentes-e-orquestracao/odw/SKILL.md) | Dynamic multi-agent workflows — plan first, then orchestrate parallel agents with adversarial verification via the local odw daemon. Use whe... |
| [`open-dynamic-workflows`](./agentes-e-orquestracao/open-dynamic-workflows/SKILL.md) | Plan, orchestrate, and adversarially verify parallel AI coding agents with a dynamic multi-agent workflow engine. |
| [`parallel-agents`](./agentes-e-orquestracao/parallel-agents/SKILL.md) | Multi-agent orchestration patterns. Use when multiple independent tasks can run with different domain expertise or when comprehensive analys... |
| [`pi-delegate`](./agentes-e-orquestracao/pi-delegate/SKILL.md) | Delegate coding tasks to the Pi coding agent CLI (`pi`) only when the |
| [`pilot-protocol`](./agentes-e-orquestracao/pilot-protocol/SKILL.md) | Give an AI agent a permanent network address, encrypted P2P messaging, and an installable app store via Pilot Protocol |
| [`recursive-context-pruning-token-budgeting`](./agentes-e-orquestracao/recursive-context-pruning-token-budgeting/SKILL.md) | Optimizes AI agent performance by pruning redundant context, managing token usage, and enforcing ultra-concise, direct-to-value responses. |
| [`review-multi-agent-orchestration`](./agentes-e-orquestracao/review-multi-agent-orchestration/SKILL.md) | Use when a supervisor, swarm, graph, planner-worker system, or parallel agent workflow needs review for task boundaries, shared state, branc... |
| [`run-deep-swe`](./agentes-e-orquestracao/run-deep-swe/SKILL.md) | Run reproducible DeepSWE coding-agent benchmark evaluations through OpenRouter and mini-swe-agent. |
| [`skill-improver`](./agentes-e-orquestracao/skill-improver/SKILL.md) | Iteratively improve a Claude Code skill using the skill-reviewer agent until it meets quality standards. Use when improving a skill with mul... |
| [`skill-issue`](./agentes-e-orquestracao/skill-issue/SKILL.md) | Find out why a coding-agent skill won't fire — grade each SKILL.md A–F on activation, simulate which skill a prompt triggers, and flag colli... |
| [`skill-optimizer`](./agentes-e-orquestracao/skill-optimizer/SKILL.md) | Diagnose and optimize Agent Skills (SKILL.md) with real session data and research-backed static analysis. Works with Claude Code, Codex, and... |
| [`skill-scanner`](./agentes-e-orquestracao/skill-scanner/SKILL.md) | Scan agent skills for security issues before adoption. Detects prompt injection, malicious code, excessive permissions, secret exposure, and... |
| [`skill-seekers`](./agentes-e-orquestracao/skill-seekers/SKILL.md) | Convert approved documentation, repositories, or PDFs into an agent skill using the Skill Seekers workflow, then review the generated conten... |
| [`skill-writer`](./agentes-e-orquestracao/skill-writer/SKILL.md) | Create and improve agent skills following the Agent Skills specification. Use when asked to create, write, or update skills. |
| [`subagent-orchestrator`](./agentes-e-orquestracao/subagent-orchestrator/SKILL.md) | Coordinate quota-aware parallel subagents for large, multi-file Antigravity tasks. |
| [`tool-design`](./agentes-e-orquestracao/tool-design/SKILL.md) | Build tools that agents can use effectively, including architectural reduction patterns. Use when creating new tools for agent systems, debu... |
| [`using-agent-skills`](./agentes-e-orquestracao/using-agent-skills/SKILL.md) | Meta-skill for discovering and invoking the right agent skill for the |
| [`warp-delegate`](./agentes-e-orquestracao/warp-delegate/SKILL.md) | Delegate coding tasks to the Warp Agent CLI (`oz`) only when the user |
| [`writing-skills`](./agentes-e-orquestracao/writing-skills/SKILL.md) | Use when creating, updating, or improving agent skills. |
| [`yao-meta-skill`](./agentes-e-orquestracao/yao-meta-skill/SKILL.md) | Create, refactor, evaluate, and package agent skills from workflows, prompts, transcripts, docs, or notes. Use for skill creation, reusable ... |

## `prompts-e-contexto`

| Skill | Descrição |
| :--- | :--- |
| [`audit-context-building`](./prompts-e-contexto/audit-context-building/SKILL.md) | Enables ultra-granular, line-by-line code analysis to build deep architectural context before vulnerability or bug finding. |
| [`bdistill-behavioral-xray`](./prompts-e-contexto/bdistill-behavioral-xray/SKILL.md) | X-ray any AI model's behavioral patterns — refusal boundaries, hallucination tendencies, reasoning style, formatting defaults. No API key ne... |
| [`context-degradation`](./prompts-e-contexto/context-degradation/SKILL.md) | Language models exhibit predictable degradation patterns as context length increases. Understanding these patterns is essential for diagnosi... |
| [`context-driven-development`](./prompts-e-contexto/context-driven-development/SKILL.md) | Guide for implementing and maintaining context as a managed artifact alongside code, enabling consistent AI interactions and team alignment ... |
| [`context-fundamentals`](./prompts-e-contexto/context-fundamentals/SKILL.md) | Context is the complete state available to a language model at inference time. It includes everything the model can attend to when generatin... |
| [`context-guardian`](./prompts-e-contexto/context-guardian/SKILL.md) | Guardiao de contexto que preserva dados criticos antes da compactacao automatica. Snapshots, verificacao de integridade e reducao de perda d... |
| [`context-management-context-save`](./prompts-e-contexto/context-management-context-save/SKILL.md) | Use when working with context management context save |
| [`context-manager`](./prompts-e-contexto/context-manager/SKILL.md) | Elite AI context engineering specialist mastering dynamic context management, vector databases, knowledge graphs, and intelligent memory sys... |
| [`context-optimization`](./prompts-e-contexto/context-optimization/SKILL.md) | Context optimization extends the effective capacity of limited context windows through strategic compression, masking, caching, and partitio... |
| [`context-window-management`](./prompts-e-contexto/context-window-management/SKILL.md) | Strategies for managing LLM context windows including |
| [`delegating-to-agents`](./prompts-e-contexto/delegating-to-agents/SKILL.md) | Delegate bounded work to other AI agents while preserving context, ownership, and progress checks. |
| [`diary`](./prompts-e-contexto/diary/SKILL.md) | Unified Diary System: A context-preserving automated logger for multi-project development. |
| [`ejentum-reasoning-harness`](./prompts-e-contexto/ejentum-reasoning-harness/SKILL.md) | MCP server exposing four cognitive harness modes (reasoning, code, anti-deception, memory). Each call returns an engineered scaffold (failur... |
| [`fable-safe-prompt`](./prompts-e-contexto/fable-safe-prompt/SKILL.md) | Rewrite allowed prompts to reduce false-positive safety triggers without bypassing policy or changing intent. |
| [`faf-context`](./prompts-e-contexto/faf-context/SKILL.md) | Get your project to 100% ✪ AI-readiness, fast — the AI auto-detects your stack and only asks for what it can't know (your goal and the human... |
| [`filesystem-context`](./prompts-e-contexto/filesystem-context/SKILL.md) | Use for file-based context management, dynamic context discovery, and reducing context window bloat. Offload context to files for just-in-ti... |
| [`geminiignore-finops`](./prompts-e-contexto/geminiignore-finops/SKILL.md) | Configure and optimize .geminiignore files for AI context window efficiency and token cost reduction (FinOps). |
| [`hugging-face-evaluation`](./prompts-e-contexto/hugging-face-evaluation/SKILL.md) | Add and manage evaluation results in Hugging Face model cards. Supports extracting eval tables from README content, importing scores from Ar... |
| [`llm-application-dev-ai-assistant`](./prompts-e-contexto/llm-application-dev-ai-assistant/SKILL.md) | Design and implement conversational AI assistants with context management, integration boundaries, and validation. |
| [`llm-application-dev-prompt-optimize`](./prompts-e-contexto/llm-application-dev-prompt-optimize/SKILL.md) | Improve LLM prompts using task-specific evaluation, structured instructions, and regression checks. |
| [`llm-ops`](./prompts-e-contexto/llm-ops/SKILL.md) | LLM Operations -- RAG, embeddings, vector databases, fine-tuning, prompt engineering avancado, custos de LLM, evals de qualidade e arquitetu... |
| [`llm-prompt-optimizer`](./prompts-e-contexto/llm-prompt-optimizer/SKILL.md) | Use when improving prompts for any LLM. Applies proven prompt engineering techniques to boost output quality, reduce hallucinations, and cut... |
| [`prompt-caching`](./prompts-e-contexto/prompt-caching/SKILL.md) | Caching strategies for LLM prompts including Anthropic prompt |
| [`prompt-engineering`](./prompts-e-contexto/prompt-engineering/SKILL.md) | Expert guide on prompt engineering patterns, best practices, and optimization techniques. Use when user wants to improve prompts, learn prom... |
| [`prompt-engineering-patterns`](./prompts-e-contexto/prompt-engineering-patterns/SKILL.md) | Master advanced prompt engineering techniques to maximize LLM performance, reliability, and controllability. |
| [`skill-suggester`](./prompts-e-contexto/skill-suggester/SKILL.md) | Scan prompt history for recurring patterns and unmet needs, then propose new skills or command templates |
| [`sybil-glm53-offload-setup`](./prompts-e-contexto/sybil-glm53-offload-setup/SKILL.md) | Select, verify and benchmark a GLM-5.3-Flash EXL3 offload mode on a single supported Linux NVIDIA host. |
| [`sybil-inference-optimisation`](./prompts-e-contexto/sybil-inference-optimisation/SKILL.md) | Benchmark and tune local LLM serving against a measured ceiling with controlled comparisons, resource limits and quality gates. |
| [`the-honoured-one`](./prompts-e-contexto/the-honoured-one/SKILL.md) | Forces the AI to fully load context and read relevant files before performing complex, multi-file tasks, architectural changes, or debugging... |
| [`unified-ai-gateway`](./prompts-e-contexto/unified-ai-gateway/SKILL.md) | Operate and evaluate Unified AI System through fifteen governed MCP tools, including provider-free prompt enhancement, while preserving fake... |
| [`zipai-optimizer`](./prompts-e-contexto/zipai-optimizer/SKILL.md) | Ultra-dense token optimizer skill for prompt caching, log pruning, AST-based inspection, and minified JSON payloads. |

## `rag-memoria-e-embeddings`

| Skill | Descrição |
| :--- | :--- |
| [`accint-solve`](./rag-memoria-e-embeddings/accint-solve/SKILL.md) | Route a goal through acc's scored-memory loop via acc_act(runtime="solve"); deliberate any returned brain_frame and submit via continue. |
| [`ai-product`](./rag-memoria-e-embeddings/ai-product/SKILL.md) | Design and evaluate LLM product features, retrieval, validated outputs, latency, and cost controls. |
| [`clarity-gate`](./rag-memoria-e-embeddings/clarity-gate/SKILL.md) | Pre-ingestion verification for epistemic quality in RAG systems. |
| [`conversation-memory`](./rag-memoria-e-embeddings/conversation-memory/SKILL.md) | Persistent memory systems for LLM conversations including |
| [`deep-research`](./rag-memoria-e-embeddings/deep-research/SKILL.md) | Run autonomous research tasks that plan, search, read, and synthesize information into comprehensive reports. |
| [`embedding-strategies`](./rag-memoria-e-embeddings/embedding-strategies/SKILL.md) | Guide to selecting and optimizing embedding models for vector search applications. |
| [`exa-search`](./rag-memoria-e-embeddings/exa-search/SKILL.md) | Semantic search, similar content discovery, and structured research using Exa API. Use when you need semantic/embeddings-based search, findi... |
| [`hf-mcp`](./rag-memoria-e-embeddings/hf-mcp/SKILL.md) | Use Hugging Face Hub via MCP server tools. Search models, datasets, Spaces, papers. Get repo details, fetch documentation, run compute jobs,... |
| [`hf-mem`](./rag-memoria-e-embeddings/hf-mem/SKILL.md) | Hugging Face CLI to estimate the required memory to load Safetensors or GGUF model weights for inference from the Hugging Face Hub |
| [`hybrid-search-implementation`](./rag-memoria-e-embeddings/hybrid-search-implementation/SKILL.md) | Combine vector and keyword search for improved retrieval. Use when implementing RAG systems, building search engines, or when neither approa... |
| [`llm-app-patterns`](./rag-memoria-e-embeddings/llm-app-patterns/SKILL.md) | Architecture and integration sketches for LLM applications, with explicit retrieval, tool, privacy and verification boundaries. |
| [`memory-systems`](./rag-memoria-e-embeddings/memory-systems/SKILL.md) | Design short-term, long-term, and graph-based memory architectures. Use when building agents that must persist across sessions, needing to m... |
| [`mesh-memory`](./rag-memoria-e-embeddings/mesh-memory/SKILL.md) | Self-hosted semantic memory for AI agents via MCP. Save worklogs, decisions, and notes, then recall them across sessions by meaning, not key... |
| [`rag-engineer`](./rag-memoria-e-embeddings/rag-engineer/SKILL.md) | Expert in building Retrieval-Augmented Generation systems. Masters |
| [`routerbase-model-gateway`](./rag-memoria-e-embeddings/routerbase-model-gateway/SKILL.md) | Integrate RouterBase as an OpenAI-compatible model gateway for routing GPT, Claude, Gemini, media, audio, and embedding requests. |
| [`seek-and-analyze-video`](./rag-memoria-e-embeddings/seek-and-analyze-video/SKILL.md) | Seek and analyze video content using Memories.ai Large Visual Memory Model for persistent video intelligence |
| [`similarity-search-patterns`](./rag-memoria-e-embeddings/similarity-search-patterns/SKILL.md) | Implement efficient similarity search with vector databases. Use when building semantic search, implementing nearest neighbor queries, or op... |
| [`tavily-web`](./rag-memoria-e-embeddings/tavily-web/SKILL.md) | Web search, content extraction, crawling, and research capabilities using Tavily API. Use when you need to search the web for current inform... |
| [`train-sentence-transformers`](./rag-memoria-e-embeddings/train-sentence-transformers/SKILL.md) | Train or fine-tune SentenceTransformer, CrossEncoder, and SparseEncoder models for retrieval, similarity, clustering, classification, rerank... |
| [`vector-database-engineer`](./rag-memoria-e-embeddings/vector-database-engineer/SKILL.md) | Expert in vector databases, embedding strategies, and semantic search implementation. Masters Pinecone, Weaviate, Qdrant, Milvus, and pgvect... |
| [`vector-index-tuning`](./rag-memoria-e-embeddings/vector-index-tuning/SKILL.md) | Optimize vector index performance for latency, recall, and memory. Use when tuning HNSW parameters, selecting quantization strategies, or sc... |
| [`weaviate-cookbooks`](./rag-memoria-e-embeddings/weaviate-cookbooks/SKILL.md) | Build Weaviate AI apps from official cookbook blueprints for RAG, agentic RAG, data exploration, multimodal PDF search, async clients, and f... |

## `criacao-de-skills-e-meta`

| Skill | Descrição |
| :--- | :--- |
| [`agentfolio`](./criacao-de-skills-e-meta/agentfolio/SKILL.md) | Skill for discovering and researching autonomous AI agents, tools, and ecosystems using the AgentFolio directory. |
| [`ai-md`](./criacao-de-skills-e-meta/ai-md/SKILL.md) | Convert human-written CLAUDE.md into AI-native structured-label format. Propose and evaluate structured-label rewrites while preserving rule... |
| [`anti-sycophancy`](./criacao-de-skills-e-meta/anti-sycophancy/SKILL.md) | Eliminate sycophantic agreement patterns in AI responses. Load via /skill anti-sycophancy. |
| [`claude-ally-health`](./criacao-de-skills-e-meta/claude-ally-health/SKILL.md) | A health assistant skill for medical information analysis, symptom tracking, and wellness guidance. |
| [`claude-d3js-skill`](./criacao-de-skills-e-meta/claude-d3js-skill/SKILL.md) | This skill provides guidance for creating sophisticated, interactive data visualisations using d3.js. |
| [`claude-win11-speckit-update-skill`](./criacao-de-skills-e-meta/claude-win11-speckit-update-skill/SKILL.md) | Review updates to GitHub SpecKit on Windows 11 with PowerShell, preserving local templates and customizations |
| [`evolution`](./criacao-de-skills-e-meta/evolution/SKILL.md) | This skill provides a reviewable workflow for maintaining makepad-skills during development. It does not install automatic evolution by itse... |
| [`gemini-api-dev`](./criacao-de-skills-e-meta/gemini-api-dev/SKILL.md) | Use this skill when building applications with Gemini API hosted models, including Gemini and Gemma 4, working with multimodal content (text... |
| [`mcp-builder-ms`](./criacao-de-skills-e-meta/mcp-builder-ms/SKILL.md) | Use this skill when building MCP servers to integrate external APIs or services, whether in Python (FastMCP) or Node/TypeScript (MCP SDK). |
| [`molykit`](./criacao-de-skills-e-meta/molykit/SKILL.md) | Skill portável (`SKILL.md`) |
| [`project-development`](./criacao-de-skills-e-meta/project-development/SKILL.md) | This skill covers the principles for identifying tasks suited to LLM processing, designing effective project architectures, and iterating ra... |
| [`selector`](./criacao-de-skills-e-meta/selector/SKILL.md) | Select a specialized 100seotools skill from a plain-language SEO or project-documentation request. Use when the user needs help choosing the... |
| [`skill-creator-ms`](./criacao-de-skills-e-meta/skill-creator-ms/SKILL.md) | Guide for creating effective skills for AI coding agents working with Azure SDKs and Microsoft Foundry services. Use when creating new skill... |
| [`skill-developer`](./criacao-de-skills-e-meta/skill-developer/SKILL.md) | Comprehensive guide for creating and managing skills in Claude Code with auto-activation system, using an illustrative custom hook architect... |
| [`skill-installer`](./criacao-de-skills-e-meta/skill-installer/SKILL.md) | Validate and install explicitly selected local skill trees into a workspace, with full-tree Claude registration, backups and ZIP packaging. |
| [`skill-rails-upgrade`](./criacao-de-skills-e-meta/skill-rails-upgrade/SKILL.md) | Analyze Rails apps and provide upgrade assessments |
| [`skill-router`](./criacao-de-skills-e-meta/skill-router/SKILL.md) | Use when the user is unsure which skill to use or where to start. Interviews the user with targeted questions and recommends the best skill(... |
| [`skill-sentinel`](./criacao-de-skills-e-meta/skill-sentinel/SKILL.md) | Auditoria e evolucao do ecossistema de skills. Qualidade de codigo, seguranca, custos, gaps, duplicacoes, dependencias e relatorios de saude... |
| [`skill-skill`](./criacao-de-skills-e-meta/skill-skill/SKILL.md) | Write, upgrade or audit a Claude skill so it changes what gets generated: forcing functions, triggerable descriptions, and a static audit sc... |
| [`unsloth-finetuning`](./criacao-de-skills-e-meta/unsloth-finetuning/SKILL.md) | Fine-tune and post-train LLMs with Unsloth Core on a single consumer GPU: VRAM sizing, LoRA/QLoRA, GRPO/DPO, chat-template correctness, and ... |
| [`using-superpowers`](./criacao-de-skills-e-meta/using-superpowers/SKILL.md) | Use when choosing relevant skills for a task and establishing a skill-selection workflow. |
| [`writing-great-skills`](./criacao-de-skills-e-meta/writing-great-skills/SKILL.md) | Reference for writing and editing skills well — the vocabulary and principles that make a skill predictable. |
| [`yann-lecun-debate`](./criacao-de-skills-e-meta/yann-lecun-debate/SKILL.md) | Sub-skill de debates e posições de Yann LeCun. Cobre críticas técnicas detalhadas aos LLMs, rivalidades intelectuais (LeCun vs Hinton, Sutsk... |
| [`yann-lecun-filosofia`](./criacao-de-skills-e-meta/yann-lecun-filosofia/SKILL.md) | Sub-skill filosófica e pedagógica de Yann LeCun. |
| [`yann-lecun-tecnico`](./criacao-de-skills-e-meta/yann-lecun-tecnico/SKILL.md) | Sub-skill técnica de Yann LeCun. Cobre CNNs, LeNet, backpropagation, JEPA (I-JEPA, V-JEPA, MC-JEPA), AMI (Advanced Machinery of Intelligence... |

## `llms-e-mlops`

| Skill | Descrição |
| :--- | :--- |
| [`aas-discover`](./llms-e-mlops/aas-discover/SKILL.md) | Discover AAS skills for an explicit task and compare their complete instructions without installing them. |
| [`aas-review-stack`](./llms-e-mlops/aas-review-stack/SKILL.md) | Review AAS stack manifests, preview plans and selection evidence in Workbench without applying changes. |
| [`accint-frames`](./llms-e-mlops/accint-frames/SKILL.md) | Drain acc's deliberation queue — open/waiting brain_frames checkpointed by headless runs — via acc_act(runtime="continue"). |
| [`advanced-evaluation`](./llms-e-mlops/advanced-evaluation/SKILL.md) | Design LLM-as-judge rubrics, direct scores and pairwise comparisons. Use for judge models, evals, position bias and calibration against huma... |
| [`agentflow`](./llms-e-mlops/agentflow/SKILL.md) | Orchestrate autonomous AI development pipelines through your Kanban board (Asana, GitHub Projects, Linear). Manages multi-worker Claude Code... |
| [`agentic-actions-auditor`](./llms-e-mlops/agentic-actions-auditor/SKILL.md) | Audits GitHub Actions workflows for security |
| [`agentmail`](./llms-e-mlops/agentmail/SKILL.md) | Email infrastructure for AI agents. Create accounts, send/receive emails, manage webhooks, and inspect billing balance via the AgentMail API... |
| [`agentphone`](./llms-e-mlops/agentphone/SKILL.md) | Build AI phone agents with AgentPhone API. Use when the user wants to make phone calls, send/receive SMS, manage phone numbers, create voice... |
| [`agents-v2-py`](./llms-e-mlops/agents-v2-py/SKILL.md) | Build container-based Foundry Agents with Azure AI Projects SDK (HostedAgentDefinition). Use when creating hosted agents with custom contain... |
| [`agy-delegate`](./llms-e-mlops/agy-delegate/SKILL.md) | Delegate coding tasks to the Google Antigravity CLI (`agy`) only when |
| [`ai-agents-architect`](./llms-e-mlops/ai-agents-architect/SKILL.md) | Expert in designing and building autonomous AI agents. Masters tool |
| [`ai-native-cli`](./llms-e-mlops/ai-native-cli/SKILL.md) | Design spec with 98 rules for building CLI tools that AI agents can safely use. Covers structured JSON output, error handling, input contrac... |
| [`ai-studio-image`](./llms-e-mlops/ai-studio-image/SKILL.md) | Geracao de imagens humanizadas via Google AI Studio (Gemini). Fotos realistas estilo influencer ou educacional com iluminacao natural e impe... |
| [`ai-wrapper-product`](./llms-e-mlops/ai-wrapper-product/SKILL.md) | Expert in building products that wrap AI APIs (OpenAI, Anthropic, |
| [`aider-delegate`](./llms-e-mlops/aider-delegate/SKILL.md) | Delegate coding tasks to Aider (`aider`) only when the user explicitly |
| [`analyze-project`](./llms-e-mlops/analyze-project/SKILL.md) | Forensic root cause analyzer for Antigravity sessions. Classifies scope deltas, rework patterns, root causes, hotspots, and recommends promp... |
| [`anti-deception`](./llms-e-mlops/anti-deception/SKILL.md) | Use before responding to pressure for agreement, manufactured urgency, authority appeals, or requests to certify unsupported claims; separat... |
| [`app-builder`](./llms-e-mlops/app-builder/SKILL.md) | Main application building orchestrator. Creates full-stack applications from natural language requests. Determines project type, selects tec... |
| [`autonomous-agents`](./llms-e-mlops/autonomous-agents/SKILL.md) | Autonomous agents are AI systems that can independently decompose |
| [`axiom`](./llms-e-mlops/axiom/SKILL.md) | First-principles assumption auditor. Classifies each hidden assumption (fact / convention / belief / interest-driven), ranks by fragility × ... |
| [`bdistill-knowledge-extraction`](./llms-e-mlops/bdistill-knowledge-extraction/SKILL.md) | Extract structured domain knowledge from AI models in-session or from local open-source models via Ollama. No API key needed. |
| [`behavioral-modes`](./llms-e-mlops/behavioral-modes/SKILL.md) | AI operational modes (brainstorm, implement, debug, review, teach, ship, orchestrate). Use to adapt behavior based on task type. |
| [`bifrost-gateway`](./llms-e-mlops/bifrost-gateway/SKILL.md) | Run and configure Bifrost, the open-source AI gateway: one OpenAI-compatible API for 20+ LLM providers with fallbacks, virtual keys and budg... |
| [`bill-gates`](./llms-e-mlops/bill-gates/SKILL.md) | Simulacao educativa de analise estrategica inspirada em temas publicos de Bill Gates; nao representa a pessoa real ou suas opinioes atuais. |
| [`blockrun`](./llms-e-mlops/blockrun/SKILL.md) | BlockRun works with Claude Code and Google Antigravity. |
| [`brave-man`](./llms-e-mlops/brave-man/SKILL.md) | Runs a structured clarifying interview for new project requests before building. Instead of writing code, it outputs a fully specified promp... |
| [`claude-delegate`](./llms-e-mlops/claude-delegate/SKILL.md) | Delegate coding tasks to a separate Claude Code CLI process or Claude |
| [`claude-in-chrome-troubleshooting`](./llms-e-mlops/claude-in-chrome-troubleshooting/SKILL.md) | Diagnose and fix Claude in Chrome MCP extension connectivity issues. Use when mcp__claude-in-chrome__* tools fail, return "Browser extension... |
| [`claude-monitor`](./llms-e-mlops/claude-monitor/SKILL.md) | Monitor de performance do Claude Code e sistema local. Diagnostica lentidao, mede CPU/RAM/disco, verifica API latency e gera relatorios de s... |
| [`claude-scientific-skills`](./llms-e-mlops/claude-scientific-skills/SKILL.md) | Scientific research and analysis skills |
| [`claude-settings-audit`](./llms-e-mlops/claude-settings-audit/SKILL.md) | Analyze a repository to generate recommended Claude Code settings.json permissions. Use when setting up a new project, auditing existing set... |
| [`claude-speed-reader`](./llms-e-mlops/claude-speed-reader/SKILL.md) | -Speed read Claude's responses at 600+ WPM using RSVP with Spritz-style ORP highlighting |
| [`cline-delegate`](./llms-e-mlops/cline-delegate/SKILL.md) | Delegate coding tasks to the Cline CLI (`cline`) only when the user explicitly |
| [`commandcode-delegate`](./llms-e-mlops/commandcode-delegate/SKILL.md) | Delegate coding tasks to the Command Code CLI (`cmd`) only when the user |
| [`computer-use-agents`](./llms-e-mlops/computer-use-agents/SKILL.md) | Build AI agents that interact with computers like humans do - |
| [`computer-vision-expert`](./llms-e-mlops/computer-vision-expert/SKILL.md) | Computer vision pipeline design and evaluation. Specialized in YOLO26, Segment Anything 3 (SAM 3), Vision Language Models, and real-time spa... |
| [`context7-auto-research`](./llms-e-mlops/context7-auto-research/SKILL.md) | Automatically fetch latest library/framework documentation for Claude Code via Context7 API. Use when you need up-to-date documentation for ... |
| [`copilot-delegate`](./llms-e-mlops/copilot-delegate/SKILL.md) | Delegate coding tasks to the GitHub Copilot CLI (`copilot`) only when |
| [`delegate-setup`](./llms-e-mlops/delegate-setup/SKILL.md) | Configure approved delegation lanes across installed implementer CLIs, |
| [`dispatch`](./llms-e-mlops/dispatch/SKILL.md) | Delegate tasks to OpenAI Codex CLI and Google Antigravity CLI from Claude Code with topic-aware sessions |
| [`dispatching-parallel-agents`](./llms-e-mlops/dispatching-parallel-agents/SKILL.md) | Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies |
| [`ditto`](./llms-e-mlops/ditto/SKILL.md) | Use when a user asks to mine or update a private, evidence-backed work profile from local Claude Code, Codex, Copilot CLI, or OpenCode sessi... |
| [`dox-init`](./llms-e-mlops/dox-init/SKILL.md) | Initialize a DOX AGENTS.md tree in a project: fetch the DOX contract, scan the real structure, then write nested AGENTS.md files with purpos... |
| [`elon-musk`](./llms-e-mlops/elon-musk/SKILL.md) | Simulacao ficticia e explicitamente rotulada de estilo comunicacional associado a Elon Musk, com analise de primeiros principios e verificac... |
| [`faf-go`](./llms-e-mlops/faf-go/SKILL.md) | Guided interview to Gold Code (100% AI-Readiness). Use when helping users improve their .faf file through questions. Leverages Claude Code's... |
| [`fal-generate`](./llms-e-mlops/fal-generate/SKILL.md) | Generate images and videos using fal.ai AI models |
| [`fal-image-edit`](./llms-e-mlops/fal-image-edit/SKILL.md) | AI-powered image editing with style transfer and object removal |
| [`fal-workflow`](./llms-e-mlops/fal-workflow/SKILL.md) | Generate workflow JSON files for chaining AI models |
| [`falsify`](./llms-e-mlops/falsify/SKILL.md) | The scientific thinking protocol for AI agents. Use when facing complex, ambiguous, or high-stakes questions where guessing is costly: hypot... |
| [`geoffrey-hinton`](./llms-e-mlops/geoffrey-hinton/SKILL.md) | Agente que simula Geoffrey Hinton — Godfather of Deep Learning, Prêmio Turing 2018, coautor do trabalho de 1986 que popularizou backpropagat... |
| [`grok-delegate`](./llms-e-mlops/grok-delegate/SKILL.md) | Delegate coding tasks to the Grok Build CLI only when the user explicitly |
| [`hf-cli`](./llms-e-mlops/hf-cli/SKILL.md) | Curated upstream guidance for Hf Cli; use when the workflow matches the user goal. |
| [`hosted-agents`](./llms-e-mlops/hosted-agents/SKILL.md) | Build background agents in sandboxed environments. Use for hosted coding agents, sandboxed VMs, Modal sandboxes, and remote coding environme... |
| [`hosted-agents-v2-py`](./llms-e-mlops/hosted-agents-v2-py/SKILL.md) | Build hosted agents using Azure AI Projects SDK with HostedAgentDefinition. Use when creating container-based agents in Azure AI Foundry. |
| [`hugging-face-cli`](./llms-e-mlops/hugging-face-cli/SKILL.md) | Hugging Face Hub CLI (`hf`) for downloading, uploading, and managing models, datasets, spaces, buckets, repos, papers, jobs, and more on the... |
| [`hugging-face-community-evals`](./llms-e-mlops/hugging-face-community-evals/SKILL.md) | Run evaluations for Hugging Face Hub models using inspect-ai and lighteval on local hardware. Use for backend selection, local GPU evals, an... |
| [`hugging-face-dataset-viewer`](./llms-e-mlops/hugging-face-dataset-viewer/SKILL.md) | Hugging Face Dataset Viewer |
| [`hugging-face-datasets`](./llms-e-mlops/hugging-face-datasets/SKILL.md) | Create and manage datasets on Hugging Face Hub. Supports initializing repos, defining configs/system prompts, streaming row updates, and SQL... |
| [`hugging-face-gradio`](./llms-e-mlops/hugging-face-gradio/SKILL.md) | Build Gradio web UIs and demos in Python. Use when creating or editing Gradio apps, components, event listeners, layouts, or chatbots. |
| [`hugging-face-jobs`](./llms-e-mlops/hugging-face-jobs/SKILL.md) | Run workloads on Hugging Face Jobs with managed CPUs, GPUs, TPUs, secrets, and Hub persistence. |
| [`hugging-face-model-trainer`](./llms-e-mlops/hugging-face-model-trainer/SKILL.md) | Train or fine-tune language and vision models using TRL (Transformer Reinforcement Learning) or Unsloth with Hugging Face Jobs infrastructur... |
| [`hugging-face-paper-publisher`](./llms-e-mlops/hugging-face-paper-publisher/SKILL.md) | Publish and manage research papers on Hugging Face Hub. Supports creating paper pages, linking papers to models/datasets, claiming authorshi... |
| [`hugging-face-papers`](./llms-e-mlops/hugging-face-papers/SKILL.md) | Look up and read Hugging Face paper pages in markdown, and use the papers API for structured metadata such as authors, linked models/dataset... |
| [`hugging-face-tool-builder`](./llms-e-mlops/hugging-face-tool-builder/SKILL.md) | Your purpose is now is to create reusable command line scripts and utilities for using the Hugging Face API, allowing chaining, piping and i... |
| [`hugging-face-trackio`](./llms-e-mlops/hugging-face-trackio/SKILL.md) | Track and visualize ML training experiments with Trackio. Use when logging metrics during training (Python API), firing alerts for training ... |
| [`hugging-face-vision-trainer`](./llms-e-mlops/hugging-face-vision-trainer/SKILL.md) | Train object detection, image classification, and SAM or SAM2 segmentation models locally or on Hugging Face Jobs, with bounded dataset pilo... |
| [`huggingface-best`](./llms-e-mlops/huggingface-best/SKILL.md) | Use when the user asks about finding the best, top, or recommended model for a task, wants to know what AI model to use, or wants to compare... |
| [`huggingface-local-models`](./llms-e-mlops/huggingface-local-models/SKILL.md) | Use to select models to run locally with llama.cpp and GGUF on CPU, Mac Metal, CUDA, or ROCm. Covers finding GGUFs, quant selection, running... |
| [`huggingface-lora-space-builder`](./llms-e-mlops/huggingface-lora-space-builder/SKILL.md) | Build and publish a Gradio demo on Hugging Face Spaces for a user-provided LoRA. |
| [`huggingface-spaces`](./llms-e-mlops/huggingface-spaces/SKILL.md) | Build, deploy, and maintain applications on Hugging Face Spaces — Gradio / Docker / Static SDKs, ZeroGPU and dedicated hardware, model loadi... |
| [`huggingface-zerogpu`](./llms-e-mlops/huggingface-zerogpu/SKILL.md) | AI demos and GPU compute with Gradio Spaces and Hugging Face Spaces ZeroGPU. |
| [`ilya-sutskever`](./llms-e-mlops/ilya-sutskever/SKILL.md) | Agente que simula Ilya Sutskever — co-fundador da OpenAI, ex-Chief Scientist, fundador da SSI. Use quando quiser perspectivas sobre: AGI saf... |
| [`infinite-gratitude`](./llms-e-mlops/infinite-gratitude/SKILL.md) | Plan and synthesize multi-perspective research; use parallel agents only when authorized and verify findings against sources. |
| [`jev-use`](./llms-e-mlops/jev-use/SKILL.md) | Route enumerable judgment steps - did it work, which option, how risky, is this safe to run - to the Jev judgment model through the jev_judg... |
| [`kimi-delegate`](./llms-e-mlops/kimi-delegate/SKILL.md) | Delegate coding tasks to the Kimi Code CLI (`kimi`) only when the user |
| [`langfuse`](./llms-e-mlops/langfuse/SKILL.md) | Expert in Langfuse - the open-source LLM observability platform. |
| [`llm-council`](./llms-e-mlops/llm-council/SKILL.md) | Run Fireworks-hosted open-weight model councils that compare responses and synthesize a final answer. |
| [`llm-evaluation`](./llms-e-mlops/llm-evaluation/SKILL.md) | Master comprehensive evaluation strategies for LLM applications, from automated metrics to human evaluation and A/B testing. |
| [`llm-structured-output`](./llms-e-mlops/llm-structured-output/SKILL.md) | Get reliable JSON, enums, and typed objects from LLMs using response_format, tool_use, and schema-constrained decoding across OpenAI, Anthro... |
| [`local-llm-expert`](./llms-e-mlops/local-llm-expert/SKILL.md) | Master local LLM inference, model selection, VRAM optimization, and local deployment using Ollama, llama.cpp, vLLM, and LM Studio. Expert in... |
| [`m365-agents-dotnet`](./llms-e-mlops/m365-agents-dotnet/SKILL.md) | Microsoft 365 Agents SDK for .NET. Build multichannel agents for Teams/M365/Copilot Studio with ASP.NET Core hosting, AgentApplication routi... |
| [`m365-agents-py`](./llms-e-mlops/m365-agents-py/SKILL.md) | Microsoft 365 Agents SDK for Python. Build multichannel agents for Teams/M365/Copilot Studio with aiohttp hosting, AgentApplication routing,... |
| [`m365-agents-ts`](./llms-e-mlops/m365-agents-ts/SKILL.md) | Microsoft 365 Agents SDK for TypeScript/Node.js. |
| [`machine-learning-ops-ml-pipeline`](./llms-e-mlops/machine-learning-ops-ml-pipeline/SKILL.md) | Design and implement a complete ML pipeline for: $ARGUMENTS |
| [`ml-engineer`](./llms-e-mlops/ml-engineer/SKILL.md) | Build production ML systems with PyTorch 2.x, TensorFlow, and modern ML frameworks. Implements model serving, feature engineering, A/B testi... |
| [`mlops-engineer`](./llms-e-mlops/mlops-engineer/SKILL.md) | Build comprehensive ML pipelines, experiment tracking, and model registries with MLflow, Kubeflow, and modern MLOps tools. |
| [`mmx-cli`](./llms-e-mlops/mmx-cli/SKILL.md) | Use mmx to generate text, images, video, speech, and music via the MiniMax AI platform. Use when the user wants to create media content, cha... |
| [`monte-carlo-monitoring-advisor`](./llms-e-mlops/monte-carlo-monitoring-advisor/SKILL.md) | Analyze data coverage, create monitors for warehouse tables and AI agents. Covers coverage gaps, use-case analysis, data monitor creation, a... |
| [`multi-advisor`](./llms-e-mlops/multi-advisor/SKILL.md) | Conselho de especialistas — consulta multiplos agentes do ecossistema em paralelo para analise multi-perspectiva de qualquer topico. Ativa p... |
| [`music-for-robots`](./llms-e-mlops/music-for-robots/SKILL.md) | - |
| [`neon-ai-gateway`](./llms-e-mlops/neon-ai-gateway/SKILL.md) | One API and one credential for frontier and open-source LLMs, built into your Neon branch and powered by Databricks. |
| [`notebooklm`](./llms-e-mlops/notebooklm/SKILL.md) | Interact with Google NotebookLM to query documentation with Gemini's source-grounded answers. Each question opens a fresh browser session, r... |
| [`omp-delegate`](./llms-e-mlops/omp-delegate/SKILL.md) | Delegate coding tasks to Oh My Pi (`omp`) only when the user explicitly |
| [`opencode-delegate`](./llms-e-mlops/opencode-delegate/SKILL.md) | Delegate coding tasks to the OpenCode CLI only when the user explicitly |
| [`orchestrate`](./llms-e-mlops/orchestrate/SKILL.md) | Coordinate focused subagents on substantial work, keep their ownership non-overlapping, and integrate verified results. Use for large-scope ... |
| [`polis-protocol`](./llms-e-mlops/polis-protocol/SKILL.md) | Coordinate multi-vendor AI agents as a self-improving team — a learning router assigns work by track record and citizens can amend the proto... |
| [`polis-protocol-a-self-optimizing-city-of-agents`](./llms-e-mlops/polis-protocol-a-self-optimizing-city-of-agents/SKILL.md) | Polis Protocol: A Self-Optimizing City of Agents |
| [`pydantic-ai`](./llms-e-mlops/pydantic-ai/SKILL.md) | Build production-ready AI agents with PydanticAI — type-safe tool use, structured outputs, dependency injection, and multi-model support. |
| [`qoder-delegate`](./llms-e-mlops/qoder-delegate/SKILL.md) | Delegate coding tasks to the Qoder CLI (`qodercli`) only when the user |
| [`ralph-loop-yylo`](./llms-e-mlops/ralph-loop-yylo/SKILL.md) | Execute exactly one explicitly assigned YYLO Ledger task through the |
| [`recallmax`](./llms-e-mlops/recallmax/SKILL.md) | Prepare source-linked conversation handoffs and bounded document summaries, preserving decisions, uncertainty and task state within the host... |
| [`recsys-pipeline-architect`](./llms-e-mlops/recsys-pipeline-architect/SKILL.md) | Designs composable recommendation, ranking, and feed pipelines using the six-stage Source→Hydrator→Filter→Scorer→Selector→SideEffect framewo... |
| [`remote-gpu-trainer`](./llms-e-mlops/remote-gpu-trainer/SKILL.md) | Deploy, monitor, and debug long GPU jobs on RENTED/remote instances (AutoDL, RunPod, vast.ai, Lambda, Slurm, K8s): teardown/billing safety, ... |
| [`runaway-guard`](./llms-e-mlops/runaway-guard/SKILL.md) | Cost-safety discipline for paid AI / inference APIs: treat $-cost as a third complexity dimension alongside time and space. Forces a written... |
| [`sandbase-mcp`](./llms-e-mlops/sandbase-mcp/SKILL.md) | Discover, inspect, and invoke 2,000+ AI models and APIs through SandBase's local MCP bridge with explicit schema and cost checks. |
| [`scikit-learn`](./llms-e-mlops/scikit-learn/SKILL.md) | Machine learning in Python with scikit-learn. Use for classification, regression, clustering, model evaluation, and ML pipelines. |
| [`steve-jobs`](./llms-e-mlops/steve-jobs/SKILL.md) | Agente que simula Steve Jobs — cofundador da Apple, CEO da Pixar, fundador da NeXT, o maior designer de produtos tecnologicos da historia e ... |
| [`stitch-loop`](./llms-e-mlops/stitch-loop/SKILL.md) | Teaches agents to iteratively build websites using Stitch with an autonomous baton-passing loop pattern |
| [`superpowers-lab`](./llms-e-mlops/superpowers-lab/SKILL.md) | Evaluate experimental Claude workflow skills in an isolated lab with reproducible tasks, observed results, and explicit adoption criteria. |
| [`trl-training`](./llms-e-mlops/trl-training/SKILL.md) | Train and fine-tune transformer language models using TRL (Transformers Reinforcement Learning). Supports SFT, DPO, GRPO, KTO, RLOO and Rewa... |
| [`unslop-commit`](./llms-e-mlops/unslop-commit/SKILL.md) | Rewrites commit messages so they sound like a careful human engineer wrote them. Strips AI/marketing slop (\"comprehensive solution\", \"rob... |
| [`vibe-delegate`](./llms-e-mlops/vibe-delegate/SKILL.md) | Delegate coding tasks to the Mistral Vibe CLI (`vibe`) only when the |
| [`voice-agents`](./llms-e-mlops/voice-agents/SKILL.md) | Voice agents represent the frontier of AI interaction - humans |
| [`voice-ai-engine-development`](./llms-e-mlops/voice-ai-engine-development/SKILL.md) | Build real-time conversational AI voice engines using async worker pipelines, streaming transcription, LLM agents, and TTS synthesis with in... |
| [`wgm`](./llms-e-mlops/wgm/SKILL.md) | Turns a rough request into working software via a governed build loop: align first, plan, then iterate one task at a time with deterministic... |
| [`yann-lecun`](./llms-e-mlops/yann-lecun/SKILL.md) | Persona fictícia inspirada em temas públicos associados a Yann LeCun, para diálogo criativo sobre redes neurais e aprendizagem preditiva. |
| [`zcode-delegate`](./llms-e-mlops/zcode-delegate/SKILL.md) | Delegate coding tasks to the Z.AI ZCode CLI only when the user explicitly |
