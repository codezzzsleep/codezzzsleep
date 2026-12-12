# Ci Nie · AI Agent Systems & Research

**从学习型 Agent 到 Agentic OS，再到科学观测与物理世界。**

[个人主页 · Portfolio](https://codezzzsleep.github.io/)　/　[月面驾驶试玩](https://codezzzsleep.github.io/next-zenith-beforestep/play.html)　/　[Email](mailto:codezzzsleep@gmail.com)

I started by tracing numbers back to papers. Working on agent runtimes taught me to trace what happened during a task. Now I’m exploring how agents can reason about what they cannot directly observe.

### 01　Learning Agents · 从读论文开始

整理文献时，我想知道一个数字来自哪张表、对应什么实验条件。为此，我在 [MinerU Data Agent](https://codezzzsleep.github.io/mineru-data-agent/) 里把资料获取、按需解析、校验和失败恢复串成一套 Harness，获 MDIC 2026 三等奖。做 [research-ppt-skill](https://github.com/codezzzsleep/research-ppt-skill) 时，我又把这种追溯能力带到了组会幻灯片里。

### 02　Agentic OS · 从应用走到运行时

文档可以事后复核，群消息却需要在发送前把关。在 Rinx 上开发 [OnCue](https://codezzzsleep.github.io/OnCue/) 时，我让模型起草、程序核对，人来决定是否发送。这个项目获得了 GOSIM 2026 智能体应用一等奖。

再往下一层，如果写入失败，应用如何知道操作有没有成功？我在 [ANOLISA](https://github.com/agentic-os-org/ANOLISA/pulls?q=is%3Apr+author%3Acodezzzsleep+is%3Amerged) 参与修复了[记忆编辑失败时的结果记录](https://github.com/agentic-os-org/ANOLISA/pull/11038)和[任务中断后的恢复](https://github.com/agentic-os-org/ANOLISA/pull/10993)等问题。

### 03　Personal Agent · 从一次执行到跨会话协作

换一个助手，昨天的工作还能接着做吗？我用 [WebDCC](https://github.com/codezzzsleep/WebDCC) 把 DeepSeek Harness、Codex 和 Claude Code 放进一个工作台，用 [Project Memory](https://github.com/codezzzsleep/project-memory-skill) 核对项目记录和机器上的实际进度。在 [SoduWork](https://github.com/mdiri-ai/SoduWork/pulls?q=is%3Apr+author%3Acodezzzsleep+is%3Amerged) 社区，我也参与了队列会话隔离、权限回归和执行记录一致性方面的修复。

### 04　Agents for Science & Robotics · 从可查询的状态到看不见的地形

在电脑上可以查进程和 Git。换到物理世界，智能体有时只能看到一部分现场。

在 [Agentic Observer](https://codezzzsleep.github.io/gosim26-agentic-observer/) 里，我们用数值规划安排模拟巡天，让大模型从日志里判断故障，获 GOSIM 2026 三等奖。在 [BeforeStep](https://codezzzsleep.github.io/next-zenith-beforestep/play.html) 里，我们用 Lux3D 推测月岩背后的多种地形，再让轮腿机器人在 MuJoCo 里逐一试走。项目入选 [Aholo 全球 3D AI 黑客松 Top 50](https://www.aholo.cn/hackathon/top50)。

### Research · 接下来想弄清楚的事

- **具身智能**　当几种地形都能解释同一张图像，机器人应该继续走，还是先换个角度观察？

### Voice-first OS · 从机器人看环境，到智能眼镜理解人的意图

我参加了 [Spatial Joy 2026 Rokid 全球开发大赛](https://spatialjoy.rokid.com/2026/)。

在 BeforeStep 里，我关心的是机器人能从眼前的场景推断出什么。换到智能眼镜上，我想把问题反过来：人看着货架说“帮我看看那个”，智能体能否结合视线和物品的位置，判断人指的是哪一件？如果两件东西挨得很近，它什么时候该追问一句“左边那件吗？”
