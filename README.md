# Library Scout — Two MCP Servers and LangSmith

AI Agents course homework project: an asynchronous **LangGraph** assistant reviewing software libraries with tools from **DeepWiki MCP** and **Tavily MCP**, with LangSmith tracing.

## Notebook
- [Executed notebook on GitHub](library_scout.ipynb) — includes live Colab outputs, both MCP tool lists, the selected tools, Mermaid graph image, five test conversations (plus follow-up), and the prompt improvement experiment.
- **[Open the notebook in Google Colab](https://colab.research.google.com/github/meira199/library-scout/blob/main/library_scout.ipynb)** — GitHub-backed public notebook. In a fresh session, enable Colab Secrets before running; all API calls require the user's own credentials.

## Files
- [prompt.md](prompt.md) — final technical specification and documented prompt revision.
- [traces.md](traces.md) — public trace links, observed metrics and A–D analysis; unverified evidence is explicitly marked.

## Implementation
- Two MCP servers, four selected tools, no custom model tools.
- `StateGraph(MessagesState)`, asynchronous LLM, `ToolNode`, `tools_condition`, `InMemorySaver` for thread-bound follow-ups.
- Traces go to LangSmith project `library-scout`.
- Tests: public repo + follow-up, repository resolved from library name, unsupported license, inaccessible repository, out-of-scope request.

## Remaining submission steps
1. Publish the specific **follow-up** and **inaccessible-repository** traces; these are required in addition to the existing public full-review trace.
2. Inspect LangSmith to fill in **A's exact slowest step, total tokens and cost**, **B's first model-call input and thread evidence**, and **C's actual tool response and error status** in `traces.md`.
3. Verify all public trace links and the Colab link open in an incognito browser without signing in.

## Security
Set `OPENAI_API_KEY`, `TAVILY_API_KEY`, and `LANGSMITH_API_KEY` using Google Colab Secrets. **Do not commit secret values or authenticated Tavily URLs.** Review the data in public LangSmith traces before sharing.
