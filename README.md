# HelloAgents 深度研究助手

[示例报告](examples/report.md) · [课程笔记](第十四章%20自动化深度研究智能体.md) · [后端接口](backend/src/main.py) · [前端页面](frontend/src/App.vue)

输入一个研究问题，查看助手如何拆分任务、查找资料、汇总来源，最后写成一份 Markdown 报告。这个项目是 HelloAgents 第十四章的课程实践，后端使用 FastAPI，前端使用 Vue 3。

[示例报告](examples/report.md)用本项目的源码回答“什么时候应该使用流式接口？”。它展示了如何把结论对应到具体文件，无需启动服务即可阅读。

## 本地运行

准备 Python 3.10、Node.js 18 或更新版本，以及可用的模型服务。默认配置使用 Ollama 的 `llama3.2` 和 DuckDuckGo。开始研究前请确保本地模型可用，并允许搜索服务联网。

### 1. 在 PowerShell 启动后端

```powershell
git clone https://github.com/YaoleWu/Deepresearch_Agent.git
cd Deepresearch_Agent/backend
py -3.10 -m venv .venv310
.\.venv310\Scripts\python.exe -m pip install `
  fastapi==0.115.0 hello-agents==0.2.8 tavily-python==0.5.0 `
  python-dotenv==1.0.1 "requests>=2.31.0" "openai>=1.12.0" `
  "uvicorn[standard]>=0.32.0" ddgs==9.6.1 loguru==0.7.3 huggingface_hub
$env:PYTHONPATH="src"
$env:PYTHONIOENCODING="utf-8"
.\.venv310\Scripts\python.exe -m uvicorn src.main:app --host 127.0.0.1 --port 8001
```

打开 [健康检查](http://127.0.0.1:8001/healthz)，应看到 `{"status":"ok"}`。这一步只检查 API 进程。需要更换模型时，先在当前终端设置 `LLM_PROVIDER`、`LLM_BASE_URL`、`LLM_MODEL_ID` 和服务要求的凭据，再启动后端。可用配置见 [config.py](backend/src/config.py)。

### 2. 在另一个 PowerShell 窗口启动前端

从克隆好的仓库根目录执行。

```powershell
cd frontend
npm ci
$env:VITE_API_BASE_URL="http://127.0.0.1:8001"
npm run dev -- --host 127.0.0.1 --port 5173
```

打开 [研究页面](http://127.0.0.1:5173)，输入“关键词检索和向量检索分别适合哪些问题？”。可依次查看任务列表、来源、分项摘要和最终报告。若更换后端端口，请同步调整前端地址。长期使用时可把 [frontend/.env.example](frontend/.env.example) 复制为本地的 `.env.local`。

## 从接口获取报告

| 请求 | 返回内容 |
| --- | --- |
| `GET /healthz` | API 进程状态 |
| `POST /research` | 一次返回 `report_markdown` 和 `todo_items` |
| `POST /research/stream` | 通过 SSE 逐步返回任务、来源和 `final_report` 事件 |

两个研究接口使用同一请求格式。

```json
{
  "topic": "关键词检索和向量检索分别适合哪些问题？",
  "search_api": "duckduckgo"
}
```

[规划器](backend/src/services/planner.py)拆分问题，[报告服务](backend/src/services/reporter.py)汇总各任务的摘要、来源和笔记。[报告模板](backend/src/prompts.py)定义了五个章节。接入其他客户端时，可参考[前端 SSE 解析逻辑](frontend/src/services/api.ts)。
