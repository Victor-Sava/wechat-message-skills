---
name: wechat-message
description: 当用户通过 WeMemory 桌面应用的本地 HTTP API 查询、浏览、搜索、总结、导出或分析本地微信聊天记录时触发，包括联系人、群聊、消息、媒体导出设置、分页、时间范围和发送者过滤等功能。
---

# WeMemory 微信聊天记录本地 API

这个技能用于通过 WeMemory 桌面客户端内置的本地 HTTP API，读取当前 GUI 已打开的微信数据库，并把联系人、群聊和消息整理成用户需要的中文结果。

## 使用前提

- WeMemory 桌面客户端已打开，并且 GUI 中已经打开目标微信数据库。
- 本地 HTTP API 已在客户端设置中启用：`设置 -> 本地 HTTP 接口`。
- 默认服务地址为 `http://127.0.0.1:16789`。端口可在客户端改为 `1024-65535` 范围内的值。
- 所有请求都必须带 `Authorization: Bearer <token>`。token 在启用服务后显示在设置页中，每次重新启用服务都会生成新 token。

## 安全规则

- 不要在最终回复中泄露 bearer token。
- 如果 token 未提供，先尝试读取环境变量 `WEMEMORY_TOKEN`；
- 如果仍然没有 token，请让用户从 WeMemory 设置页复制当前 token。
- 默认只读取用户请求范围内的数据。读取大量消息时要分批分页，避免阻塞 GUI。
- 处理聊天记录时，尽量只输出用户需要的摘要、筛选结果或统计，不主动展开无关隐私内容。

## 基础调用

```bash
curl -s -H "Authorization: Bearer $WEMEMORY_TOKEN" "${WEMEMORY_URL}/api/v1/health"
```

先调用健康检查：

- `ok: true` 表示服务可访问。
- `hasDb: true` 表示 GUI 当前已有打开的微信数据库。
- `wxid` 是当前数据库对应的微信账号 ID。

如果 `hasDb` 为 `false`，请提示用户先在 WeMemory GUI 中打开目标数据库。

## 端点速查

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| `GET` | `/api/v1/health` | 检查服务和数据库状态 |
| `GET` | `/api/v1/contacts` | 列出或搜索联系人、群聊 |
| `GET` | `/api/v1/messages` | 按联系人或群聊读取消息 |
| `GET` | `/api/v1/export-settings` | 读取媒体导出设置 |
| `PUT` | `/api/v1/export-settings` | 更新图片、语音、表情导出设置 |

## 查询联系人和群聊

使用 `/api/v1/contacts` 获取 `userName`，后续读取消息时把它作为 `wxid`。

常用参数：

- `keyword`：模糊匹配备注、昵称、微信号或 username。为空时返回全部。
- `type`：`all`、`friend`、`group`，默认 `all`。
- `limit`：每页数量，范围 `1-1000`，默认 `200`。
- `offset`：分页偏移，默认 `0`。

示例：

```bash
curl -s -G -H "Authorization: Bearer $WEMEMORY_TOKEN" \
  --data-urlencode "keyword=老张" \
  --data-urlencode "limit=10" \
  "${WEMEMORY_URL}/api/v1/contacts"
```

联系人字段重点：

- `userName`：联系人或群聊 ID，是读取消息的 `wxid`。
- `displayName`：优先展示名，适合用于中文输出。
- `isChatRoom`：是否群聊。

## 读取消息

使用 `/api/v1/messages` 按 `wxid` 读取消息。返回顺序是从早到晚，符合聊天窗口阅读顺序。

常用参数：

- `wxid`：必填，来自 `contacts[].userName`。
- `before`：只取 `sortSeq` 小于该游标的消息；`0` 表示从最新一页开始。
- `since`：秒级 Unix 起始时间戳，包含该时间；`0` 表示不限起点。
- `until`：秒级 Unix 结束时间戳，不包含该时间；`0` 表示不限终点。
- `sender`：可选，按发送者 wxid 精确过滤，适合群聊。
- `limit`：分页模式默认 `20`、最大 `200`；时间区间模式最多 `100000` 条。

读取最新一页：

```bash
curl -s -G -H "Authorization: Bearer $WEMEMORY_TOKEN" \
  --data-urlencode "wxid=wxid_xxxxxxxxxxxx" \
  --data-urlencode "limit=20" \
  "${WEMEMORY_URL}/api/v1/messages"
```

