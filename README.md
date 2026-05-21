# WeChat Message Skills

把 WeMemory 的本地微信消息接口封装成可被本地 AI Agent 使用的 Skill，让 Codex、Claude Code、Hermes 等 Agent 能够直接读取、搜索和分析微信聊天记录。

本项目依赖 [WeMemory](https://wememory.toolwharf.com/zh)。你需要先安装并启动 WeMemory，打开目标微信数据库，然后在 WeMemory 中启用本地 HTTP 接口，即可微信无感的获取聊天记录。

## 能做什么

如果你正在使用 Codex、Claude Code、Hermes 或其他支持本地 skill / agent 配置的 AI Agent 框架，可以通过本项目让 Agent 微信无感的获得以下能力：

- 拉取微信消息
- 搜索聊天记录
- 总结微信群
- 过滤低价值闲聊
- 提取高价值信号
- 分析重点发言人
- 整理链接和文件
- 生成日报、周报、专题报告

适合投研、运营、销售、社群、知识管理、项目管理、信息分析等多领域玩家。

## 配置方式

### 1. 获取本地 URL 和 bearer token

在 WeMemory 中启用本地 HTTP 接口后，获得本地 URL 和 bearer token。

以下使用假设值演示：

```bash
WEMEMORY_URL=http://127.0.0.1:16789
WEMEMORY_TOKEN=123123123123123123123
```

把这两个值放进 AI Agent 的全局配置文件中。

#### Claude Code

配置文件：

```text
~/.claude/settings.json
```

配置内容：

```json
{
  "env": {
    "WEMEMORY_URL": "http://127.0.0.1:16789",
    "WEMEMORY_TOKEN": "123123123123123123123"
  }
}
```

#### Codex

配置文件：

```text
~/.codex/config.toml
```

配置内容：

```toml
[shell_environment_policy]
inherit = "all"

[shell_environment_policy.set]
WEMEMORY_URL = "http://127.0.0.1:16789"
WEMEMORY_TOKEN = "123123123123123123123"
```

如果你的 `~/.codex/config.toml` 中已经有 `[shell_environment_policy]` 或 `[shell_environment_policy.set]`，只需要把缺少的两行补进去，不要重复创建同名表。

### 2. 安装 Skill

将本项目的 `wechat-message/SKILL.md` 下载或复制到 AI Agent 的全局 skills 目录中。

#### Claude Code

推荐位置：

```text
~/.claude/skills/wechat-message/SKILL.md
```

#### Codex

推荐位置：

```text
~/.codex/skills/wechat-message/SKILL.md
```

安装后重启对应的 AI Agent，让它重新加载全局 skills。

## 使用方式

安装完成后，可以直接让 Agent 查询微信消息，例如：

```text
看一下股票群今天聊到了哪些股票和板块，大家是如何看待的
```

```text
总结一下所有的微信群，今天发生了哪些高价值的讨论，给我概要
```

```text
分析今天社群里的用户情绪和需求，官方如何做才能满足大家
```

```text
整理工作群过去一周的重要事项，按重要性排序
```

### 效果示例

从自然语言问题开始，让 Agent 直接分析微信 AI 群里的高质量话题：

![向 Agent 提问微信群高质量话题](assets/agent-prompt-ai-group-topics.png)

Agent 可以自动过滤闲聊，提炼群聊中的行业信号、重点判断和后续可执行事项：

![Agent 提炼微信群高价值话题](assets/agent-high-value-topic-summary.png)

也可以继续要求 Agent 把分析结果整理成邮件、日报、周报或专题报告：

![基于微信群分析生成图文邮件](assets/generated-email-topic-map.png)

## 注意事项

- WeMemory 必须处于运行状态，并且已经打开目标微信数据库。
- bearer token 不要提交到 Git，也不要发给不可信的人。
- 大范围拉取聊天记录时可能会比较慢，建议按日期、联系人、群聊或关键词缩小范围。

## 免责声明

本项目仅用于在用户本机环境中辅助读取和分析本人有权访问的微信聊天记录。使用者应自行确认数据来源、使用场景和分享范围符合相关法律法规、平台规则以及所在组织的隐私与合规要求。

请勿使用本项目获取、分析、传播未经授权的聊天记录或敏感信息。因使用本项目产生的任何数据安全、隐私、合规或法律风险，由使用者自行承担。

本项目不隶属于微信、腾讯或 WeMemory 官方，仅作为基于 WeMemory 本地 HTTP 接口的 AI Agent skill 示例。

## 改进 Skill

如果你感觉该 skill 不够好，可以自行修改 `wechat-message/SKILL.md`。

如果你有更好的 skill、提示词、工作流或适配方式，欢迎提交 PR。
