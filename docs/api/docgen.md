# 文档生成接口

用一段 Python 代码直接生成可下载的 Word（`.docx`）或 PowerPoint（`.pptx`）文件。服务端在隔离沙箱中执行代码，校验产物后用签名链接返回；生成成功收取 5 积分，失败不收费。

::: tip 与网页端文档生成的区别
网页端 AI 聊天里的「文档生成」由模型根据需求编写排版代码；这里由调用方直接提交代码，适合已有模板、批处理或系统集成场景。两者共用同一套沙箱、文件校验与下载目录。
:::

## 认证

需要登录 Token 或开发者 API Key，二选一：

```http
Authorization: Bearer <登录 Token>
Authorization: Bearer sk-xxxxxxxxxxxxxxxx
```

- 登录 Token 由登录接口获取，与网页端共用账号和积分。
- `sk-` 开头的 Key 在「AI 聊天 → 开发者面板」创建，消耗计入同一账号的积分，并出现在开发者月度统计中。
- 调用前需要已开启 AI 服务；未开启会返回 `403 ai_service_disabled`。
- 接口已排除 CSRF 校验，无需额外传 CSRF Token。

## 生成文件

```http
POST /api/ai/v1/docgen
Content-Type: application/json
Authorization: Bearer <Token 或 sk- Key>
```

### 请求参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| code | string | 是 | 要执行的 Python 代码，UTF-8，上限 200 KB |
| format | string | 是 | `docx` 或 `pptx`；也兼容 `word` / `ppt` 写法 |
| filename | string | 否 | 输出文件名，不含路径；会清洗非法字符并补齐扩展名。省略时使用「文档.docx」或「演示文稿.pptx」 |
| title | string | 否 | 文件名缺省时的回退标题，最多 200 字符 |
| stream | boolean | 否 | `true` 时返回 SSE 进度流；默认 `false`，同步返回 JSON |

`format` 传 `auto` 时会按 `filename` 的扩展名判断；两者都没有明确格式时返回 `400 invalid_format`。

### 代码约定

代码在独立子进程中执行，必须把最终文件保存到预置变量 `OUTPUT_PATH`：

```python
from docx import Document

doc = Document()
doc.add_heading("季度复盘", level=1)
doc.add_paragraph("正文内容……")
doc.save(OUTPUT_PATH)
```

```python
from pptx import Presentation
from pptx.util import Inches

prs = Presentation()
prs.slide_width = Inches(13.333)
prs.slide_height = Inches(7.5)
slide = prs.slides.add_slide(prs.slide_layouts[6])
box = slide.shapes.add_textbox(Inches(0.6), Inches(0.6), Inches(12), Inches(1))
box.text_frame.text = "季度复盘"
prs.save(OUTPUT_PATH)
```

执行环境与限制：

- Python 3.8+，已安装 `python-docx 1.2.0` 与 `python-pptx 1.0.2`。
- 只允许导入：`docx`、`pptx`、`os`（仅 `os.path` 的路径函数）、`math`、`datetime`、`re`、`textwrap`。
- 禁止联网、读取服务器文件、启动子进程、使用 `eval` / `exec` / `compile` / `open` 等；代码必须同步执行，不能使用 async/await。
- 默认单次执行上限 120 秒（可用 `DOCGEN_EXEC_TIMEOUT` 调整），内存上限 1.5 GB；产物上限 100 MB。
- 代码只能写入本次任务的临时目录；只有保存到 `OUTPUT_PATH` 的文件会被发布。
- 生成环境没有图片素材，也不允许联网下载图片；数据请用表格或原生图表表达。
- 代码执行失败、超时或产物校验失败时不扣积分，错误信息会截断后放在 `error.detail` 中返回。

### 成功响应

```json
{
  "success": true,
  "data": {
    "format": "docx",
    "filename": "季度复盘.docx",
    "size": 34567,
    "download_url": "https://jingdu.org/api/ai/v1/docgen/download/eyJzdG9yZWQiOiI...",
    "expires_at": "2026-11-22T13:05:00Z",
    "expires_in": 86400,
    "cost": 5,
    "additional_cost": 5,
    "new_balance": 95,
    "return_amount": 0,
    "execution_ms": 1234,
    "model": "docgen",
    "usage": {
      "input_tokens": 0,
      "output_tokens": 0
    }
  }
}
```

| 字段 | 说明 |
|------|------|
| download_url | 签名下载链接，24 小时内有效，无需再次登录 |
| expires_at | 链接过期时间（UTC，ISO 8601） |
| cost | 本次实际扣除的积分（成功生成的文件生成费） |
| additional_cost | 其中的文件生成费，与 `cost` 相同 |
| new_balance | 扣费后的 AI 积分余额 |
| return_amount | 兼容字段，固定为 0（等级返还已下线） |
| quota_covered | 本次由每 8 小时额度抵扣的积分 |
| credits_charged | 本次从 AI 积分余额扣减的积分 |
| execution_ms | 服务端执行耗时（毫秒） |
| model | 计费归类标识，固定为 `docgen` |
| usage | 本接口不调用大模型，token 恒为 0 |

下载链接是签名凭证，拿到链接的人都可以下载；请像对待临时文件一样保管，不要公开分享。

### 失败响应

```json
{
  "success": false,
  "error": {
    "code": "execution_failed",
    "message": "代码执行失败（退出码 1）",
    "detail": "Traceback (most recent call last): ..."
  },
  "data": {
    "cost": 0
  }
}
```

常见错误：

