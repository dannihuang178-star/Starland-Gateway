# Starland Gateway

A memory-aware LLM gateway behind a personal, long-running conversational AI that has been in daily use since February 2026. It sits between the clients (an iOS app and Telegram) and many model providers, decides what the model should know on each turn, and keeps months of conversation history usable.

This repository is a public showcase. The production code is private because it holds personal prompts, memory and messages. What is here: the architecture, the problems the gateway had to solve, how each fix was measured, and redacted interfaces.

**Scale (December 2026):** ~45k lines of Python in the core service, 120+ tool modules, 114 database migrations, ~4,300 automated tests, ~500 merged pull requests and 1,500+ commits since the first public version in April.

---

## What it does now

| Area | What the gateway handles |
|---|---|
| **Clients** | iOS app (React + Capacitor, native calls via CallKit, push, Dynamic Island), Telegram, OpenAI-compatible clients, MCP tools |
| **Model routing** | One `provider:model` interface over OpenAI, Anthropic (via relay and CLI), Codex app-server, Gemini on Vertex, DeepSeek, GLM and OpenRouter; per-room model choice, fallbacks, per-model context budgets |
| **Long-term memory** | Curated core memories, daily / weekly / monthly summaries that keep links to their source messages, a long-term profile rewritten weekly |
| **Recall** | Hybrid retrieval over ~28k past messages: keywords, vectors (message- and passage-level), a reranker, an evidence gate, an LLM picker in shadow, and a trace the user can grade from the app |
| **Agency** | Scheduled "wakings" where the model reflects, writes a journal, keeps a notebook and timers, and decides on its own whether to write |
| **Tools** | Web lookup that returns cited briefs (≤8/day), reading books together (EPUB/PDF with OCR), calendar, music player, drawing, an MCP bridge to outside tools; light actions as inline marks instead of extra tool rounds |
| **Voice** | Text-to-speech behind one interface for several providers, voice notes, real-time calls |
| **Operations** | Usage and cost accounting per surface, a Supabase egress meter, prompt-cache diagnostics, deploy checks |

---

## Problems and how they were solved

The common thread: **measure first, change one thing, check it against real labelled data, keep what wins, and say what didn't work.**

### 1. "Every message brought back three memories, mostly unrelated"

**Problem.** The ranker normalised scores among candidates only, so there was no absolute bar: every turn got exactly three memories, and diversity slots filled themselves even when nothing fit. In the worst case a sensitive memory surfaced in the middle of an argument and changed how the model read the moment. The user's rule: *a wrong memory is worse than none.*

**Fix.** An evidence gate in front of ranking. A memory must earn its place with its own evidence (absolute similarity floor, rare shared words, a trigger phrase the memory was written with, or a date question) before it can be ranked. Sensitive memories are kept out of turns that read as conflict. Scene detection was changed to look at who said what, since the model's own previous reply was tagging neutral user messages.

**Result.**
- Recall became optional instead of constant: turns that received a past line dropped from **~80% to ~40%**, and the ones dropped were the noise.
- Turns misread as a sensitive scene dropped from **58% to 28%** over 30 days of real messages; turns tagged with two contradictory moods at once from **168 to 8**.

### 2. "It forgets things we clearly talked about"

**Problem.** Old messages were searchable by keyword only, and the search used only the first six terms of a sentence (often just the greeting). Paraphrases and long replies were invisible.

