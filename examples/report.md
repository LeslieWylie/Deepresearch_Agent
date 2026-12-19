# 研究接口该选一次返回还是流式返回？

> 手写示例，依据本仓库的代码整理，展示报告模板和引用方式。没有调用模型或搜索服务。

## 背景概览

同一个问题可以交给两个接口。批处理脚本通常只需要最终报告，网页用户则希望知道当前正在查找哪些资料。

## 核心洞见

- 需要保存完整报告和任务清单时，选 `POST /research`。两个字段包含在同一份响应里。[任务 1](../backend/src/main.py)
- 需要显示研究进度时，选 `POST /research/stream`。页面可以先展示任务和来源，再展示报告。[任务 2](../frontend/src/App.vue)
- 两个接口接受相同的研究问题，调用方要分别处理完整 JSON 和事件流。[任务 1](../backend/src/main.py) · [任务 2](../frontend/src/services/api.ts)

## 证据与数据

| 观察点 | 一次返回 | 流式返回 |
| --- | --- | --- |
| 最终报告的位置 | `report_markdown` 字段 | `final_report` 事件的 `report` 字段 |
| 任务信息 | `todo_items` 数组 | `todo_list`、`task_status` 等事件 |
| 资料来源 | 任务中的 `sources_summary` | `sources` 事件 |

## 风险与挑战

接口代码说明了客户端何时能看到进度。要知道哪种方式能更早拿到完整报告，还需要在相同模型、搜索后端和问题下测量完成时间。这里没有这组数据。

## 参考来源

- 任务 1，核对[后端请求模型、响应字段](../backend/src/main.py)和[研究过程发出的事件](../backend/src/agent.py)。
- 任务 2，核对[前端事件解析](../frontend/src/services/api.ts)和[页面的事件处理](../frontend/src/App.vue)。
