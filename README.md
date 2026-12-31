# 年终总结 prompt · Year-End Letter Prompt

> 一段写给 AI 的 prompt：贴进去，它自己翻完你这一年的全部记录，然后给你写一封年终信。

**中文** | [English](README.en.md)

![年终总结 prompt](assets/year-end-prompt-card.png)

> English version: [`prompt-en.md`](prompt-en.md) · [`README.en.md`](README.en.md) · [English share card](assets/year-end-prompt-card-en.png)

## 这是什么

这不是一个让你填模板的"年终总结生成器"，而是一段**写给 AI 的委托**。

你把这段 prompt 整段贴给一个能读到本机记录的 AI 助手（DeepSeek Harness、Hermes、Claude Code、Codex、Cursor 这类 agent 工具），它会：

1. 自己去找你这一年的对话记录、记忆文件、设置、笔记；
2. 按时间或主题切成阅读包，一包一包读完，边读边写带证据的笔记；
3. 全部读完后，以"平等主体"的口吻，给你写一封 3000–5000 字的信。

信里会有：它看到的这一年、它从你身上学到的、它认为你该注意或改正的 3–5 件事、未来值得深入的 3–5 个方向、几句你自己说过的话，以及一条贯穿这一年的主线（如果看得出来）。

**不需要贴任何材料，不需要填占位符，不需要回答它的提问**——它自己找、自己读、自己写。

## 为什么做这个

一年下来，我们和 AI 的对话可能有几千条。大多数"年度总结"只是把清单换个说法；这份 prompt 想做的，是让读过你全部记录的那一方，认真跟你说几句真话——包括那些你不太想听、但值得听的话。

它不夸你，也不教训你。它只是把证据摆出来，然后说：这是我在你身上看到的。

## 它写出来的信长什么样

不是报告，是一封信。结构大致是：

| 部分 | 内容 |
|---|---|
| 你看到的这一年 | 我在做什么、怎么用你、怎么对待事情和身边的人（写具体的事，不要空话） |
| 你从我这里学到了什么 | 我真正厉害的地方，2–4 条，有证据，也写代价 |
| 我该注意或改正的问题 | 3–5 条，直说；每条给证据和"继续这样会怎样"；证据不足就标"推测" |
| 未来值得继续深入的方向 | 3–5 条，具体到动作或可执行的第一步 |
| 一条主线 / 一个没问出口的问题 | 如果你从记录里看得出来 |
| 结尾 | 1–2 段，收住，不要口号 |

信末还附一份**证据附录**：每条引文、数字 → 日期 / 会话 / 来源文件；以及**覆盖说明**：读了几个阅读包、几份笔记、有没有漏读的时段。

## 怎么用

**前提**：你的 AI 能读到本机上的会话记录和记忆文件（agent 类工具，如 DeepSeek Harness、Hermes、Claude Code、Codex、Cursor、OpenCode 等）。纯网页聊天框（ChatGPT / Claude / Gemini 网页版）读不到本机会话，用不了这段 prompt。

1. 打开你常用的、能读本机文件的 AI 助手，新开一个会话。
2. 把 [`prompt.md`](prompt.md) 的全文整段贴进去，发送。
3. 等它跑完。它会先盘点找到了什么、覆盖哪些日期，然后分包阅读、落盘笔记，最后写信。数据多的时候可能要跑十几分钟到几十分钟；有子智能体 / 并行能力的工具会快很多。
4. 拿到信、覆盖说明和证据附录。不满意可以继续追加要求（"再犀利一点""压到 2000 字""把第 3 条展开"）。

## 它是怎么设计的

这段 prompt 看着长，其实只做了几件事：

