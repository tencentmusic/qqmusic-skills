# Wenqu — 文曲作词（流式）

按用户给出的主题、曲风或已有草稿生成或改写歌词。

## 接口

**PATH：** `/wenqu/lyric`

**请求参数（`params`）：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `content` | string | 是 | 作词需求，不能为空，最多 5000 个字符。改写时带上原文和修改要求。 |

**调用示例：**

```bash
curl -N -X POST "${BaseUrl}/wenqu/lyric" \
  -H "Authorization: Bearer $QQMUSIC_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -d '{"params": {"content": "写一首关于夏夜的中文民谣，包含主歌和副歌"}, "comm": {"skill_version": "0.0.5"}}'
```

使用 `curl -N` 关闭输出缓冲；`comm.skill_version` 取 `SKILL.md` 顶部的版本号。

## 响应：SSE 流式

成功时返回 `Content-Type: text/event-stream`。每条正文事件的 `data:` 后只有一段正文，按 JSON 字符串编码，外层带双引号：

```text
data: "[主歌]\n"

data: "晚风沿着河岸走"

data: [DONE]

```

按空行分隔 SSE 事件。对每条正文的 `data:` 值做一次 JSON 解码即可得到文本。例如，`"[主歌]\n"` 解码后是 `[主歌]` 加一个换行。按顺序展示，保留原有空格和换行。

流式生成失败时，错误事件的 `data:` 是 JSON 对象：

```text
event: error
data: {"msg":"生成失败"}

```

- 解码后的正文中只要出现 `【生成失败】`，即使标记分散在多个分块中，也要将本次生成判为失败。继续原样展示正文，保留标记及其后的内容。即使随后收到 `[DONE]`，也不得将已返回的内容当作完整歌词。
- 收到 `event: error` 时立即停止读取，提示“生成失败”。
- 收到独立的 `data: [DONE]` 时停止读取，只有此前未判定失败才算生成完成。这个标记不带引号，无需按 JSON 解码。
- 如果在独立的 `data: [DONE]` 之前收到 `event: done` 或连接关闭，提示“生成未完成”；已判定失败的，保留失败结论。

失败或中断时保留已展示的部分歌词。如果请求直接返回普通 JSON 错误，按 `SKILL.md` 的错误字段处理。

## 工作流

1. 用户要求写歌词或修改现有歌词时，把主题、风格、限制和必要的上下文整理到 `content`；改写时带上要改的原文。
2. 调用接口，边接收边展示解码后的歌词片段。界面不支持增量展示时，按顺序合并后再展示。
3. 用户取消时关闭流。
