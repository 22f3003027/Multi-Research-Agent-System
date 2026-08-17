# Project Summary — Multi-Agent Research System (ResearchMind)

> ⚡ **Purpose of this file:** A self-prep guide written by going through **every single file** in the project, so you can revise the architecture, key code, and design decisions quickly before interviews. Read top-to-bottom or jump to a file using the table of contents.

---

## Table of Contents

1. [One-line overview](#1-one-line-overview)
2. [The big picture (architecture)](#2-the-big-picture-architecture)
3. [End-to-end data flow (step-by-step)](#3-end-to-end-data-flow-step-by-step)
4. [File-by-file deep dive](#4-file-by-file-deep-dive)
   - 4.1 [`tools.py`](#41-toolspy)
   - 4.2 [`agents.py`](#42-agentspy)
   - 4.3 [`pipeline.py`](#43-pipelinepy)
   - 4.4 [`app.py`](#44-apppy)
   - 4.5 [`requirements.txt`](#45-requirementstxt)
   - 4.6 [`.env`](#46-env)
   - 4.7 [`.gitignore`](#47-gitignore)
   - 4.8 [`README.md`](#48-readmemd)
5. [Key concepts you must be able to explain](#5-key-concepts-you-must-be-able-to-explain)
6. [Likely interview questions & model answers](#6-likely-interview-questions--model-answers)
7. [Weak spots / things you may be asked to improve](#7-weak-spots--things-you-may-be-asked-to-improve)
8. [Quick command cheat sheet](#8-quick-command-cheat-sheet)

---

## 1. One-line overview

ResearchMind is a **LangChain multi-agent + LCEL-chain pipeline** that turns a single research topic into a structured report + critic feedback, using **4 specialized stages**: Search (agent) → Read (agent) → Write (chain) → Critique (chain), with a **Streamlit** web UI and a **CLI** entry point.

**Tech keywords to drop:** LangChain agents, `create_agent`, `@tool` decorator, LCEL chains (`prompt | llm | parser`), `ChatPromptTemplate`, `StrOutputParser`, Mistral via OpenAI-compatible endpoint, Tavily search API, BeautifulSoup scraping, Streamlit session_state, python-dotenv.

---

## 2. The big picture (architecture)

```
                ┌──────────────────────────────────────────┐
                │              USER                         │
                │  (Streamlit app.py  OR  pipeline.py CLI) │
                └─────────────────┬────────────────────────┘
                                  │ topic: str
                                  ▼
   ┌──────────────────────────────────────────────────────────┐
   │ STAGE 1 — SEARCH AGENT   (tool-calling agent)            │
   │   build_search_agent() = create_agent(model=llm,         │
   │                                      tools=[web_search]) │
   │   web_search → Tavily API → titles/URLs/snippets         │
   │   OUTPUT USED AS INPUT TO STAGE 2                         │
   └────────────────────────────────┬─────────────────────────┘
                                    ▼
   ┌──────────────────────────────────────────────────────────┐
   │ STAGE 2 — READER AGENT  (tool-calling agent)             │
   │   build_reader_agent() = create_agent(model=llm,         │
   │                                       tools=[scrape_url])│
   │   The agent REASONS over search results, picks the best  │
   │   URL, then calls scrape_url → requests + BeautifulSoup │
   │   → returns first 3000 chars of cleaned text.            │
   └────────────────────────────────┬─────────────────────────┘
                                    ▼
   ┌──────────────────────────────────────────────────────────┐
   │ STAGE 3 — WRITER CHAIN  (pure LCEL chain, no tools)      │
   │   writer_chain = writer_prompt | llm | StrOutputParser    │
   │   inputs: {topic, research = search_results + scraped}   │
   │   output: structured Markdown report                     │
   │   (Introduction / Key Findings ≥3 / Conclusion / Sources) │
   └────────────────────────────────┬─────────────────────────┘
                                    ▼
   ┌──────────────────────────────────────────────────────────┐
   │ STAGE 4 — CRITIC CHAIN  (pure LCEL chain, no tools)      │
   │   critic_chain = critic_prompt | llm | StrOutputParser   │
   │   inputs: {report}                                        │
   │   output: Score X/10 + Strengths + Areas to Improve +    │
   │           one-line verdict                                │
   └──────────────────────────────────────────────────────────┘
```

**Why this mix of agents + chains?** Search & Read need **tool calling** (the model must *decide* which URL to scrape), so they're built as LangChain *agents*. Writer & Critic are pure text-in/text-out transformations, so they use lighter **LCEL chains** — cheaper, faster, and no risk of errant tool calls.

**State management:** A plain Python `dict` (`state`) is threaded across the four stages. No LangGraph, no memory object. This makes the pipeline trivial to log and debug. In `app.py`, the Streamlit `st.session_state["results"]` plays the same role for the UI.

---

## 3. End-to-end data flow (step-by-step)

Let's trace exactly what happens when the user types `"LLM agents 2025"` and clicks **Run**.

1. **UI captures input.** In `app.py`, `topic` comes from `st.text_input`. The **Run Research Pipeline** button sets `st.session_state.running = True` and clears previous results, then `st.rerun()`.
2. **Stage 1 — Search Agent.**
   - `build_search_agent()` instantiates a fresh agent backed by the shared Mistral `llm`.
   - It is invoked with `{"messages": [("user", "Find recent, reliable and detailed information about: LLM agents 2025")]}`.
   - The agent (under the hood: an LLM that can emit tool calls) calls the `web_search` tool.
   - `web_search` calls **Tavily** with `max_results=5` and formats each result as:
     ```
     Title: ...
     URL: ...
     Snippet: <first 300 chars of content>
     ```
     joined by `"\n----\n"`.
   - The agent's final message (`sr["messages"][-1].content`) is stored in `results["search"]`. The agent's content may summarize / reflect, and also embed the URLs found.
3. **Stage 2 — Reader Agent.**
   - `build_reader_agent()` is invoked with the search results (truncated to first 800 chars to keep the prompt small).
   - The prompt asks the agent: *"Based on the following search results about 'LLM agents 2025', pick the most relevant URL and scrape it for deeper content."*
   - The agent decides which URL matters, then calls `scrape_url(url)`.
   - `scrape_url` uses `requests.get(url, timeout=8, headers={"User-Agent":"Mozilla/5.0"})`, parses with BeautifulSoup, removes `script/style/nav/footer` tags, and returns `soup.get_text(...)[:3000]`.
   - Result stored in `results["reader"]`.
4. **Stage 3 — Writer Chain.**
   - `research_combined` is the concatenation of `SEARCH RESULTS` + `DETAILED SCRAPED CONTENT`.
   - `writer_chain.invoke({"topic": topic, "research": research_combined})` runs `writer_prompt | llm | StrOutputParser`.
   - The system prompt enforces the report structure: *Introduction · Key Findings (≥3) · Conclusion · Sources (list all URLs)*.
   - Final Markdown stored in `results["writer"]` and shown in the report panel + offered as a `.md` download.
5. **Stage 4 — Critic Chain.**
   - `critic_chain.invoke({"report": results["writer"]})` returns a strict review:
     ```
     Score: X/10
     Strengths:
     - ...
     Areas to Improve:
     - ...
     One line verdict:
     ...
     ```
   - Stored in `results["critic"]` and rendered in the green feedback panel.
6. **UI finalization.** `st.session_state.running = False`, `done = True`, `st.rerun()`. The pipeline cards flip to DONE (green) and all four result panels are shown.

In `pipeline.py` (CLI), the same four stages run sequentially; stages are printed with `rich`-less `print()` plus `"\n"+" ="*50` banners instead of UI cards.

---

## 4. File-by-file deep dive

### 4.1 `tools.py`
**File length:** 37 lines. **Role:** Defines the two `@tool`-decorated functions the agents can call.

- **Imports:** `langchain.tools.tool` (the decorator that turns a function into a Tool the agent framework recognizes), `requests` + `BeautifulSoup` (for scraping), `TavilyClient` (search), `os`, `python-dotenv`, and `rich.print`.
- **Env loading:** `load_dotenv()` reads `.env`. `tavily = TavilyClient(api_key=os.getenv("TAVILY_API_KEY"))` — instantiated once at module load.
- **`web_search(query: str) -> str`**
  - Decorated with `@tool`. Pass to agent framework → the agent can autonomously call it.
  - Calls `tavily.search(query=query, max_results=5)` and iterates `results["results"]`.
  - Returns a human-readable, pipe-separated string. Note: the *string* format is intentional because it's fed back to the LLM as a message, not parsed programmatically.
- **`scrape_url(url: str) -> str`**
  - `@tool` decorated.
  - `requests.get(url, timeout=8, headers={"User-Agent": "Mozilla/5.0"})` — the UA string avoids many basic bot blocks.
  - BeautifulSoup parses HTML, then `for tag in soup(["script","style","nav","footer"]): tag.decompose()` removes noise.
  - Returns `soup.get_text(separator=" ", strip=True)[:3000]` — stripped, whitespace-normalized, truncated to 3000 chars to fit LLM context.
  - Wrapped in try/except returning a friendly error string (the agent can recover from a failed scrape).

**Interview talking points from this file:**
- Why `@tool`? It auto-generates a `Tool` with name/description/args schema from the function's name, docstring, and type hints — exposing it to the agent loop.
- Type hints matter here: LangChain uses them to build the tool's input schema.
- Truncation (300 chars snippet, 3000 chars page) is a deliberate context-window cost-control measure.

---

### 4.2 `agents.py`
**File length:** 84 lines. **Role:** The brain — creates the LLM, the two agents, and the two LCEL chains.

- **LLM setup**
  ```python
  llm = ChatOpenAI(
      model="mistral-small-latest",
      temperature=0,
      api_key=os.getenv("MISTRAL_API_KEY"),
      base_url="https://api.mistral.ai/v1",
  )
  ```
  Why `ChatOpenAI` for a Mistral model? Mistral's API is **OpenAI-compatible**, so you reuse the OpenAI client and just point `base_url` at Mistral's endpoint. This is a common, interview-friendly pattern. `temperature=0` makes output deterministic/factual.
- **Agent builders**
  ```python
  def build_search_agent():  return create_agent(model=llm, tools=[web_search])
  def build_reader_agent():  return create_agent(model=llm, tools=[scrape_url])
  ```
  `langchain.agents.create_agent` (newagger LangChain 0.2+ API) returns a stateful agent whose `.invoke({"messages": [...]})` runs the agent loop (think → call tool → observe → ... → final answer). The last message's `.content` is the textual result we keep.
  - **Note:** Builders return **a fresh agent each call**. That's deliberate in `app.py` so per-run state doesn't bleed across topics.
- **`writer_prompt` (ChatPromptTemplate)**
  - System: *"You are an expert research writer..."*
  - Human template fills in `{topic}` and `{research}` and enforces a 4-part structure. **Prompt engineering technique:** explicit structure + minimum-point count drives higher-quality structured output.
- **`writer_chain = writer_prompt | llm | StrOutputParser()`**
  - This is a classic **LCEL (LangChain Expression Language)** chain. The `|` operator pipes outputs to inputs. `StrOutputParser()` extracts the string from the LLM's `AIMessage` response so you get plain text directly.
- **`critic_prompt` + `critic_chain`**
  - System: *"sharp and constructive research critic..."*
  - Human demands an **exact format** (`Score: X/10`, `Strengths:`, `Areas to Improve:`, `One line verdict:`). Enforcing output shape via prompt is a low-cost alternative to structured-output parsers (Pydantic / function calling) when you don't need to programmatically parse the result.

**Interview talking points:**
- Agent vs chain: agents can call tools and decide when to stop; chains are fixed pipelines. Use agents where reasoning/action selection is required, chains where a single deterministic transformation is enough.
- LCEL = composable, supports streaming, batching, async out-of-the-box (`.astream`, `.batch`).
- Sharing a single `llm` instance across components is fine — it's just a client; state is per-session per-agent.

---

### 4.3 `pipeline.py`
**File length:** 75 lines. **Role:** CLI orchestration. Runs the 4-stage pipeline sequentially, prints banners + intermediate outputs, returns a `state` dict.

- Imports the four builders/chains from `agents`.
- `run_research_pipeline(topic: str) -> dict`:
  1. Builds & invokes search agent; stores `state["search_results"]`.
  2. Builds & invokes reader agent using search output (truncated to 800 chars in the prompt).
  3. Concatenates `SEARCH RESULTS` + `DETAILED SCRAPED CONTENT` into `research_combined`; invokes `writer_chain`.
  4. Invokes `critic_chain` with the report → `state["feedback"]`.
- Returns the full `state` so callers (or future REST wrappers) can use it.
- `if __name__ == "__main__":` block takes a topic via `input()` and runs the pipeline. This guard makes the module both importable (for `app.py` style reuse, though `app.py` re-implements steps inline instead) and runnable as a script.

**Interview talking points:**
- The `dict`-based state is intentionally minimal — it's a "poor man's graph". A more sophisticated version would use **LangGraph** with a typed `State` schema and conditional edges; here they kept it simple.
- The "search_results[:800]" truncation prevents the reader agent's prompt from exploding in size / cost.

---

### 4.4 `app.py`
**File length:** 508 lines (most of it is CSS). **Role:** The **Streamlit** front-end — a polished, dark-themed UI named *ResearchMind*.

Section breakdown:

1. **Page config** (`st.set_page_config`): title "ResearchMind · AI Research Agent", wide layout, collapsed sidebar, 🔬 icon.
2. **Custom CSS block** (`st.markdown(... , unsafe_allow_html=True)`)
   - Imports Google Fonts: **Syne** (display), **DM Mono** (mono labels), **DM Sans** (body).
   - A dark background (`#0a0a0f`) with subtle orange radial gradients.
   - Hides Streamlit's default `MainMenu / footer / header`.
   - Custom classes: `.hero`, `.divider`, `.input-card`, `.step-card` (with `.active` / `.done` states and a colored left bar via `::before`), `.result-panel`, `.report-panel`, `.feedback-panel`, `.notice`.
   - Styles Streamlit's `stTextInput` and `stButton` to match the theme (orange gradient button `#ff8c32 → #ff5a1a`). This is a common Streamlit pattern — override the generated HTML via CSS injection.
3. **`step_card(num, title, state, desc)` helper**
   - Renders one of the 4 pipeline cards with status `waiting` / `running` / `done`, changing colors + labels dynamically.
4. **Session-state init**
   - `st.session_state["results"]` (dict), `["running"]` (bool), `["done"]` (bool). This is the UI-side equivalent of pipeline's `state` dict.
5. **Hero header** — eyebrow label, big "Research**Mind**" title with the word Mind in orange.
6. **Two-column layout** (`st.columns([5, 0.5, 4])`)
   - **Left:** input card with `text_input` topic + gradient **Run Research Pipeline** button + 3 example chips ("LLM agents 2025", "CRISPR gene editing", "Fusion energy progress").
   - **Right:** the **Pipeline** heading and 4 `step_card`s.
7. **`s(step)` function** — computes each card's current state from `st.session_state["results"]` keys and `running`/`done` flags. Logic: if `step in results` → "done"; else if pipeline is running and this is the first not-yet-completed step → "running"; otherwise "waiting".
8. **Run button handler**
   - Validates non-empty topic, resets `results`, sets `running=True`, `st.rerun()`.
9. **Pipeline execution** (when `running and not done`)
   - Inline copies of pipeline stages 1–4, but each wrapped in `st.spinner(...)`. After each stage, `st.session_state["results"] = dict(results)` then implied re-render. Final step sets `running=False`, `done=True`, `st.rerun()`.
   - Note: `app.py` *re-implements* the pipeline rather than calling `run_research_pipeline`. Why? So it can update the UI + session state after each stage for live progress, instead of waiting for the whole pipeline to finish.
10. **Results display**
    - Expanders for raw Search + Reader outputs.
    - **Final report** rendered natively as Markdown via `st.markdown(r["writer"])` for proper formatting.
    - **Download button** (`st.download_button`) offering the report as `research_report_<timestamp>.md`.
    - **Critic feedback** panel below the report.
11. **Footer** notice line.

**Interview talking points:**
- `st.rerun()` is a Streamlit primitive that **pauses and restarts** the script from the top so the UI reflects updated `session_state`. Used here to flip cards to the running state immediately after the user clicks, then again after each stage.
- Storing results in `st.session_state` is what lets the cards stay filled (not reset) across reruns.
- CSS injection via `st.markdown(..., unsafe_allow_html=True)` is the standard escape hatch for theming Streamlit beyond its defaults.
- The inline-stage pattern (re-running each stage inside `app.py`) is a deliberate tradeoff: code duplication vs. fine-grained UX updates. A refactor could expose stage callbacks from `pipeline.py`.

---

### 4.5 `requirements.txt`
**File length:** 46 lines. Lists every dependency with minimum versions.

| Dependency | Why it's here |
|---|---|
| `streamlit>=1.35.0` | Web UI |
| `langchain>=0.2.0`, `langchain-core>=0.2.0`, `langchain-community>=0.2.0`, `langchain-openai>=0.1.0` | Agents, tools, LCEL, OpenAI-compatible client |
| `openai>=1.30.0` | Underlying client used by `langchain-openai` |
| `tavily-python>=0.3.0` | Web search tool |
| `beautifulsoup4>=4.12.0`, `requests>=2.31.0`, `lxml>=5.0.0` | Scraping + parsing |
| `python-dotenv>=1.0.0` | `.env` loading |
| `aiohttp>=3.9.0` | Async HTTP support for agents/tools |
| `pandas>=2.0.0` | Optional data handling |
| `tiktoken>=0.6.0` | Token counting |
| `rich>=13.7.0` | Pretty terminal output (imported in `tools.py`) |
| `tenacity>=8.2.0` | Retry/backoff utilities (not actually used in code yet — reserved for robustness) |
| `orjson>=3.9.0` | Faster JSON |
| `pydantic>=2.5.0` | Typed schemas (LangChain dependency + good practice) |
| `html5lib>=1.1` | Optional HTML parser fallback for BeautifulSoup |

**Note:** `tenacity`, `orjson`, `pandas`, `tiktoken`, `html5lib`, `aiohttp` are listed but not directly imported in the four source files — they're safety/optional deps. You may be asked about this; an honest answer is "they're reserved for future hardening (retries, token budgeting, async streaming)."

---

### 4.6 `.env`
Contains two keys (see file). **Critical:** This file is in `.gitignore` so it should **never** be committed. If you have ever shared the repo / pasted the contents anywhere, treat the keys as **compromised and rotate them** in the Mistral & Tavily dashboards before pushing the repo to GitHub.

Fields:
- `MISTRAL_API_KEY` — for `ChatOpenAI` (`agents.py`).
- `TAVILY_API_KEY` — for `TavilyClient` (`tools.py`).

---

### 4.7 `.gitignore`
```
.env
__pycache__/
.venv/
```
Ignores secrets, byte-code caches, and the virtualenv so the repo stays small and safe. Worth keeping as-is (consider also adding `.venv` older variants or `venv/` if you used a different name elsewhere).

---

### 4.8 `README.md`
(Written as part of this work.) Documents the project: features table, architecture diagram, project structure, setup steps (clone → venv → install → `.env` → run), tech stack, key code snippets, and security notes. Use it as the GitHub landing page.

---

## 5. Key concepts you must be able to explain

These are the interview-relevant concepts embodied by the project. Be ready to define each and point to the file/marker line that uses it.

1. **Agent vs. Chain.**
   - Agent = LLM in a loop that can **call tools** and decide when to stop. Here: `build_search_agent`, `build_reader_agent`.
   - Chain (LCEL) = a fixed pipeline of runnable components (`prompt | llm | parser`). Here: `writer_chain`, `critic_chain`.
2. **LangChain `@tool` decorator.** Turns a typed Python function into a `Tool` (auto name + description + JSON schema from signature and docstring). See `web_search`, `scrape_url`.
3. **`create_agent` (LangChain 0.2+).** Simplified agent factory replacing the older `initialize_agent`. Returns an object invocable with `{"messages": [...]}` and returning a dict whose `["messages"][-1].content` is the final textual answer.
4. **LCEL (LangChain Expression Language).** The `|` operator pipes the output of one Runnable into the next. Supports `.invoke`, `.astream`, `.batch`. Example: `writer_prompt | llm | StrOutputParser()`.
5. **`ChatPromptTemplate`.** Templated message list with roles (`system` / `human`). `{topic}` and `{research}` are variables filled at `.invoke`.
6. **`StrOutputParser`.** Pulls the `.content` string out of `AIMessage` so the chain returns plain text (no need to handle a dict).
7. **OpenAI-compatible endpoint.** Using `ChatOpenAI` with `base_url="https://api.mistral.ai/v1"` to talk to Mistral. Why: many vendors mirror the OpenAI schema, so you don't need a separate SDK.
8. **Temperature=0.** Deterministic decoding — ideal for factual research and reproducible reports.
9. **State passing via `dict`.** A minimalist alternative to LangGraph. Easy to log/debug, but no typed guarantees.
10. **Context-window cost control.** Snippets truncated to 300 chars (`web_search`), scraped page to 3000 chars (`scrape_url`), search-summary to 800 chars when feeding the reader agent (`pipeline.py`).
11. **Streamlit `session_state` + `st.rerun()`.** How the live progress cards persist across reruns — each stage writes into `results`, setting `running`/`done`, and `st.rerun()` re-renders the page immediately.
12. **CSS injection in Streamlit.** `st.markdown(css, unsafe_allow_html=True)` lets you fully restyle built-in components — heavily used here for the dark theme and orange accents.
13. **HTML cleaning.** `BeautifulSoup.decompose()` on `script/style/nav/footer` before `get_text` — strips JS/CSS/nav chrome from scraped pages.
14. **Tool-error resilience.** `scrape_url` try/except returns a friendly string instead of raising, so the agent can recover and continue rather than failing the whole pipeline.
15. **Idempotent agent construction.** Builders (`build_search_agent`) return **new** agents each call → no state leakage between runs/topics.

---

## 6. Likely interview questions & model answers

**Q1: Walk me through your project.**
> It's a LangChain multi-agent research pipeline: a Search agent (Tavily) → Reader agent (scrapes one URL via requests + BS4) → Writer LCEL chain → Critic LCEL chain. Mistral `mistral-small-latest` via an OpenAI-compatible endpoint powers all stages. A Streamlit app shows live pipeline progress and renders the report + critic feedback; a `pipeline.py` CLI runs the same flow in the terminal. State is threaded via a plain dict.

**Q2: Why use agents for search and read but chains for write and critique?**
> Search and Read need *decision-making*: the model must choose whether and which tool to call (which URL to scrape). Writer and Critic are deterministic text-in/text-out transformations, so a cheaper LCEL chain is enough and there's no chance of unwanted tool calls.

**Q3: Why Mistral and why via `ChatOpenAI`?**
> Mistral's API is OpenAI-compatible, so reusing `langchain_openai.ChatOpenAI` with a `base_url` override is the simplest route — one client class works for many vendors and keeps swapping models cheap. `mistral-small-latest` is fast and inexpensive for structured writing.

**Q4: How does the LangChain agent decide to stop and return a message?**
> The agent loop (inside `create_agent`) follows an LLM-driven ReAct-like flow: the LLM emits either a tool call or a final answer. When it emits a non-tool message, the agent returns the message list; `["messages"][-1].content` is the answer string we keep.

**Q5: What does `StrOutputParser` do?**
> It extracts the `.content` field from an `AIMessage` so the chain returns a plain Python string. Without it you'd get `AIMessage(content=...)`.

**Q6: How do you control prompt/token cost?**
> Snippets truncated to 300 chars in the search tool, page text to 3000 chars in the scrape tool, and the search summary to 800 chars when passed to the reader agent. Could add `tiktoken`-based budget enforcement as a future improvement.

**Q7: Why a dict for state instead of LangGraph?**
> Project scope: 4 fixed sequential stages, no branching, no parallelism, no checkpointing. A dict keeps the code obvious and debuggable. If we needed retries, conditional edges, or human-in-the-loop, LangGraph would pay off.

**Q8: How is the Streamlit UI live-updated per stage?**
> Results are stored in `st.session_state["results"]`. After each stage I mutate it and call `st.rerun()`, which restarts the script; the helper `s(step)` re-derives each card's `waiting/running/done` status from which result keys exist, and the CSS classes color the cards accordingly.

**Q9: What happens if `scrape_url` fails?**
> It's wrapped in `try/except` and returns a `"Could not scrape URL: <err>"` string. The reader agent sees this in the tool result and can recover — pick another URL or proceed with search snippets.

**Q10: How would you make it production-ready?**
> Add retries/timeouts via `tenacity`, a token-budget guard via `tiktoken`, LangGraph for typed state + checkpointing, async streaming (`.astream`) for the web UI, structured output parser (Pydantic) for the critic score, caching (LangChain `set_llm_cache` or a results cache), rate limiting, and observability (LangSmith tracing). Replace Mistral `small` with `large`/`medium` for higher report quality if cost allows.

**Q11: Why temperature=0?**
> For factual research and reproducible output. Higher temps add creativity but risk hallucinated sources.

**Q12: Compare the CLI and the UI implementations of the same pipeline.**
> `pipeline.py` is a tight synchronous sequential runner printing intermediate state. `app.py` re-implements the four stages inline because it must update `st.session_state` + UI + spinners after each stage to support live progress — calling `run_research_pipeline` would block until the end with no incremental UI updates. A better refactor would expose per-stage callbacks so the UI doesn't duplicate orchestration logic.

---

## 7. Weak spots / things you may be asked to improve

Be honest about these — interviewers love a candidate who knows their product's gaps.

1. **No structured output parsing.** Critic outputs free-text (`Score: X/10`). Parsing it to a number is brittle. Use `with_structured_output(Pydantic)` to get a typed `CriticReview` object.
2. **Single-source reading.** Reader agent picks **one** URL. Could enrich by scraping several top results and fusing (like mini RRF) or using multiple parallel agent calls.
3. **No retries / rate-limit handling.** `tenacity` is in `requirements.txt` but unused. Wrapping `web_search` and `scrape_url` retry/backoff is a clear quick win.
4. **Linear, no error recovery at pipeline level.** If the writer chain fails, the whole run dies. LangGraph or try/except around each stage with fallback output would help.
5. **No caching.** Repeating the same topic costs full API spend again. LangChain caching or memoization keyed on `(topic, model)` would help.
6. **No evaluation/tracing.** Adding **LangSmith** would let you visualize each agent step and tool call — great for debugging & demoing rigor.
7. **`app.py` duplicates `pipeline.py` logic.** Refactor to expose per-stage invocable functions or generator that yields after each stage.
8. **Security:** `.env` should stay git-ignored (it is). If keys have ever been shared/displayed externally, rotate them. Never paste raw secrets into a README or notebook.
9. **Scrape truncation may cut mid-sentence.** Could chunk and summarize per chunk (map-reduce) like the sibling AI-Video project does.
10. **No tests.** A `pytest` with mocked Tavily + `requests` responses would harden the tools layer.

---

## 8. Quick command cheat sheet

```bash
# Setup
python -m venv .venv
.venv\Scripts\activate                 # Windows (PowerShell)
# source .venv/bin/activate            # macOS/Linux
pip install -r requirements.txt

# Run web UI
streamlit run app.py

# Run CLI
python pipeline.py
#   → "Enter a research topic :"

# Environment
# .env  (git-ignored)
# MISTRAL_API_KEY=...
# TAVILY_API_KEY=...
```

**Pipeline at a glance**
```
topic ─► SearchAgent ─► ReaderAgent ─► writer_chain ─► critic_chain ─► report + feedback
          (Tavily)      (requests+BS4)  (LCEL prompt)    (LCEL prompt)
```

---

*End of project summary — everything you need to revise the system before interviews is above.*
