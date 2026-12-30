<h1 align="center">WhatsApp for TRAE · 在 TRAE（字节跳动）中使用 WhatsApp</h1>

<p align="center">
  <strong>通过 Wapliss 托管的 MCP 服务器，让 TRAE（字节跳动）读取、总结并在你确认后回复你自己的 WhatsApp 消息。</strong><br />
  无需部署服务器，扫码关联 WhatsApp，粘贴一个地址即可。适合用 WhatsApp 对接海外客户的外贸和跨境电商团队。
</p>

<p align="center">
  <a href="https://wapliss.com/?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-for-trae">官网</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#可用工具">可用工具</a> ·
  <a href="#常见问题">常见问题</a> ·
  <a href="#english">English</a>
</p>

---

## 为什么用它

- **用中文管理海外客户的 WhatsApp。** 让 AI 把阿拉伯语、西班牙语、葡萄牙语、英语等客户消息总结并翻译成中文，再用客户的语言起草回复。
- **不漏询盘。** 一句话找出今天谁发来询价、谁还没回复、哪个群在讨论什么。
- **语音和图片也能看懂。** 客户发来的语音消息会转成文字，图片会附带描述和可见文字（如型号、价格）。
- **发送前一定先确认。** 所有发送操作都需要你同意，不支持群发，也不会自动回复。
- **免费开始。** 免费版无需绑卡。

| | |
| --- | --- |
| MCP 服务器地址 | `https://wapliss.com/mcp/v1` |
| 传输方式 | Streamable HTTP（远程 MCP）|
| 授权 | 个人 API 密钥（`Authorization: Bearer wp_live_…`）|
| 客户端 | TRAE（字节跳动） |

## 快速开始

