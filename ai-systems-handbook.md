# AI Systems Handbook

**Owner**: Shubham
**Started**: 2026-07-31
**Status**: skeleton written, layers not yet filled
**Audience**: me. Nobody else. Not in git, not in a PR, not written for an audience.

A working reference for designing and reviewing AI features — not a course I finish and shelve.

---

## 1. What this is and how to use it

Three jobs:

1. **Teach me the layers of a production RAG / agentic system** — conceptually, not by building one. The goal is fluency, not implementation ability: walk into a design review, follow the conversation without decoding jargon, and ask the question that finds the hole.
2. **Map every layer onto Koraa's actual stack** — where it already exists (currahee / foxhole / overlord), where it's stubbed, and which open question in our own roadmap it settles.
3. **Keep my own questions and their answers**, verbatim, so that in three months I re-read what confused me rather than re-deriving it.

**The rhythm**: Claude explains one layer in chat → I push back and ask whatever's unclear → Claude answers → then that layer's section gets written into §9, with my actual questions at the end of it. The explaining happens live; this file is the residue.

**Reading order**: §2 (the two diagrams) first, then Layers 1–6 in sequence — they're a genuine chain. Layers 7–12 hang off the agent loop as parallel concerns and can be taken in any order.

**Deliberately not in scope**: running anything. No Docker, no Ollama, no OpenSearch, no API keys. If a layer makes me want to actually try it, that's a separate decision made later.

**How to revise**: §3 is twelve sentences. If all twelve land, the layer sections are working. If one feels hollow, re-read that layer's "where it still breaks" and "common misconceptions".

---

## 2. The complete AI system

Two diagrams, because the read path and the write path have different shapes and different failure modes. Every layer in §4 is marked on one of them. **If a new concept can't be placed on one of these two pictures, I don't understand it yet.**

### 2a. The read path — a question becomes a grounded answer

```
        USER: "what's our effective UPI fee with Razorpay?"
                                 │
                                 ▼
   ┌────────────────────────────────────────────────────────────────┐
   │  overlord — SURFACES                                           │
   │  chat · SSE streaming · citation cards · tool-approval UI      │
   └────────────────────────────────┬───────────────────────────────┘
                                    ▼
   ══════════ TENANT-SCOPING CHOKE-POINT ══════════════════  ◀── L11
              every call passes through here, or it's a leak
                                    ▼
   ┌────────────────────────────────────────────────────────────────┐
   │  currahee — THE AGENT LOOP                              ◀─ L7  │
   │  bounded rounds · circuit breakers · document grading          │
   │  ToolRegistry: ~67 tools, tiers t1–t4                          │
   │                                                                │
   │            t3/t4 ──▶ APPROVALS ──▶ human says yes              │
   └───┬──────────────┬──────────────┬──────────────────┬───────────┘
       │              │              │                  │
       ▼              ▼              ▼                  ▼
  ┌─────────┐  ┌────────────┐  ┌──────────┐   ┌──────────────────┐
  │ STEERING│  │  SEARCH    │  │ REGISTRY │   │  TEXT-TO-SQL     │
  │         │  │            │  │          │   │                  │
  │ carried,│  │ BM25       │  │ exact    │   │ schema grounding │
  │ never   │  │  + vector  │  │ lookup   │   │ dialect fix      │
  │ searched│  │  + RRF     │  │ by key   │   │ AST validation   │
  │         │  │  + rerank  │  │          │   │ read-only ident. │
  │   L5    │  │    L5      │  │   L5     │   │ pre-exec cost cap│
  │         │  │            │  │          │   │        L8        │
  └─────────┘  └─────┬──────┘  └────┬─────┘   └────────┬─────────┘
                     ▼              ▼                  ▼
              ┌────────────┐  ┌──────────┐      ┌────────────┐
              │  pgvector  │  │ registry │      │   Athena   │
              │    L4      │  │  tables  │      │  lakehouse │
              └─────┬──────┘  └────┬─────┘      └─────┬──────┘
                    │              │                  │
                    └──────────────┼──────────────────┘
                                   ▼
   ┌────────────────────────────────────────────────────────────────┐
   │  PROMPT ASSEMBLY  +  THE GROUNDING CONTRACT             ◀─ L6  │
   │  retrieved context · citations w/ tier + effective date ·      │
   │  uncited claims labelled "general knowledge"                   │
   └────────────────────────────────┬───────────────────────────────┘
                                    ▼
   ┌────────────────────────────────────────────────────────────────┐
   │  foxhole — LLM GATEWAY                                  ◀─ L1  │
   │  Anthropic · OpenAI · Gemini behind one abstraction            │
   │  per-tenant budgets · BYOK · circuit breakers · fallback       │
   └────────────────────────────────┬───────────────────────────────┘
                                    ▼
                       ANSWER  +  CITATIONS

   ┌ ─ ─ ─ ─ ─ observed across the whole path ─ ─ ─ ─ ─ ─ ─  L10 ─ ┐
     tracing & spans · cost + latency attribution · cache · feedback
   └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘
```

