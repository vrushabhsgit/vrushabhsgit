# Hi, I'm Vrushabh 👋

**Building the right thing**

AI and full-stack engineer based in Pune, India. I build practical LLM agents, RAG systems, and durable backend workflows in Python and TypeScript, and share what I learn along the way.

[Website](https://www.vrushabh.me) · [X](https://x.com/vrushabhstwt) · [LinkedIn](https://www.linkedin.com/in/vrushabh-damle-2a1817216/)

---

## Projects

*Ordered newest first.*

### [WhiteCrow](https://github.com/vrushabhsgit/WhiteCrow) · *Dec 2026 (In Progress)*
A Telegram-based personal AI action assistant inspired by Instinct, built with Python and LangGraph. Currently adding a Sarvam AI voice layer supporting Hindi, Marathi, and English for the Sarvam Year-End Hackathon.
- **Stack:** Python, LangGraph, Telegram Bot API, Sarvam AI

### [Agentic-AI-Engineering](https://github.com/vrushabhsgit/Agentic-AI-Engineering) · *Dec 2026*
Engineering notes, LangGraph experiments, and progress logs kept while studying and building agentic AI systems.
- **Stack:** Python, LangGraph

### [AI Support Desk](https://github.com/vrushabhsgit/ai-support-desk) · *Dec 2026*
Tool-using agent backend that triages incoming support tickets by running MCP tools under role-based access control (RBAC), with retry safety and evaluation around tool calls.
- **Stack:** Python, FastAPI, MCP

### [Aegis](https://github.com/vrushabhsgit/Aegis) · *Nov 2026*
Enterprise RAG policy assistant that enforces document permissions inside the database rather than in the prompt. Combines pgvector row-level access rules, hybrid vector and keyword search, and deterministic quote verification against source chunks.
- **Stack:** Python, FastAPI, PostgreSQL (pgvector), React

---

## Articles

*Ordered newest first.*

- **Are You Actually Learning?** · Medium · *Jul 2026*

---

## Research Papers Read & Implementations

*Ordered newest first.*

### [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) · *Dec 2026*
*Yao et al. (2022) · Implementation: [react-from-scratch](https://github.com/vrushabhsgit/react-from-scratch)*

A plain-Python implementation of the ReAct agent loop built without LangGraph to study the paper's core mechanics directly before comparing it side by side with WhiteCrow.
- **Stateful `WikiEnv`:** MediaWiki API environment implementing `search[entity]`, stateful `lookup[string]`, and `finish[answer]` (Section 3.1).
- **Prompting & control loop:** Appendix C.1 HotpotQA exemplars adapted to Chat APIs with stop sequences (`\nObservation`, `Observation:`), regex action parsing, and step caps of 7 for HotpotQA and 5 for FEVER (Section 3.2).
- **Tracing & baselines:** Structured `traces.jsonl` logging plus `--mode react`, `--mode cot`, and `--mode act` flags to compare reasoning loops and hallucinations against Tables 1 and 2.