1. 在 [wapliss.com](https://wapliss.com/?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-for-trae) 注册免费账户。
2. 关联 WhatsApp：在手机上打开 **WhatsApp → 设置 → 已关联的设备 → 关联新设备**，扫描 [wapliss.com/app/connect](https://wapliss.com/app/connect) 上显示的二维码（请用另一块屏幕显示二维码）。
3. 在 TRAE（字节跳动）中添加 Wapliss（见下方）。
4. 试试：「帮我看看最新的 WhatsApp 消息。」

### 在 TRAE（字节跳动）中添加 Wapliss

1. 在 Wapliss 控制台 [API 页面](https://wapliss.com/app/api)创建个人 API 密钥（形如 `wp_live_…`）。
2. 打开 TRAE：右上角 **设置 → MCP → 手动添加（Add Manually）**。
3. 粘贴以下配置并把密钥替换成你自己的：

```json
{
  "mcpServers": {
    "wapliss": {
      "url": "https://wapliss.com/mcp/v1",
      "headers": { "Authorization": "Bearer wp_live_你的密钥" }
    }
  }
}
```

4. 保存后确认 `wapliss` 显示为已连接，在智能体（Builder / SOLO）对话中即可使用。

> 也可以使用项目级配置文件 `.trae/mcp.json`（需在设置中开启 “Enable Project MCP”）。请勿把含有密钥的配置提交到公开仓库。

配置文件示例：[`mcp.json`](mcp.json)（TRAE 手动添加 MCP 的配置示例（请替换为你自己的密钥））。客户端官方文档：https://docs.trae.ai/

## 可用工具

| 类别 | 工具 | 作用 |
| --- | --- | --- |
| 聊天 | `get_chats`、`get_chat_history`、`get_message` | 列出和搜索会话，按顺序读取私聊或群组，打开单条消息 |
| 最新动态 | `get_last_incoming_messages`、`get_last_outgoing_messages` | 查看最近收到或发出的消息 |
| 群组 | `get_group` | 群名称、简介、管理员和成员 |
| 发送 | `send_text_message`、`send_image`、`send_document`、`send_audio`、`send_video`、`send_location`、`send_contact`、`send_poll`、`forward_messages` | 发送文字、图片、文件（如报价单 PDF）、位置、名片、投票和转发 |
| 回复与管理 | `reply_message`、`send_reaction`、`edit_message`、`delete_message`、`mark_read`、`set_typing` | 引用回复、表情回应、编辑自己发送的文字（15 分钟内）、为所有人删除自己的消息、标记已读、显示“正在输入” |
| 账户 | `get_account_status` | 套餐、已关联号码、今日用量 |

所有发送和删除消息的工具都标记为需要确认（destructive），助手在操作前会先征求你的同意；Wapliss 不支持群发。收到的语音消息（最长 10 分钟）会自动转成文字，图片会附带简短描述和可见文字。

## 示例指令

- 「总结今天海外客户在 WhatsApp 上的询盘，列出需要报价的客户和产品。」
- 「把 Ahmed 发来的语音消息转成文字，翻译成中文，并告诉我他要什么。」
- 「读一下我和 Maria 最近 20 条消息，用西班牙语起草回复确认交期，发送前先给我看。」
- 「哪些客户这周给我发了消息但我还没回复？」
- 「把报价单 https://example.com/quote.pdf 发给 Laura，附言：Quotation as requested。」
- 「总结一下展会客户群里大家在问什么。」

更多中英文指令：[whatsapp-ai-prompts](https://github.com/wapliss/whatsapp-ai-prompts)。

## 套餐

| | 免费版 | Pro |
| --- | --- | --- |
| 价格 | US$ 0，无需绑卡 | 每月 US$ 7 或每年 US$ 70 |
| AI 可读取的聊天 | 3 个（由你选择）| 全部 |
| AI 可读取的历史 | 最近 30 天 | 全部已同步历史 |
| AI 每日读取 | 200 次 | 无每日上限（每分钟 120 次调用）|
| 完整文件（图片、文档、语音）| 每周 10 个 | 包含 |
| AI 每日发送 | 100 条，最多 3 个联系人 | 每个号码 2,000 条 |
| 每个号码的新联系人 | — | 每小时 30 个，每天 100 个 |
| 额外 WhatsApp 号码 | — | 每个每月 US$ 5 或每年 US$ 50 |

新联系人指从未给该号码发过消息的人。此上限用于降低号码被 WhatsApp 限制的风险；回复、已有会话和群组不计入。

详情：[wapliss.com/pricing](https://wapliss.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-for-trae)。

## 常见问题

**Wapliss 是 WhatsApp 官方产品吗？**
不是。Wapliss 与 WhatsApp 或 Meta 没有关联，它像 WhatsApp Web 一样以“已关联设备”的方式连接你自己的账号，并非 Meta 官方 WhatsApp Business API。请只用于你自己的对话，遵守 WhatsApp 条款，不要用于营销群发。

**需要 WhatsApp Business API 吗？**
不需要。普通 WhatsApp 或 WhatsApp Business App 账号即可，不需要 Meta 开发者账号、消息模板或按会话付费。

**在中国大陆能用吗？**
WhatsApp 本身需要能访问国际网络的环境。只要你的电脑和手机能正常使用 WhatsApp，并能访问 `wapliss.com`，就可以使用。

**手机需要一直在线吗？**
不需要。和 WhatsApp Web 一样，手机短时间离线时已关联设备仍可工作；如果 WhatsApp 关闭了会话，Wapliss 会发邮件提醒你重新关联。

**安全吗？**
助手只能访问你授权的号码，你可以随时在控制台撤销授权，或在 WhatsApp「已关联的设备」中移除 Wapliss。会话凭据加密存储（AES-256-GCM）。详见 [安全与隐私](https://wapliss.com/security)。

## 相关仓库

- [wapliss](https://github.com/wapliss/wapliss)：主仓库，全部客户端、工具说明与常见问题
- [whatsapp-for-deepseek](https://github.com/wapliss/whatsapp-for-deepseek) · [whatsapp-for-qwen](https://github.com/wapliss/whatsapp-for-qwen) · [whatsapp-for-kimi](https://github.com/wapliss/whatsapp-for-kimi) · [whatsapp-for-trae](https://github.com/wapliss/whatsapp-for-trae) · [whatsapp-for-codebuddy](https://github.com/wapliss/whatsapp-for-codebuddy) · [whatsapp-for-cherry-studio](https://github.com/wapliss/whatsapp-for-cherry-studio)
- [whatsapp-mcp-guide](https://github.com/wapliss/whatsapp-mcp-guide)：WhatsApp 接入 AI 助手的方案对比与安全清单

---

## English

**WhatsApp for TRAE.** Connect your own WhatsApp to TRAE with [Wapliss](https://wapliss.com/?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-for-trae), a hosted WhatsApp MCP server (`https://wapliss.com/mcp/v1`, Streamable HTTP). Read and summarize chats and groups, transcribe voice notes, translate customer messages and draft replies; sending always requires your confirmation and there is no bulk messaging. Free plan, no credit card.

Create a personal API key in the Wapliss dashboard ([API section](https://wapliss.com/app/api)), then in TRAE open **Settings → MCP → Add Manually** and paste:

```json
{"mcpServers": {"wapliss": {"url": "https://wapliss.com/mcp/v1", "headers": {"Authorization": "Bearer wp_live_…"}}}}
```

Full tool list, plans and FAQ: [wapliss/wapliss](https://github.com/wapliss/wapliss).

Wapliss is a product of NetDigitalTech LLC (USA). WhatsApp is a trademark of WhatsApp LLC. Wapliss is not affiliated with WhatsApp or Meta. Support: commerce@netdigitaltech.com.
