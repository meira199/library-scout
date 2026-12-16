# Library Scout — Two MCP Servers and LangSmith

An AI Agents course homework project: an asynchronous **LangGraph** assistant reviewing software libraries with tools from **DeepWiki MCP** and **Tavily MCP**, plus LangSmith tracing.

## Progress
- Connected both MCP servers and selected four tools.
- Implemented `StateGraph` with `MessagesState`, `ToolNode`, `tools_condition`, an async LLM node and an `InMemorySaver` checkpointer.
- Completed five test conversations: public repo + follow-up; name-only; unsupported license; inaccessible repo; off-topic question.
- Tested a prompt revision: DeepWiki coverage improved but tool calls and latency increased.
- **Still required for submission:** upload the **actual executed Colab notebook with outputs and graph image**, publish a Colab link, add required follow-up and inaccessible-repo traces, and fill in precise metrics in `traces.md`.

## Files
- [prompt.md](prompt.md) — technical specification and prompt revision log.
- [traces.md](traces.md) — collected public trace links, A–D analysis, and clearly marked missing evidence.
- Executed notebook: **not uploaded yet** (must come from the student's existing Google Colab run).

## Security
Use Google Colab Secrets named `OPENAI_API_KEY`, `TAVILY_API_KEY`, and `LANGSMITH_API_KEY`. **Never commit API keys, authenticated service URLs, or secret values.** LangSmith public shares must be inspected for sensitive input/output data before submission.

## How to finish
In your existing Colab notebook, use **File → Download → Download .ipynb** after running all cells. Keep real outputs and save the notebook to this repository. Share the Colab notebook with the lecturer as Viewer and add its link here.
