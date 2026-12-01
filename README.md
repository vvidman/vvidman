# Viktor Vidman

**Software Architect & Tech Lead · .NET / C# · Governed AI-Assisted Software Development**

Software architect since 2017 and tech lead, working with .NET and C# in a regulated software environment. My main area of interest is governed AI-assisted software development: how a development organisation can adopt AI coding assistants and agents in a controlled way. Alongside this I follow AI platform and LLMOps topics, mainly observability.

The repositories below are my own projects, where I test these ideas in practice.

> *"The human orchestrates, the AI executes."*

---

## Focus

- **Governed AI-assisted development** – model tiering and approval for coding assistants, human revision gates, explicit boundaries between human decisions and AI execution
- **Context engineering** – layered knowledge bases that give AI assistants the right context for the task
- **AI observability** – structured tracing of LLM calls, retrieval steps and agent actions
- **RAG and local inference in .NET** – retrieval pipelines, vector stores, local models via LlamaSharp

---

## Projects

### [AiObservability](https://github.com/vvidman/AiObservability)
Lightweight cross-project observability library for .NET 10 AI pipelines.
Span/trace model with a pluggable `ITraceStore` (in-memory, JSON, PostgreSQL); storage is selected only in the composition root. Decisions documented as ADRs.
`C# · .NET 10 · PostgreSQL · Npgsql · Docker`

### [InferRouter](https://github.com/vvidman/InferRouter)
Self-hosted, provider-agnostic LLM inference proxy exposing a single OpenAI-compatible endpoint.
Routes requests through a configurable fallback chain of cloud providers, with a local model as the final fallback. Config-driven error normalisation per provider, proactive rate-limit tracking.
`C# · .NET 10 · ASP.NET Core · LlamaSharp / Ollama`

### [SourceRAG](https://github.com/vvidman/SourceRAG)
Chat-based semantic search over source repositories that uses the VCS itself as the proof store.
Qdrant holds only vectors and source coordinates (revision, file, line range); chunk text is reconstructed from Git or SVN at query time. Blazor UI and an MCP host for AI agents.
`C# · .NET · Qdrant · MediatR · Blazor · MCP`

### [RagLab](https://github.com/vvidman/RagLab)
Hand-built Retrieval-Augmented Generation pipeline in .NET, documented step by step.
Document loading, chunking, embeddings, dual vector store and observability, each component explicit.
`C# · .NET 10 · LlamaSharp · Claude API · Clean Architecture · Vertical Slice`

### [Scaffold Protocol](https://github.com/vvidman/Dev_Scaffold)
Human-in-the-loop AI pipeline with explicit orchestration and revision gates.
Thin CLI client talking to a local service host over named pipes with Protobuf-defined commands and events.
`C# · .NET 10 · Named Pipes · Protobuf · CLI`

### [ChaosForge](https://github.com/vvidman/ChaosForge)
Multi-agent Scrum simulator: autonomous agents in structured roles, with human revision gates.
`C# · .NET 10`

---

## Workflow templates

Public templates for structuring human + AI collaboration in a repository.

### [AI Workflow Template – Claude Code](https://github.com/vvidman/claude-code-workflow-template)
Pairs a reasoning model (planning, specs, ADRs) with Claude Code (implementation, review, progress tracking).
Slash commands `/new-feature`, `/review-ready`, `/review-fix`. Specs and decisions are written by the human; Claude Code never runs git commands, so the human keeps the commit boundary.

### [AI Workflow Template – Codex CLI](https://github.com/vvidman/codex-workflow-template)
The same workflow ported to OpenAI Codex CLI (`AGENTS.md`, skills `$new-feature`, `$review-ready`, `$review-fix`). Not yet tested in production.

### [Contributor Knowledge Base](https://github.com/vvidman/contributor-knowledge-base-templates)
Tool-agnostic, three-tier context structure for human contributors and AI coding assistants:
root instruction file (always loaded) → category manifests → specific knowledge files (loaded only when needed).
Entry points for `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, `.windsurfrules` and `copilot-instructions.md`.

---

## Writing

On [vvidman.github.io](https://vvidman.github.io):

- **Governing AI Coding Assistants** – model tiers, choosing models without an eval lab, keeping a model register ([part 1](https://vvidman.github.io/posts/governing-ai-assistants-01-model-tiers.html))
- **SourceRAG** – making a 2M-line legacy codebase queryable by AI ([part 1](https://vvidman.github.io/posts/sourcerag-00.html))
- **InferRouter** – one endpoint, any provider ([part 1](https://vvidman.github.io/posts/inferrouter-01.html))
- **Scaffold Protocol** – [The AI executes. You decide.](https://vvidman.github.io/posts/scaffold-protocol-the-ai-executes-you-decide.html)
- **RagLab** – [building a RAG pipeline from scratch](https://vvidman.github.io/posts/raglab-01.html)

On LinkedIn, from a parallel interest in quantum computing:
[Diving into Quantum Computing](https://www.linkedin.com/pulse/diving-quantum-computing-viktor-vidman-palmf/) · [A roadmap to reach Quantum Developer level](https://www.linkedin.com/pulse/roadmap-reach-quantum-developer-level-viktor-vidman-2z50f/)

---

## Stack

**Core:** C# / .NET 10 · ASP.NET Core · Blazor · PostgreSQL · Docker · C++
**AI & LLM:** Claude API · OpenAI-compatible APIs (Groq, Gemini) · LlamaSharp · Ollama · Qdrant · MCP · GitHub Copilot
**Patterns used in my own projects:** Clean Architecture · Vertical Slice · CQRS · DDD · event-driven design · microservices · human-in-the-loop pipelines

---

## Selected certifications

- AI in C# using the Microsoft Agent Framework – Udemy, 2026
- AI Guardrails & Cybersecurity – AI Agents, Red Teaming – Udemy, 2026
- Claude Code: Beginner to Pro – Udemy, 2026
- GitHub Copilot learning path – Microsoft Learn, 2026 (9 badges)

Full list on [LinkedIn](https://www.linkedin.com/in/viktor-vidman/).

---

## Currently exploring

- Governance patterns for AI coding assistants in regulated environments
- RAG and local LLM inference in .NET
- Quantum computing – a parallel interest, on the back burner for now

---

## Connect

[LinkedIn](https://www.linkedin.com/in/viktor-vidman/) · [Blog](https://vvidman.github.io)