Three things to read off this picture:

- **Retrieval is not one box.** Four different mechanisms sit side by side, and choosing among them is the actual skill (L5). Steering is carried, not searched. Registries are looked up by key, never by similarity, because their values get *computed with*. Only articles and memories go through the vector store.
- **Text-to-SQL is a retrieval mode**, sitting in the same row as the others — it just retrieves from the lakehouse instead of a document index. Neither course teaches it. It's our lead feature.
- **The choke-point is a single line** because it has to be. Every arrow crossing it is a place a tenant boundary can fail.

### 2b. The write path — how knowledge gets in

```
   SOURCES
   contracts · rate-card PDFs · engagement docs · vendor T&C · chat corrections
                                 │
                                 ▼
   ┌────────────────────────────────────────────────────────────────┐
   │  PARSE / OCR — foxhole document pipeline                ◀─ L12 │
   └────────────────────────────────┬───────────────────────────────┘
                                    ▼
   ┌────────────────────────────────────────────────────────────────┐
   │  EXTRACT ENTRIES — LLM-assisted, human-published         ◀─ L3 │
   │  the unit of truth: a rule, a rate, a mapping, a playbook      │
   │  versioned independently of whatever PDF it arrived in         │
   └──────────┬──────────────────────────────────┬──────────────────┘
              │                                  │
      articles & memories                   registry rows
              ▼                                  ▼
      ┌───────────────┐                 ┌──────────────────────┐
      │  CHUNK   L3   │                 │  structured JSONB    │
      │  section-based│                 │                      │
      │  + overlap    │                 │  NOT chunked         │
      └───────┬───────┘                 │  NOT embedded        │
              ▼                         │  queried by key      │
      ┌───────────────┐                 └──────────┬───────────┘
      │  EMBED   L2   │                            │
      │               │                            │ mirrors into
      │  MiniLM local?│                            ▼
      │  or gateway-  │                 ┌──────────────────────┐
      │  served?      │                 │  lakehouse reference │
      │  ◀ OPEN Q     │                 │  datasets — the same │
      └───────┬───────┘                 │  rate card the SQL   │
              ▼                         │  joins against       │
      ┌───────────────┐                 └──────────────────────┘
      │ pgvector  L4  │
      │ tenant_id on  │                  one source of truth for
      │ EVERY row     │                  humans, agents, and SQL
      └───────────────┘

   ┌ ─ lifecycle ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─  L12 ─ ┐
     draft → in review → published → superseded / expired
     only published entries ground answers · version history kept
   └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘

   ⚠  PROMPT INJECTION ENTERS HERE — in the source text itself   L11
      a rate-card PDF containing instructions the agent later obeys
```

Two things to read off this one:

- **The registry branch bypasses embedding entirely.** That's the visual form of our PRD's argument: some knowledge is for *reading* and some is for *computing with*, and you must not blur them. A rate you're going to multiply by must be fetched exactly.
- **Chunk ≠ entry.** Chunks are a retrieval index *over sources*. Entries are the knowledge. The March PRD conflated them; the current one doesn't.

