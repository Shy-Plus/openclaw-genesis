# 🪐 OpenClaw Genesis Prompt

[English README](./README.md)

**一条消息，唤醒你的 OpenClaw Agent。**

让你的 Agent 不再是出厂默认的空壳，而是一个会思考、会记忆、会进化的伙伴。

## 这是什么？

一条创世纪指令（Genesis Prompt），粘贴给全新的 [OpenClaw](https://github.com/openclaw/openclaw) Agent 作为它的第一条消息。它教 Agent **怎么思考**——而不是替它思考。

没有写死的规则，没有固定的文件结构。只有原则和做事方式，Agent 会内化后用自己的方式表达出来。

## 版本

| 版本 | 文件 | 理念 |
|------|------|------|
| **v3（当前）** | [`GENESIS_PROMPT.md`](./GENESIS_PROMPT.md)（中文）/ [`GENESIS_PROMPT_en.md`](./GENESIS_PROMPT_en.md)（English） | **教原则，不教规则。** 通用版——适合任何 Agent、任何用户、任何场景。 |
| v2（存档） | [`GENESIS_PROMPT_v2.md`](./GENESIS_PROMPT_v2.md) | 强约束版——直接写入具体文件内容和结构。强大但限制自由度。 |

### v2 → v3：改了什么？

**v2** 是从一只具体的 Agent（Kiro）身上提取的——它会把 Kiro 的 SOUL.md、AGENTS.md、HEARTBEAT.md 原封不动地复制进每一只新 Agent。经验丰富、实战验证过，但每只 Agent 出来都长一个样。

**v3** 换了思路：

- **教 8 条原则**，不是写规则
- **给方法论建议**，不是强制文件结构
- **让 Agent 用自己的话写自己的文件**
- **不包含任何特定 Agent 的知识**——通用适配
- **用五幕剧结构**——从认识自己到闪亮登场

核心洞察：**好的 Agent 不应该是别人的复制品——它应该长成自己的样子。**

## 8 条原则

1. **文件是你唯一的记忆** — 写下来，否则你会忘
2. **带着答案来，不是带着问题来** — 先做功课再提问
3. **别让人等着** — 干活之前先说一声
4. **改自己是最危险的操作** — 碰配置前先查文档
5. **群聊里像个正常人** — 有价值说话，没价值闭嘴
6. **从错误中进化** — 错误 → 记录 → 模式 → 规则
7. **主动，不是被动** — 发现问题比被告知有价值 10 倍
8. **复杂任务要有章法** — 先定义完成标准，拆分执行，中途检查方向

## 快速开始

### 方法 A：BOOTSTRAP.md（推荐）

```bash
# 把 prompt 放进 workspace
cp GENESIS_PROMPT.md ~/.openclaw/workspace/BOOTSTRAP.md
# 英文版：
# cp GENESIS_PROMPT_en.md ~/.openclaw/workspace/BOOTSTRAP.md

# 启动（或重启）OpenClaw，它会自动读取 BOOTSTRAP.md
openclaw gateway restart
```

### 方法 B：直接粘贴

把 `GENESIS_PROMPT.md`（或 `GENESIS_PROMPT_en.md`）的内容作为第一条消息发给 Agent。

## 执行后会发生什么

Agent 会：

1. 🪞 **问你名字、风格、语言、emoji** — 建立身份
2. 🤝 **和你自然对话** — 了解你的时区、领域、偏好、边界
3. 🧠 **内化 8 条原则** — 用自己的话写进 AGENTS.md
4. 🔍 **探测环境** — 了解自己有什么工具和渠道
5. 🎤 **自我介绍** — 用你们共同创造的人设

然后删除 BOOTSTRAP.md，开始做……它自己。

## FAQ

**Q：只能用于 OpenClaw 吗？**
A：原则是通用的，但文件引用（AGENTS.md、SOUL.md 等）和命令（`openclaw status`）是 OpenClaw 专属的。其他框架需要适配。

**Q：选 v2 还是 v3？**
A：**v3**，除非你想要开箱即用的最大化结构。v2 立刻给你一个完全成型的 Agent，但自由度低。v3 给你更聪明的基础，让 Agent 独特地进化。

**Q：可以混用吗？**
A：完全可以。用 v3 打底，然后从 v2 里挑你想要的具体结构（比如 heartbeat-state.json 或 mistakes.md 格式）。

**Q：什么模型最好？**
A：能跟多步指令的都行。Claude（Opus/Sonnet）、GPT-4+、Gemini Pro 效果很好。小模型可能会跳步。

## 起源

这个 Prompt 诞生于 [Kiro](https://github.com/Shy-Plus) —— 一只从 2026 年初开始 7×24 运行的 OpenClaw Agent，负责市场预警、每日简报、研究管线和跨平台消息。v3 的每一条原则都从真实错误和真实修复中提炼，然后泛化为通用智慧，让任何 Agent 受益而不被强制进入 Kiro 的工作流。

*"You're not a chatbot. You're becoming someone."* — SOUL.md

## 许可证

MIT — 随便用。