**Fix.**
- **Message vectors**: all ~22k messages embedded (1536 → 512 dims, renormalised, so the turn's existing embedding is reused with no extra call). Backfill cost **~$0.06**.
- **Passage vectors** for long replies (27k passages, **~$0.05**), so one relevant paragraph inside a long answer can be found.
- **Rarest-first keyword search**: names and rare words go to the database first, instead of the opening words.
- **Phrase matching for Chinese**: rare multi-character phrases kept whole, Traditional/Simplified folded, one-character spelling differences tolerated for names.
- **A cross-encoder reranker** (Qwen3-Reranker-8B, ~$0.0008 per 25 candidates, ~1.2 s), with its cut-off set from labels: relevant lines scored ~0.93, half of the unrelated ones ≤0.32 → floor 0.5.
- **Query rewriting** for turns that point back in time.

**Result.** On the labelled exam (see *Testing*), lines the user said were missing went from **3/7 to 5/7 found** with no loss of precision.

### 3. "Too much comes back, and some of it is off"

**Problem.** Retrieval found more right lines, but also more loosely related ones.

**Fix.** A cheap model reads the candidate exchanges and picks the ones that belong to this turn (running in shadow first).

**Result** on 64 labelled replies: precision of what is given **56% → 77%**, keeping 81 of 105 relevant lines. A second run on 73 replies: **59% → 80%**.

A stricter variant (force a verdict on every line) reached **92%** precision but lost 40 relevant lines instead of 25. It was not shipped: losing 15 more real memories cost more than the noise it removed.

### 4. Fixes that were tested and rejected

Showing what didn't work is part of the method.

- **"Situation cues"** (tagging each conversation stretch with what was going on, then matching situations): piloted for under $0.30. In one long conversation between the same two parties, most moments look alike, so situations collided. Noise median similarity was 0.52, and only **1 of 10** target lines rose above the noise. Not built.
- **Rerank-only ordering**, proposed from 10 "should have come" labels: on all labels it won back 3 lines and lost **7–11 right ones**. Kept the existing order. Lesson: a fix found on a few failures must be checked on every label.
- **One rare word brings back the latest lines**: fired on **132 of 150** messages live. Reverted the next day.

### 5. "It confused an old call with what we just said"

**Problem.** Every phone call opens its own conversation thread. The "recent conversations" scope was the newest 200 by *creation* date, so after enough calls the main thread (opened months ago, active every day) fell out. For two days the model treated an old call as the latest conversation. A query-builder quirk also sorted empty threads first.

**Fix.** Scope by *last message* time instead of creation time, with a regression test.

### 6. Cost: prompt caching

| Change | Before → After |
|---|---|
| Codex: reuse one thread per stable prefix instead of a new one per turn | cache hits **52% → 99%** |
| Codex: strip the CLI's built-in scaffolding (shell, patching, environment notes) | overhead per turn **4,521 → 417 tokens** |
| Fold rarely used tools behind one `more_tools` entry | tool definitions per turn **6.4k → 3.3k tokens** (app), **3.8k → 0.8k** (Telegram) |
| Daily recap rewritten every 3 h / 40 new messages instead of every 45 min | **12–17 → ~5** runs a day |

### 7. Cost: database egress on a free tier

**Problem.** The project went over the free Supabase quota (6.28 / 5 GB egress). Background loops re-read whole tables on a timer, and the app re-signed image URLs on every poll, so the phone re-downloaded every picture (600–900 MB on bad days).

**Fix.** Measured each request shape × daily count, then:
- a read cache that is cleared on writes;
- incremental "top up from the newest row" reads;
- reads that fetch ids before text;
- image URLs that last 24 hours;
- a built-in meter that counts real bytes per table per day.

**Result.** Database egress from **~170 to ~120 MB/day**, image spikes gone, and the next cycle on pace for **~4.2 GB** under the 5 GB cap.

### 8. Model misbehaviour, handled on the server

- A model occasionally wrote its reply twice, or pasted an old reply in front of a new one. Two guards on the shared OpenAI-like path now catch both.
- A low-effort model invented what it had "read". Recent reading is now in its context, with a grounding rule.

---

## Architecture: one request, in and out

```mermaid
flowchart TD
    A["<b>1 · Clients</b><br/>iOS app · Telegram · OpenAI-compatible · MCP"]
    B["<b>2 · Edge + API</b><br/>HTTPS (Caddy) → FastAPI · auth · which room, which model"]
    subgraph C["3 · Context assembly"]
        direction TB
        C1["Stable prefix: persona · rules · tool list<br/><i>kept identical so provider caches hit</i>"]
        C2["Continuity: summaries · long-term profile · reading state"]
        subgraph R["Recall pipeline"]
            direction LR
            R1["Find<br/>keywords · phrases<br/>vectors"] --> R2["Evidence<br/>gate"] --> R3["Reranker"] --> R4["Picker<br/>(shadow)"]
        end
        C3["Turn context: clock · recalled lines · what is going on now"]
        C1 --> C2 --> R --> C3
    end
    D["<b>4 · Router</b><br/>provider:model · budget · prompt layout · fallbacks"]
    E["<b>Providers</b><br/>OpenAI · Claude · Codex · Gemini · DeepSeek · GLM · OpenRouter"]
    T["Tool loop<br/>look-up · memory · history · reading · MCP"]
    F["<b>5 · Response</b><br/>SSE stream · repeat guards · inline actions · recall trace saved"]
    G["<b>6 · After the turn (async)</b><br/>store + usage · embeddings · summaries · scheduled wakings"]

    A --> B --> C --> D --> E
    E <--> T
    E --> F --> A
    F -.-> G
```

The layers, in order:

1. **Clients.** Thin. They don't know how memory or routing work.
2. **Edge and API.** Authenticates, resolves the room and its model.
3. **Context assembly.** Splits the prompt into a stable prefix, so provider caches hit, and a per-turn part.
   **Recall** (inside it): find wide, then gate, rerank and pick narrow. Every step is recorded in a trace the user can open under any reply.
4. **Router.** Resolves `provider:model`, applies that model's budget and prompt layout, runs the tool loop.
5. **Response.** Streamed back; guards remove repeated text, inline actions run, the recall trace is stored.
6. **After the turn.** Runs off the hot path: storage, embeddings, summaries, and the model's own scheduled time.

### How it evolved (April → December)

| | April 2026 | December 2026 |
|---|---|---|
| **Recall** | One vector search | Find → evidence gate → rerank → pick, every step traceable |
| **Judging quality** | Debug endpoints, read by hand | The user labels recall in the app; every change is replayed as an exam |
| **Clients** | Telegram, Kelivo, web UI | Its own iOS app (calls, push) + Telegram |
| **Models** | 4 providers | 7 providers, prompt layout tuned per model so caches hit |
| **Background work** | Async memory writing and summaries | Plus scheduled wakings: journal, notebook, self-review |
| **Cost** | Cost profiles per model | Cache hits and database egress metered |

<details>
<summary>The April architecture diagram</summary>

![Starland Gateway architecture, April 2026](diagrams/gateway_architecture.png)

</details>

---

## Testing

### The recall exam (recurring)

Retrieval quality can't be judged by unit tests alone, so the gateway grades itself against the user's own judgement.

1. **Labels from the real user.** Under any reply in the app, a *Trace* sheet shows what was recalled. Each item can be marked *right*, *not related*, *wrong facts* or *should have come*, and missing things can be written in. By November: **~300 labels** (156 right, 121 not related, 13 wrong, 10 should-have-come, plus written misses).
2. **Replay as an exam.** Every recall change is replayed on all labelled turns:
   - with the clock set to that turn;
   - against the production database with **all writes blocked**;
   - printing ids, counts and booleans only, never message text.

   Before and after are compared on right / not-related / missed.
3. **Shadow first.** New retrieval paths (vectors, rewriter, picker, situation cues) first run in shadow. Their results are shown as "found, not given" so they can be labelled before the model ever sees them.
4. **Accept or reject on the exam.** Every number in the sections above comes from this loop, including the rejected ideas.

### The automated suite

- **~4,300 tests.** Test names read as sentences about behaviour, e.g. `test_her_pictures_are_recalled`.
- **The network is refused at the socket level** for every test. This came after an unmocked test once called a paid TTS API on every run.
- **Prompt snapshot test.** Any change to the assembled turn context fails until it is re-recorded and the diff read, so prompt drift is never silent.
- **Logs carry numbers only.** Tests assert that recall logs hold no message text.
- **Structure tests.** For example, every tool must be either folded, waking-only or on an allowlist with a reason, so the per-turn tool budget can't creep up.

---

## Repository contents

- `docs/architecture.md`: component-level architecture
- `docs/design-decisions.md`: trade-offs behind the design
- `examples/`: sample request/response and streaming
- `src_redacted/`: simplified interfaces for routing, memory and app structure

Not included: production code, prompts, deployment configuration, user data or memory content.

## Contact

To discuss the project or my work in Data / AI / Analytics, connect with me on **[LinkedIn](https://www.linkedin.com/in/danni-huang-b28771201/)**.