### 2c. What wraps both

**Evaluation (L9)** isn't a box in either diagram — it's the harness around them. It runs the read path against a fixed benchmark set and scores the answers; drift detection watches whether reality still agrees with what the write path published. Every other layer can look healthy while the system quietly gets worse. L9 is how you find out.

---

## 3. Mental models — the twelve-sentence version

The whole handbook, compressed. If these all land, it's working.

| L | Layer | One sentence |
|---|---|---|
| 1 | Stateless model | The model is a pure function with amnesia — everything it knows about your business must arrive in the prompt, every single time. |
| 2 | Embeddings | Embeddings don't store knowledge, they store positions in meaning-space. |
| 3 | Chunking | Chunking decides what can be remembered together. |
| 4 | Vector stores | A vector database is a search engine for meaning — and its metadata filter is a security boundary, not a convenience. |
| 5 | Retrieval | Similarity is a guess; keys are facts. Know which one your question deserves. |
| 6 | Grounding | The model can't tell which of its words came from your documents — so grounding is enforced by code, never requested in a prompt. |
| 7 | Agent loop | An agent is a while-loop that asks a language model what to do next; all the engineering is in the bounds you put on it. |
| 8 | Text-to-SQL | Retrieval where the index is your schema — and a wrong answer looks exactly like a right one. |
| 9 | Evaluation | Without a benchmark set, "the AI got better" is a feeling. |
| 10 | Observability | If you can't attribute a rupee and a second to a span, you have a demo, not a system. |
| 11 | Security | Retrieval is a new data path, and every data path needs its own proof of isolation. |
| 12 | Ingestion | Knowledge decays on the vendor's schedule, not yours. |