| HTTP | code | 说明 |
|------|------|------|
| 400 | invalid_request | 请求体不是 JSON 对象，或字段类型不正确 |
| 400 | invalid_format | 格式缺失或不支持 |
| 400 / 422 | invalid_code | 代码为空、语法错误或使用了禁止的语法/模块 |
| 401 | missing_authorization / invalid_authentication / invalid_dev_key | 未提供或无效的 Token / Key |
| 402 | insufficient_credits | 余额不足 5 积分 |
| 402 | billing_failed | 文件已生成，但扣费失败（文件会被删除） |
| 403 | ai_service_disabled | 尚未开启 AI 服务 |
| 409 / 429 | busy | 已有生成任务在运行，或排队超时 |
| 413 | request_too_large | 请求体超过代码上限 |
| 422 | execution_failed | 代码运行报错 |
| 422 | artifact_invalid | 代码结束但没有生成合法文件 |
| 429 | rate_limited | 超过每分钟请求上限 |
| 500 | artifact_publish_failed | 产物保存失败 |
| 500 | download_sign_failed | 下载链接签名失败（文件会被删除） |
| 500 | server_error | 服务端异常 |
| 503 | docgen_api_disabled | 接口维护中 |
| 504 | execution_timeout | 代码执行超时 |

## 流式进度

请求体加 `"stream": true` 后返回 SSE：

```text
data: {"doc_status":{"phase":"queued","message":"正在准备文档生成..."}}

data: {"doc_status":{"phase":"executing","message":"正在沙箱中执行代码..."}}

data: {"done":true,"success":true,"data":{"format":"docx","filename":"季度复盘.docx",...}}

data: [DONE]
```

- 执行期间每 8 秒发送一次心跳，避免反向代理提前断开。
- 最终事件与同步接口的响应体一致；失败时 `done: true`、`success: false`，并带 `error`。
- 客户端断开连接时，服务端会尝试终止本次代码执行。

## 调用示例

### 同步生成并下载

```python
import requests

code = """
from docx import Document

doc = Document()
doc.add_heading("季度复盘", level=1)
doc.add_paragraph("本季度重点完成了三项工作。")
doc.save(OUTPUT_PATH)
"""

resp = requests.post(
    "https://jingdu.org/api/ai/v1/docgen",
    headers={
        "Authorization": "Bearer sk-xxxxxxxxxxxxxxxx",
        "User-Agent": "JingDu-DocGen-Example/1.0",
    },
    json={
        "format": "docx",
        "filename": "季度复盘.docx",
        "code": code,
    },
    timeout=180,
)
payload = resp.json()
if not payload.get("success"):
    raise SystemExit(payload)

info = payload["data"]
file_resp = requests.get(
    info["download_url"],
    headers={"User-Agent": "JingDu-DocGen-Example/1.0"},
    timeout=60,
)
file_resp.raise_for_status()
with open(info["filename"], "wb") as handle:
    handle.write(file_resp.content)
print("已保存", info["filename"], info["size"], "字节，消耗", info["cost"], "积分")
```

### 读取 SSE 进度

```python
import json
import requests

ppt_code = """
from pptx import Presentation
from pptx.util import Inches

prs = Presentation()
prs.slide_width = Inches(13.333)
prs.slide_height = Inches(7.5)
slide = prs.slides.add_slide(prs.slide_layouts[6])
box = slide.shapes.add_textbox(Inches(0.6), Inches(0.6), Inches(12), Inches(1))
box.text_frame.text = "季度汇报"
prs.save(OUTPUT_PATH)
"""

resp = requests.post(
    "https://jingdu.org/api/ai/v1/docgen",
    headers={
        "Authorization": "Bearer <登录 Token>",
        "User-Agent": "JingDu-DocGen-Example/1.0",
    },
    json={"format": "pptx", "filename": "汇报.pptx", "code": ppt_code, "stream": True},
    stream=True,
    timeout=180,
)
for line in resp.iter_lines(decode_unicode=True):
    if not line or not line.startswith("data: "):
        continue
    data = line[6:]
    if data == "[DONE]":
        break
    event = json.loads(data)
    print(event)
```

## 计费与配额

- 文件生成成功后在 token 费用之外收取 **5 积分** 文件生成费；本接口不调用大模型，实际只收这 5 积分。
- 代码失败、超时、产物不合法或扣费失败都不收取文件生成费。
- 请求开始时额度与余额合计必须不少于 5 积分；额度先用，超额才扣余额。
- 每个用户同时只能有 1 个文档生成任务（网页端与 API 共用并发额度），排队超过 30 秒返回 `busy`。
- 默认每个用户每分钟最多 6 次请求，可通过环境变量 `DOCGEN_API_RATE_PER_MINUTE` 调整；使用开发者 Key 时还会按 Key 自身配置的每分钟上限限流，以较严格者为准。
- 服务端可通过环境变量 `DOCGEN_API_ENABLED=false` 临时关闭本接口（返回 `503 docgen_api_disabled`）。
- 触发限流（`429`）时，响应头会带 `Retry-After: 60`，建议客户端按该时间退避后重试。
- 文件在服务器保留 1 天，过期后下载链接和文件都会失效；请生成后及时下载。
- 本接口的文件生成费会出现在「AI 成本仪表盘」的请求明细中，来源显示为「文档生成 API」。

## 相关接口

- [DeepSeek 代理](/api/deepseek)：同一套 Token / 开发者 Key 认证与 AI 积分账户。
- [AI 聊天](/features/ai-chat)：网页端文档生成的用法与计费说明。