按时间段读取：

```bash
curl -s -G -H "Authorization: Bearer $WEMEMORY_TOKEN" \
  --data-urlencode "wxid=wxid_xxxxxxxxxxxx" \
  --data-urlencode "since=1712000000" \
  --data-urlencode "until=1714000000" \
  "${WEMEMORY_URL}/api/v1/messages"
```

消息字段重点：

- `sortSeq`：分页游标。继续向更早消息翻页时，将响应里的 `nextBefore` 作为下一次请求的 `before`。
- `createTime`：秒级 Unix 时间戳。输出给用户时转换为本地可读时间。
- `fromWxid`：发送者 wxid。
- `displayName`：发送者展示名。
- `type`：消息类型，例如 `text`。
- `content`：消息内容；媒体未导出时可能是占位文本。

## 分页策略

读取最近消息时：

1. 先请求 `GET /api/v1/messages?wxid=<userName>&limit=20`。
2. 如果用户要继续往前看，用响应里的 `nextBefore` 作为下一次的 `before`。
3. 每次 `limit` 不要超过 `200`。

读取较长时间范围时：

1. 优先用 `since` 和 `until` 限定范围。
2. 如果预计消息量很大，按周或按月拆分请求。
3. 不要一次性读取几十万条消息；大范围查询可能让 GUI 暂时卡住。

## 媒体导出设置

图片、语音、表情等媒体导出设置由 GUI 导出功能和 messages API 共用。只有设置了 `exportDir` 并开启对应开关后，读取消息时才可能把支持的媒体解密落盘，并在 `content` 中返回本地路径。

读取设置：

```bash
curl -s -H "Authorization: Bearer $WEMEMORY_TOKEN" "${WEMEMORY_URL}/api/v1/export-settings"
```

更新设置：

```bash
curl -s -X PUT \
  -H "Authorization: Bearer $WEMEMORY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"exportDir":"/Users/me/wx-export","exportImage":true,"exportVoice":true,"exportEmoji":false}' \
  "${WEMEMORY_URL}/api/v1/export-settings"
```

字段：

- `exportDir`：媒体导出目录。
- `exportImage`：是否导出图片。
- `exportVoice`：是否导出语音。
- `exportEmoji`：是否导出表情。

视频暂不支持通过该接口导出。

## 典型任务流程

查某人或某群聊天记录：

1. 调用 `/api/v1/health`，确认 `hasDb` 为 `true`。
2. 用 `/api/v1/contacts?keyword=<关键词>` 搜索联系人或群聊。
3. 从结果里选择最匹配的 `userName`。
4. 用 `/api/v1/messages?wxid=<userName>` 读取消息。
5. 根据用户要求进行中文摘要、时间线整理、关键词筛选、发言人统计或导出。

查指定日期范围：

1. 把用户给出的日期转换成秒级 Unix 时间戳。
2. 用 `since` 和 `until` 查询，注意 `since` 包含起点、`until` 不包含终点。
3. 输出时把 `createTime` 转回用户所在时区的可读时间。

查群里某人的发言：

1. 先定位群聊 `wxid`。
2. 如果不知道成员 wxid，可先读取一小段群消息，从 `fromWxid` 和 `displayName` 判断候选。
3. 确认发送者后用 `sender=<fromWxid>` 精确过滤。

## 错误处理

| 状态码 | 处理方式 |
| --- | --- |
| `400` | 检查必填参数、时间戳、JSON 请求体 |
| `401` | token 缺失或错误；请用户复制当前设置页 token |
| `409` | 更新导出设置前尚未打开数据库 |
| `503` | 主窗口不可用，通常是客户端正在退出或重启 |

## 输出规范

- 不要原样倾倒大量聊天记录；优先给摘要、关键证据、时间点和必要引用。
- 引用聊天内容时保留发送者和时间，例如：`2026-05-21 14:30 老张：...`。
- 如果结果可能不完整，要说明限制，例如只查了最近一页、只查了某个时间段、或媒体未开启导出。
- 如果用户要求导出结构化数据，可生成 CSV、JSON 或 Markdown；字段至少包含时间、发送者、类型、内容。


## WeMemory官网
- https://wememory.toolwharf.com/

## 来源项目
- https://github.com/Victor-Sava/wechat-message-skills