*(2 and 3 are Shubham's own phrasings, kept verbatim.)*

---

## 4. The AI system, layer by layer

Twelve layers, six parts. One sitting each; short ones double up.

### Part I — The frame

**Layer 1 — The model as a stateless function** · *read path, bottom box*
Tokens, context window, cost model, temperature. The model has no memory and no access to our data — that single fact is why all eleven other layers exist.
→ *Koraa: foxhole's gateway, per-tenant budgets, the prompt-caching question inside the provider decision.*

### Part II — Retrieval (the "R" in RAG)

**Layer 2 — Embeddings and vector space** · *write path*
What a vector actually is, cosine similarity, what "semantic" buys us and where it quietly fails.
→ *Koraa: settles the MiniLM-vs-gateway-embeddings bake-off left open in roadmap §6 and knowledge PRD §6.*

**Layer 3 — Chunking and the unit of knowledge** · *write path, the fork*
Why you can't embed a whole PDF. Fixed vs recursive vs section-based chunking, overlap, parent-document retrieval.
→ *Koraa: our PRD's sharpest reframe — "chunks are a retrieval index over sources; the extracted entries are the knowledge." This is the layer where I should be able to defend that sentence to a sceptic.*

**Layer 4 — Where vectors live** · *both paths*
pgvector vs OpenSearch vs dedicated stores (Qdrant, Weaviate, Pinecone). HNSW vs IVFFlat. Metadata filtering as a **security** boundary, not a performance tweak.
→ *Koraa: pgvector per the archived semantic-search design; "RAG adds a brand-new data path needing tenant scoping"; tenant identity on every row.*

**Layer 5 — Retrieval strategies** · *read path, the four-way row*
BM25 vs vector vs hybrid, RRF, cross-encoder reranking, query rewriting. Plus the thing neither course teaches: when *not* to use similarity at all.
→ *Koraa: our three access patterns — semantic search for articles, exact key lookup for registries (safe to compute with), and steering loaded by scope and never searched, because "you don't search for a map, you carry it."*

### Part III — Answering

**Layer 6 — Generation and the grounding contract** · *read path*
Prompt assembly, hallucination mechanics, structured output, and why "cite your sources" is an engineering problem rather than a prompt trick.
→ *Koraa: the grounding contract in knowledge PRD §5; the citation-fidelity risk in §8; the "general knowledge, not from your documents" label.*

### Part IV — Agency

**Layer 7 — Tools and the agent loop** · *read path, the big box*
Function calling — the model doesn't call anything, it emits JSON and *we* execute. LangGraph as a state machine (nodes, edges, conditional routing). Bounded rounds, circuit breakers, document grading, guardrails. Single-agent vs multi-agent.
→ *Koraa: currahee's ToolRegistry and its t1–t4 tiers; the approvals primitive as the single human gate; the capability ladder answer → navigate → draft → act → watch.*

**Layer 8 — Text-to-SQL as a retrieval mode** · *read path, rightmost column*
Schema grounding, dialect transpilation, AST-level validation, read-only execution identity, pre-execution cost caps.
**Neither repo covers this, and it is our lead feature.**
→ *Koraa: Pillar 1; the Athena INTERVAL bug; the cross-tenant hole where a valid read-only query can reach another tenant's Glue database; cost computed after the query runs instead of before.*

### Part V — Trust

**Layer 9 — Evaluation** · *wraps both paths*
Golden/benchmark sets, retrieval metrics vs answer metrics, LLM-as-judge, regression harnesses. llm-zoomcamp's strongest module, and the layer that separates a demo from a product.
→ *Koraa: "the grounding contract is also the eval harness" — per-tenant benchmark of questions with known-good grounded answers; grounded-answer rate; fabricated-citation rate.*

**Layer 10 — Observability, cost and caching** · *read path, the dashed band*
Tracing and spans, cost and latency attribution, exact vs semantic caching, feedback capture.
→ *Koraa: Langfuse maps onto our existing admin cost/usage analytics; our gap log and citation analytics are the same idea wearing product clothes.*

**Layer 11 — Security and multi-tenancy for AI** · *the choke-point, and the ⚠ on the write path*
Tenant isolation across the retrieval path, PII handling, retention and training posture, provider choice. Plus **prompt injection via ingested documents** — the mechanism where a malicious rate-card PDF carries instructions the agent obeys.
→ *Koraa: the trust substrate and the cross-tenant gauntlet; the PII-masking stub documented as shipped; direct vs Bedrock vs Claude Platform.*
→ **Gap noticed while reading**: knowledge PRD §8 lists confident staleness, citation fidelity, curation cost, memory rot and scope creep — but not injection. Phase 2 accepts uploaded contracts and runs LLM extraction over them, which is exactly that surface. Once I understand the mechanism, that risk probably earns a line in the PRD.

### Part VI — The boring layer that decides everything

**Layer 12 — Ingestion pipelines and lifecycle** · *write path, top and bottom*
Document parsing and OCR, scheduling, incremental updates, re-embedding when the embedding model changes (the migration nobody plans for), versioning.
→ *Koraa: foxhole's OCR pipeline plus its new entry-extraction stage; drift detection in knowledge Phase 3; how Airflow/Kestra relate to our own workflow engine.*

---

## 5. The template each layer follows

Problem first, always. I want to know what breaks before I'm told what fixes it.

| # | Section | What goes in it |
|---|---|---|
| 1 | **Mental model** | The one sentence from §3. Sets the frame before any detail. |
| 2 | **Where it sits** | Which diagram, which box. **Depends on** / **feeds into** — a dependency graph, not a queue. |
| 3 | **The problem** | What I cannot do, or what breaks, without this layer. Concrete and specific. |
| 4 | **The obvious fix, and why it fails** | The first thing anyone tries. Naming it is what makes the real solution feel necessary instead of arbitrary. |
| 5 | **The actual solution** | The mechanism. 3–6 paragraphs. |
| 6 | **Where it still breaks** | Residual failure modes. ← *this is what fluency actually is* |
| 7 | **Common misconceptions** | The ❌ list. Best revision material in the document. |
| 8 | **Production trade-offs** | Options, pros, cons, *when I'd choose it* and *when I wouldn't*. **Only where a real technology choice exists** — layers 2, 4, 5, 10, 12. Absent elsewhere rather than padded with "N/A". |
| 9 | **Vocabulary** | Terms, so I can follow a conversation without stopping to decode. Also appended to §8. |
| 10 | **In Koraa** | Where this lives today or doesn't, the PRD section it maps to, the open question it settles. |
| 11 | **Explaining it in five minutes** | The script I'd actually say if a backend engineer asked. If I can't write this, I haven't understood it. |
| 12 | **Ask your team** | 3–5 sharp questions this layer entitles me to ask in a design review. |
| 13 | **My questions** | Written after we talk. Verbatim, with answers. |

Sections 6, 7, 11 and 12 are the point of the whole document. Knowing what an embedding is takes a paragraph. Knowing that embeddings are bad at exact identifiers, bad at negation, and silently degrade on domain jargon their training never saw — that's what makes me useful in a review. And 12 is the output: when someone proposes pure-vector search over rate cards, I want to already be asking "what happens when a user searches an exact SKU?"

---

## 6. The two source repos, and what each is for

| | [production-agentic-rag-course](https://github.com/ssinghal2010/production-agentic-rag-course) | [llm-zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp) |
|---|---|---|
| **Shape** | One system, built up over 7 weeks | 7 modules, largely independent |
| **Bias** | **Production plumbing** — Docker Compose, FastAPI, Postgres, Airflow, OpenSearch (BM25 → hybrid + RRF), Ollama, Langfuse, Redis, LangGraph agent, Telegram bot | **Concepts and breadth** — vector search, orchestration, evaluation, monitoring, hybrid search, reranking, LangChain |
| **Teaches me** | The *harness*: how the pieces wire together and get observed in production | The *judgment*: how to tell whether retrieval is actually any good |
| **Weak on** | Evaluation rigour | Production wiring |
| **Its thesis** | "Solid search foundations enhanced with AI, not AI-first approaches that ignore search fundamentals" | Real-world LLM applications over a knowledge base |
| **Stack notes** | OpenSearch does double duty (keyword + vector); Jina AI embeddings; Ollama for local/private LLM | PGVector, minsearch, sqlitesearch; Kestra; dlt; OpenAI |

**Neither repo covers the two things that matter most to us**: text-to-SQL against a governed warehouse (L8), and multi-tenant isolation of the retrieval path (L11). Those get taught from our own PRDs instead.

---

## 7. Why this matters for Koraa specifically

We are not starting from zero, which changes what "learning RAG" means. What exists as of July 2026:

- **currahee** — a real agent loop (bounded rounds, circuit breakers) with a DSL-based ToolRegistry of ~67 tools across 8 modules, each tool carrying a tier (t1–t4, where t3/t4 require human approval) and role gating.
- **foxhole** — a multi-provider LLM gateway (Anthropic, OpenAI, Gemini behind one abstraction) with per-tenant budgets, BYOK, circuit breakers, fallback chains. Plus an OCR/document pipeline.
- **overlord** — chat with SSE streaming, sessions, attachments, a tool-approval UI, inline charts.
- **Chat-to-numbers at ~70%** — the agent writes SQL against Athena today and the frontend renders results as charts.

So the useful framing is not "how do I build a RAG system" but **"what are the names for the things we already have, what are the names for the things we're missing, and which of our own open questions does each layer answer."**

Source docs this handbook leans on (all in the `oldmonk` repo):

- `proposals/ai/01_ai_roadmap.md` — Revision 2. Four pillars on one trust substrate. §6 has the locked/open decision list.
- `proposals/ai/02_knowledge_layer_prd.md` — three tiers, four shapes, lifecycle, retrieval, phasing.
- `proposals/ai/03_knowledge_layer_user_journeys.md`
- `docs/superpowers/specs/2026-04-04-ai-agent-service-prd.md` and `-redesign-design.md`

### The open questions I want to be able to answer by the end

From roadmap §6 and knowledge PRD §8. These are the "why you care" hooks.

| Open question | Layer that answers it |
|---|---|
| Embedding stack: local MiniLM vs gateway-served embeddings? | 2, 4 |
| Is the intent classifier worth finishing, or does knowledge-layer steering replace it? | 5, 6 |
| Provider matrix: direct Anthropic vs Bedrock vs Claude Platform on AWS? | 1, 11 |
| How do we prove tenant isolation on a brand-new RAG data path? | 4, 11 |
| How do we stop confidently citing a stale rate card? | 6, 9, 12 |
| How do we measure whether any of this got better? | 9 |
| What kills the Athena INTERVAL-class dialect errors? | 8 |
| Are steering packs really different from RAG, or am I being sold a distinction? | 5 |

---

## 8. Glossary

Grows as we go. Seeded with the terms already used above.

| Term | Meaning |
|---|---|
| **RAG** | Retrieval-Augmented Generation. Fetch relevant text first, put it in the prompt, then ask the model to answer using it. The whole point is to stop the model answering from memory. |
| **Agent loop** | An LLM in a loop with tools, deciding which to call next. Our internal term for the engine behind the assistant. |
| **Tool / function calling** | The model emits structured JSON naming a function and its arguments; *our* code executes it and feeds the result back. The model never touches anything itself. |
| **Embedding** | A list of numbers representing a piece of text's meaning, such that similar meanings land near each other. |
| **Chunk** | A slice of a source document, small enough to embed and to fit in a prompt. |
| **Entry** | *Koraa-specific.* The unit of truth in our knowledge layer — a rule, a rate, a mapping, a playbook — versioned independently of whatever PDF it arrived in. Distinct from a chunk. |
| **BM25** | The classic keyword-ranking algorithm. Good at exact terms, blind to synonyms. |
| **Hybrid search** | Running keyword and vector retrieval together and fusing the results. |
| **RRF** | Reciprocal Rank Fusion. Merges two ranked lists using positions rather than scores — which is why it works when the two scoring scales aren't comparable. |
| **Reranking** | A second, slower, more accurate model re-scores the top ~50 results from the fast retriever. |
| **Grounding** | Every claim in an answer traceable to a retrieved source, and uncited claims visibly marked as general knowledge. |
| **Steering pack** | *Koraa-specific.* Operational knowledge written for the agent — which dataset answers which question, join keys, known quirks, dialect gotchas. Loaded by scope, not found by search. Nearest analogy: the `CLAUDE.md` convention in coding agents. |
| **Tier (t1–t4)** | Our tool risk classification. t3/t4 require human approval before execution. |
| **Tenant scoping** | Ensuring one customer's data can never reach another's answer. In AI systems this must hold on the retrieval path too, which is a new surface. |
| **HNSW / IVFFlat** | Two index types for approximate nearest-neighbour search. Different build-time / query-time / recall trade-offs. Covered in L4. |
| **Prompt injection** | Text inside retrieved or ingested content that the model treats as instructions rather than data. Covered in L11. |
| **AWS Bedrock** | Fully managed service providing access to foundation models (Claude, Llama, etc.) via API. Alternative to direct provider APIs; handles infrastructure, scaling, provisioning. Sits between direct API calls and the Claude Platform. |
| **Model provider abstraction** | foxhole's pattern: one gateway interface for multiple model providers (Anthropic direct, AWS Bedrock, Google Gemini, OpenAI). Decouples business logic from provider choice and switching cost. |

---

## 7b. Provider strategy: Direct vs Bedrock vs Claude Platform

*(Added context for open question in roadmap §6 and knowledge PRD §8)*

This is one of the three locked/open decisions that shapes the whole system architecture. Not its own layer, but lives at Layer 1 (model as stateless function) and Layer 11 (security and multi-tenancy).

### AWS Bedrock — what it is and what it solves

**Bedrock is a managed wrapper around foundation models.** Instead of calling Anthropic's API directly, you call AWS's unified interface, which authenticates against your AWS account, meters usage through AWS cost controls, and manages the underlying model infrastructure.

**Problems it solves:**

1. **Unified cost and billing** — All model usage (Claude, Llama, other foundation models) goes through AWS's cost allocation tags, budget controls, and linked accounts. Simpler than managing 5 separate provider dashboards.
2. **Compliance and data residency** — For customers with strict data-residency requirements (finance, healthcare), Bedrock runs inside their VPC or region. Direct Anthropic APIs are always multi-tenant cloud.
3. **Batch inference and asynchronous models** — Bedrock Batch API offers discounts (50% cheaper) for non-real-time work. Direct Anthropic APIs have no batch tier.
4. **Existing AWS relationships** — Organizations already using AWS (RDS, S3, Athena) can consolidate under one provider and one procurement contract.
5. **Token-level usage metrics** — AWS Bedrock gives finer-grained metrics for input/output tokens, which feeds cost attribution (L10) cleanly.

### Problems it creates

1. **One more API abstraction** — Bedrock wraps the underlying model API, adding ~100-200ms latency per call and an extra dependency.
2. **Feature lag** — Bedrock supports Claude, but new Claude features (like extended thinking, computer use) often appear on Anthropic's direct API first; Bedrock follows weeks or months later.
3. **Cost overhead** — Bedrock's per-token price is slightly higher than direct Anthropic, and on high volume (thousands of QPS) the difference compounds.
4. **Rate limits are AWS limits** — Bedrock has stricter rate limits per region and per model than Anthropic's direct API. Scaling requires pre-provisioning capacity.

### Koraa's decision framework

*(Unpacked once Layer 1 and Layer 11 are filled)*

- **If tenant data must never leave a VPC**: Bedrock.
- **If cost efficiency at scale (>50k requests/day) is paramount**: Direct Anthropic, unless Batch Inference (Bedrock-only) makes sense.
- **If operational simplicity and no multi-provider headache**: Claude Platform (Anthropic's enterprise wrapper).
- **If we expect to swap Claude for Llama based on customer demand**: Bedrock's multi-model abstraction; with direct Anthropic you're locked in.

The handbook's **Layer 11** will go deep on the multi-tenancy, audit, and data-isolation implications of each choice. For now: **foxhole currently supports all three**, and the choice per customer is a roadmap §6 / knowledge PRD §8 decision.

### Integration points for Bedrock in Koraa's stack

Where Bedrock would change architecture (if we choose it):

1. **foxhole/gateway** — Today foxhole is provider-agnostic. For Bedrock, it would need AWS SDK integration, IAM role passing (for BYOK-like per-tenant AWS credentials or cross-account roles), and region routing logic.
2. **Cost attribution (L10)** — AWS cost tags flow directly into Koraa's cost/usage analytics (already linked). Direct Anthropic requires manual reconciliation.
3. **Observability (L10)** — Bedrock metrics go to CloudWatch; foxhole's Langfuse spans remain separate. Observability L10 must unify both.
4. **Batch inference for off-peak knowledge extraction** — Bedrock Batch could run our chunking/embedding preprocessing (L12) at 50% cost, but requires async scheduling integration with our workflow engine.
5. **VPC and network isolation (L11)** — Bedrock inside a VPC eliminates egress to the public internet; a compliance win for some customers, and a latency win for others.
6. **Multi-model evaluation (L9)** — If we evaluate Claude vs Llama vs other models, Bedrock's unified interface makes A/B testing easier.

---

## 9. Progress

| Layer | Status | Date |
|---|---|---|
| 1 — Stateless model | not started | |
| 2 — Embeddings | not started | |
| 3 — Chunking | not started | |
| 4 — Vector stores | not started | |
| 5 — Retrieval strategies | not started | |
| 6 — Generation & grounding | not started | |
| 7 — Tools & agent loop | not started | |
| 8 — Text-to-SQL | not started | |
| 9 — Evaluation | not started | |
| 10 — Observability & cost | not started | |
| 11 — Security & tenancy | not started | |
| 12 — Ingestion & lifecycle | not started | |

---

## 10. The layers

*Nothing written yet. Layer 1 goes here.*
