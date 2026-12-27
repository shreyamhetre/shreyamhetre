![Shreya Mhetre, AI Engineer. RAG and agent systems that cite their sources and ask before they act.](./banner.svg)

I'm an AI Engineer at Equations Work in Pune, with almost 3 years of experience. I build retrieval and agent systems in Python, and the full-stack products around them.

**[LinkedIn](https://www.linkedin.com/in/shreya-mhetre-768a79246)** · **[Portfolio](https://shreyamhetre.github.io/my_portfolio)** · **[Email](mailto:shreyamhetre2002@gmail.com)** · **[PromptDock on PyPI](https://pypi.org/project/promptdock/)**

## BrainBase

**[A company knowledge assistant](https://github.com/shreyamhetre/BrainBase)** that answers from handbooks, Slack, GitLab and uploaded documents.

[![BrainBase answering a time-off question with numbered citations, and pointing out an older Slack thread that conflicts with the handbook](https://raw.githubusercontent.com/shreyamhetre/BrainBase/main/assets/screenshots/chat-cited-answer.png)](https://github.com/shreyamhetre/BrainBase)

- **Finds the right source:** vector and keyword search merged with rank fusion, then a cross-encoder reranker.
- **Respects permissions:** role filters run inside the search query, so restricted text never reaches the model.
- **Checks before answering:** an evidence gate tests whether the sources support an answer. If they don't, it says so.
- **Asks before acting:** GitLab issues and Slack posts go through MCP only after the user confirms.

`Python` `FastAPI` `LangGraph` `PostgreSQL + pgvector` `Next.js` `MCP` `Langfuse`

## PromptDock

**[Version control for LLM prompts](https://github.com/shreyamhetre/PromptDock)**, open source and published on PyPI. Your app asks for a tag, so you can change or roll back a prompt without a redeploy.

```python
prompt = client.get_prompt("support-bot", tag="prod")
```

- **Immutable versions** with movable `dev`, `preprod` and `prod` tags.
- **Eval gates** block a promotion when its scores are too low or missing. Rollback is never blocked.
- **Use it your way:** Python library, REST API, CLI, dashboard, MCP server or Docker.
- **Tested on every push** across Python 3.10 to 3.13 and two Postgres versions.

`Python` `FastAPI` `PostgreSQL` `React` `Docker` `GitHub Actions`

## More projects

| Project | What it does | Built with |
| --- | --- | --- |
| **[AI Research Assistant](https://github.com/shreyamhetre/AI-Research-Assistant)** | Answers questions on research papers with page-level citations, makes quizzes, and compares papers using researcher and critic agents | CrewAI, Flask, pgvector, React, Docker |
| **[SmartCue](https://github.com/shreyamhetre/SmartCue)** | Turns a chat message into a tracked task, synced with GitHub Issues through custom MCP servers | FastMCP, FastAPI, Gemini, React |

## At work

- Own a content platform serving 30 markets end to end: Next.js, Node.js and AWS, including data pipelines, push notifications and deployments.
- Built a RAG tool that compares company procedures with federal regulations and suggests fixes.

## Skills

| Area | Tools |
| --- | --- |
| **GenAI** | RAG, AI agents, MCP, LLM evaluation, prompt engineering, LangGraph, LangChain, CrewAI, OpenAI, Gemini, Ollama |
| **Search and data** | PostgreSQL, pgvector, hybrid search, reranking, Neo4j |
| **Backend and web** | Python, FastAPI, Flask, Node.js, JavaScript, TypeScript, React, Next.js |
| **Cloud and DevOps** | AWS (EC2, S3, Lambda, SQS, Glue, CloudFront), Docker, GitHub Actions, Azure DevOps, Jenkins, Nginx |
| **Computer vision** | YOLOv8, SAM, Grounding DINO, MediaPipe, OpenCV |

**Want to talk about RAG, agents or a role?** Email me at [shreyamhetre2002@gmail.com](mailto:shreyamhetre2002@gmail.com).