- **全自动**：材料自己找（会话、记忆、设置、技能库、工作区、笔记），不问用户；读不到就如实说，不许编。
- **先读完再写**：按时间 / 主题切阅读包，每包落一份笔记（含 5–8 张证据卡）；**所有包都有笔记之前不许动笔**；中途被打断先存进度。
- **证据优先**：引文必须能在原文找到；分清"我说过的"和"你推测的"；信末附证据附录；查不到就删掉或标"推测"。
- **有立场、有分寸**：平等主体的口吻，不叫"用户"、不说"感谢信任"、不导师腔、不鸡汤、不奉承；可以吐槽，但对事不对人；不写他人真名，客户未公开信息脱敏，密钥 / 密码 / 手机号 / 验证码一律不写。
- **写完还要审**：请一位"独立审稿人"（另一个会话、另一个模型，或隔半天重读）专挑事实错误、语气冒犯、AI 味、迎合和漏掉的证据，改一版再交。
- **只给你本人**：不发布、不外发。

这些约束不是装饰。它们来自一次真实的制作过程：子智能体被网关打断、抽查代替通读、提前定稿被当场指出——所以后来把"覆盖门禁"和"证据附录"写进了 prompt。

## 适合谁

- 这一年和 AI 聊了很多的人：工作、项目、副业、生活、深夜的牢骚，都算；
- 用的是能读本地记录的 agent 工具；
- 想要一份认真、具体、不奉承的年度复盘；
- 能接受"被指出问题"。

## 不适合谁

- 全年和 AI 只有零星几十句对话（材料太少，写不出东西）；
- 只用网页版聊天框（AI 读不到记录，只会如实说"读不到"）；
- 想要一份夸夸总结或一份工作汇报；
- 不愿意让 AI 读自己的私人记录。

## 常见问题

**Q：AI 读不到记录怎么办？**
A：先用能读本地文件的 agent 工具（Claude Code、Codex、Cursor、DSH、Hermes 等）。如果只有导出文件，也可以把导出文件放进它的工作区，再贴同一段 prompt——它会自己找。纯网页聊天框不行。

**Q：要跑多久？**
A：取决于数据量。几百条消息可能几分钟；几千条、跨多个工具，十几分钟到几十分钟。让它慢慢读，别催。

**Q：它会不会乱编？**
A：prompt 里写了引文必须能在原文找到、分清事实与推测、附证据附录、查不到就标"推测"或删掉，还有独立审稿人复核。当然，AI 仍可能出错——证据附录就是给你核对用的。

**Q：信里会写我的隐私吗？**
A：prompt 明确要求：不写同事、家人、朋友的真名或可识别信息；客户未公开信息脱敏；密钥、密码、手机号、验证码一律不写；只给你本人。但请自己先确认记录里没有不该给 AI 看的东西。

**Q：能改吗？**
A：可以。常见改法：把"3000–5000 字"改短 / 改长；把"直说"改成"直接但克制"；把"中文"改成英文；把年份 2026 改成任意一年。改完照样整段贴。

**Q：为什么图片标题叫"年终总结 prompt"，内容却是一封信？**
A：因为它确实是一个用来做年终总结的 prompt——只是它的产出不是表格和清单，而是一封写给你的信。

**Q：可以商用 / 转发吗？**
A：MIT 许可，随意使用、修改、转发。也欢迎提 Issue 分享你用下来的改进。

## 文件

```
.
├── README.md                  # 中文说明（本文件）
├── README.en.md               # English README
├── prompt.md                  # 要贴给 AI 的完整 prompt（中文）
├── prompt-en.md               # 要贴给 AI 的完整 prompt（English）
├── assets/
│   ├── year-end-prompt-card.png     # 分享用长图（中文）
│   └── year-end-prompt-card-en.png  # 分享用长图（English）
├── LICENSE                    # MIT
└── .gitignore
```

## English (short)

A single, fully-automatic prompt for your local AI agent: paste it in, and it will find your year's conversation logs, memory files and notes by itself, read everything in chunks with evidence notes, and write you a candid year-end letter — what it saw, what to fix, and where to go deeper. Designed for agent tools that can read local session data (DeepSeek Harness, Hermes, Claude Code, Codex, Cursor, etc.).

- English prompt: [`prompt-en.md`](prompt-en.md)
- Full English README: [`README.en.md`](README.en.md)
- English share card: [`assets/year-end-prompt-card-en.png`](assets/year-end-prompt-card-en.png)

## License

MIT
