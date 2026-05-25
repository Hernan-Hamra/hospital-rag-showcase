# Hospital RAG Assistant

**Conversational AI assistant for hospital administrative staff. RAG + LLM + multi-scenario architecture for patient enrollment and health insurance procedures.**

Built for a pediatric hospital group in Argentina. Three progressive scenarios — from pure retrieval to agentic workflow — to handle the full spectrum of admin queries.

---

## 🤖 Live demo · Scenario 2

**👉 [t.me/aicontrol_hospital_bot](https://t.me/aicontrol_hospital_bot)**

The Scenario 2 module is live as a Telegram bot. Try it:

```
ambulatorio ensalud
guardia asi
coseguros iosfa
```

Insurance providers: ENSALUD, ASI, IOSFA. The bot understands natural-language synonyms used by admin staff (`turno`, `urgencia`, `cama`, etc.).

Supervisor commands with PIN-protected governance: temporarily block an insurance provider in real time when there's a payment issue, suspended agreement, or capacity limit.

---

## Problem

Hospital administrative staff (front desk, billing, insurance) face:

- **Constant lookup burden**: they answer the same questions about insurance procedures, required documents, and enrollment flows dozens of times a day.
- **Fragmented knowledge**: procedures are scattered across PDFs, Word docs, internal wikis, and tribal knowledge.
- **High onboarding cost**: new staff take weeks to learn the insurance-specific edge cases.
- **Errors cost patients**: missing a required document means a denied claim and a patient that has to come back another day.

A pure FAQ chatbot isn't enough — some queries need SQL lookups into the hospital's systems, others need multi-step reasoning.

## Solution

A conversational assistant with **three progressive scenarios**, each tuned to a different kind of query:

| Scenario | Mode | RAG | LLM | Memory | Use case |
|---|---|---|---|---|---|
| **Scenario 1** | Consultation | ChromaDB | Groq (cloud) | No | "What documents are needed for X insurance?" |
| **Scenario 2** | Telegram Bot | No | No | No | Conversational admission queries + PIN-protected supervisor governance ([live demo](https://t.me/aicontrol_hospital_bot)) |
| **Scenario 3** | Agent | ChromaDB | Groq (cloud) | Yes | Multi-turn flows: enrollment walkthroughs, exception handling |

The user doesn't pick the scenario — the system routes automatically based on the query type.

## Architecture

```
┌─────────────────────────────────────────┐
│         User Query (Spanish)            │
└──────────────────┬──────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────┐
│         Intent Classifier               │
│   Consulta · SQL · Agentic flow?        │
└────────┬─────────┬─────────┬────────────┘
         │         │         │
         ▼         ▼         ▼
    ┌────────┐ ┌──────┐ ┌────────────────┐
    │ RAG    │ │ SQL  │ │ Agent + RAG +  │
    │ Groq   │ │ Bot  │ │ Memory + Groq  │
    │Chroma  │ │      │ │ Chroma         │
    └───┬────┘ └──┬───┘ └───────┬────────┘
        │         │             │
        └─────────┼─────────────┘
                  ▼
           Response to user
```

## Stack

**Language** · Python
**LLM** · Groq (cloud, low-latency Llama inference)
**Vector DB** · ChromaDB (local embeddings)
**Testing** · pytest
**Documentation** · `CLAUDE.md` for agent context + scenario-specific READMEs

## Key technical decisions

1. **Three scenarios, not one monolithic agent.** A pure agent for every query is overkill and expensive. Simple consultations hit Scenario 1 (cheap RAG). Structured lookups hit Scenario 2 (pure SQL, no LLM needed). Only complex flows hit Scenario 3 (full agentic).

2. **Groq for LLM inference.** Chose Groq over OpenAI/Anthropic for **latency** — admin staff need sub-second responses to trust the tool. Groq's hardware delivers ~10× faster inference than comparable cloud LLMs.

3. **ChromaDB for RAG.** Local vector DB, no external dependencies, runs on the hospital's own server. Regulatory-friendly (no patient data leaving the premises).

4. **Scenario separation at the code level, not prompt level.** Each scenario is its own Python module with its own dependencies and tests. Easier to reason about, debug, and hand off.

5. **Spanish-first.** All prompts, embeddings, and testing done in Spanish (Argentine dialect). Generic English-first RAG systems underperform on this domain.

## Results

- **Scenario 2 deployed live** on DigitalOcean (Docker, SQLite, polling). Available 24/7 for evaluation at [t.me/aicontrol_hospital_bot](https://t.me/aicontrol_hospital_bot).
- **Three working scenarios** built and testable.
- **`pytest.ini`** configured — full test suite for each scenario.
- **Modular architecture**: scenarios can be added, swapped, or deprecated independently.
- **Minimal LLM cost** per query (Groq pricing + local Chroma = near-zero marginal cost).

---

## Try Scenario 2 yourself

Open Telegram and search for **@aicontrol_hospital_bot** or click [here](https://t.me/aicontrol_hospital_bot). Send `/start` to see the welcome screen, then try any of the examples above.

---

## Source code

Private repository by hospital confidentiality agreement. The hospital's administrative and patient data schemas are proprietary.
Architecture walkthrough, RAG pipeline details, and evaluation results **available on request** for serious technical evaluations.

## Contact

hamrahernan@gmail.com · [LinkedIn](https://www.linkedin.com/in/hernan-hamra)
