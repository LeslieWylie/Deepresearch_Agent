# HelloAgents Deep Researcher

本项目提供一个本地可运行的「深度研究助手」：后端使用 FastAPI + HelloAgents，前端使用 Vue 3 + Vite，支持流式研究进度与报告展示。

## 目录结构
- `backend/`：FastAPI 服务与智能体逻辑（`src/main.py` 入口）。
- `frontend/`：Vue 3 前端（`npm run dev/build/preview`）。

## 环境要求
- Python 3.10（建议使用独立虚拟环境）。
- Node.js ≥ 18。
- 访问外部网络以调用搜索/LLM 服务。

## 快速开始（后端）
在 `backend` 目录：
```powershell
# 可选：创建 Python3.10 虚拟环境
python -m venv .venv310
.\\.venv310\\Scripts\\python.exe -m pip install --upgrade pip

# 安装依赖（已验证可用）
.\\.venv310\\Scripts\\python.exe -m pip install fastapi==0.115.0 hello-agents==0.2.8 tavily-python==0.5.0 python-dotenv==1.0.1 "requests>=2.31.0" "openai>=1.12.0" "uvicorn[standard]>=0.32.0" ddgs==9.6.1 loguru==0.7.3 huggingface_hub
```

### 环境变量（LLM/搜索）
后端默认用本地模型，可改用自定义 OpenAI 兼容网关（示例为你提供的代理）：
```powershell
$env:LLM_PROVIDER="custom"
$env:LLM_BASE_URL="https://vip.theapi.top/v1"   # 需是 OpenAI 兼容接口，包含 /v1
$env:LLM_API_KEY="<你的密钥>"
$env:LLM_MODEL_ID="gpt-4o-mini"                 # 替换为网关支持的模型名

# 可选搜索与行为配置
$env:SEARCH_API="duckduckgo"    # advanced/duckduckgo/tavily/perplexity/searxng
$env:FETCH_FULL_PAGE="true"
$env:ENABLE_NOTES="true"
$env:NOTES_WORKSPACE="notes"
$env:PYTHONIOENCODING="utf-8"   # 避免 Windows 控制台编码报错
```

### 启动后端
```powershell
$env:PYTHONPATH="src"
.\\.venv310\\Scripts\\uvicorn.exe src.main:app --host 127.0.0.1 --port 8001 --reload
```
健康检查：`http://127.0.0.1:8001/healthz`

## 前端
在 `frontend` 目录：
```powershell
npm install

# 预览前指定后端地址
$env:VITE_API_BASE_URL="http://127.0.0.1:8001"
npm run preview -- --host --port 4173

# 开发模式
npm run dev -- --host --port 5173

# 生产构建
npm run build
```
构建产物位于 `frontend/dist`，可部署到任意静态服务器。

## API 速览
- `GET /healthz`：健康检查。
- `POST /research`：一次性返回报告。
- `POST /research/stream`：SSE 流式事件（前端已对接）。

请求体示例：
```json
{
  "topic": "多模态模型趋势",
  "search_api": "duckduckgo"
}
```

## 常见问题
- **WinError 10013 端口占用/权限**：更换端口（如 8001）并绑定 `127.0.0.1`。
- **GBK 编码错误**：设置 `PYTHONIOENCODING=utf-8`。
- **缺少 huggingface_hub**：`pip install huggingface_hub`。
- **Python 版本不符**：需 3.10+，建议新建 `.venv310`。

## 安全提示
- 不要把真实密钥提交到仓库或日志。
- 部署生产环境时改用环境变量或安全配置服务注入密钥，并启用 TLS。


