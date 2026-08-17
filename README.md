# ResearchMind · Multi-Agent Research System

**Four AI agents that collaborate — search, scrape, write, critique — to produce a polished research report on any topic.**

ResearchMind is a LangChain multi-agent pipeline that takes a single research topic from the user and runs it through a sequence of specialized agents and LLM chains, ending with a structured report plus a critic's score & feedback. It ships with two front-ends:

1. **`app.py`** — a custom-styled **Streamlit** web app (named *ResearchMind*) with a live 4-stage pipeline status panel and report download.
2. **`pipeline.py`** — a lightweight CLI entry point that runs the whole pipeline in the terminal.

---

## ✨ Features

| Stage | Agent / Chain | What happens |
|-------|---------------|--------------|
| 🔍 **Search**  | `build_search_agent()` | A LangChain tool-calling agent uses the `web_search` tool (powered by **Tavily**) to find recent, reliable results — titles, URLs and snippets. |
| 📄 **Read**    | `build_reader_agent()` | A second agent inspects the search results, picks the most relevant URL, and calls the `scrape_url` tool (HTTP + BeautifulSoup) to extract clean page text (≤3000 chars). |
| ✍️ **Write**   | `writer_chain` | A pure LCEL chain (`ChatPromptTemplate | LLM | StrOutputParser`) fuses the search + scraped content and drafts a structured report: *Introduction → Key Findings (≥3) → Conclusion → Sources*. |
| 🧐 **Critique**| `critic_chain` | A second LCEL chain reviews the report and returns a strict **Score X/10**, strengths, areas to improve, and a one-line verdict. |

- **Model:** Mistral (`mistral-small-latest`) via its OpenAI-compatible endpoint (`langchain_openai.ChatOpenAI`), `temperature=0` for deterministic output.
- **Tools pattern:** LangChain `@tool` decorated functions exposed to agents via `create_agent`.
- **UI:** Dark, orange-accented Streamlit theme with hero header, input card, example chips, live pipeline cards (WAITING / RUNNING / DONE), expandable raw outputs, and a Markdown report download button.

---

## 🏗️ Architecture

```
          ┌─────────────┐
   topic  │  User input │  (app.py Streamlit  OR  pipeline.py CLI)
          └──────┬──────┘
                 │
   ┌─────────────▼──────────────┐
   │ 1. Search Agent            │  create_agent(model=llm, tools=[web_search])
   │    ↳ web_search(Tavily)    │  →  state["search_results"]
   └─────────────┬──────────────┘
                 │
   ┌─────────────▼──────────────┐
   │ 2. Reader Agent             │  create_agent(model=llm, tools=[scrape_url])
   │    ↳ scrape_url(requests+BS4)│  →  state["scraped_content"]
   └─────────────┬──────────────┘
                 │
   ┌─────────────▼──────────────┐
   │ 3. Writer Chain (LCEL)      │  prompt | llm | StrOutputParser
   │    topic + research → report│  →  state["report"]
   └─────────────┬──────────────┘
                 │
   ┌─────────────▼──────────────┐
   │ 4. Critic Chain (LCEL)      │  report → score + feedback
   └────────────────────────────┘
```

State is passed step-to-step through a plain Python `dict` (`state`), making the pipeline easy to inspect and debug.

---

## 📁 Project Structure

```
Multi-agent-research-system/
├── app.py              # Streamlit web UI (ResearchMind)
├── pipeline.py         # CLI entry point — runs the 4-stage pipeline
├── agents.py           # LLM + 2 agent builders + writer & critic LCEL chains
├── tools.py            # @tool web_search (Tavily) & scrape_url (requests+BS4)
├── requirements.txt    # Python dependencies
├── .env                # MISTRAL_API_KEY, TAVILY_API_KEY  (git-ignored)
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone & set up a virtual environment

```bash
git clone <your-repo-url>
cd Multi-agent-research-system
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Add your API keys

Create a `.env` file in the project root (it is already git-ignored):

```env
MISTRAL_API_KEY=your_mistral_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

- Get a Mistral key from <https://console.mistral.ai/>
- Get a Tavily key from <https://tavily.com/>

### 4. Run

**Web app (recommended):**
```bash
streamlit run app.py
```
Then open the printed local URL (usually `http://localhost:8501`), type a topic, and hit **⚡ Run Research Pipeline**.

**CLI:**
```bash
python pipeline.py
# prompts: "Enter a research topic :"
```

---

## 🧰 Tech Stack

- **LangChain** (`langchain`, `langchain-core`, `langchain-community`, `langchain-openai`) — agents, tools, LCEL chains, prompts.
- **Mistral** (`mistral-small-latest`) via OpenAI-compatible `ChatOpenAI` client.
- **Tavily** (`tavily-python`) — web search API built for LLM agents.
- **BeautifulSoup4** + **requests** — lightweight HTML scraping / cleaning.
- **Streamlit** — interactive web UI.
- **python-dotenv** — environment variable loading.
- **rich** — pretty terminal output in `pipeline.py`.

---

## 🔌 How the Agents Connect (key code)

`tools.py`
```python
tavily = TavilyClient(api_key=os.getenv("TAVILY_API_KEY"))

@tool
def web_search(query: str) -> str:
    """Search the web ... Returns Titles, URLs and snippets."""
    results = tavily.search(query=query, max_results=5)
    ...

@tool
def scrape_url(url: str) -> str:
    """Scrape and return clean text content from a given URL for deeper reading."""
    ...
```

`agents.py`
```python
llm = ChatOpenAI(model="mistral-small-latest", temperature=0,
                 api_key=os.getenv("MISTRAL_API_KEY"),
                 base_url="https://api.mistral.ai/v1")

def build_search_agent():  return create_agent(model=llm, tools=[web_search])
def build_reader_agent():  return create_agent(model=llm, tools=[scrape_url])

writer_chain = writer_prompt | llm | StrOutputParser()
critic_chain = critic_prompt | llm | StrOutputParser()
```

`pipeline.py`
```python
state = {}
state["search_results"]   = build_search_agent().invoke({...})["messages"][-1].content
state["scraped_content"]  = build_reader_agent().invoke({...})["messages"][-1].content
state["report"]           = writer_chain.invoke({"topic": topic, "research": ...})
state["feedback"]          = critic_chain.invoke({"report": state["report"]})
```

---

## ⚠️ Notes & Security

- **Never commit `.env`.** It's listed in `.gitignore`. If you ever leak API keys, **rotate them immediately** in the Mistral & Tavily dashboards.
- The scraper truncates page text to 3000 characters to keep prompts small — extend in `tools.py` if you need deeper reads.
- `temperature=0` is used for deterministic, factual output; raise it for more creative reports.
- Web search returns a maximum of 5 results (`max_results=5`) from Tavily.

---

## 📜 License

This project is shared for educational / portfolio purposes. Add a license file if you intend to distribute it.
