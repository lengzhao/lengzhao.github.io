---
layout: post
title: "用 AgentDock 快速搭建个人 Agent 助手，在微信里就能用"
subtitle: "让 Mac 上的 Codex 接收微信消息，帮你整理想法、拆解任务、起草文档"
date: 2026-12-16 15:15:00 +0800
permalink: /2026/12/16/agentdock-agentkit/
tags: AI AgentDock 个人助手 微信 Codex AgentKit
---

下班路上，突然想到周末要做个小工具。打开微信，给自己的助手发一段话。

> 我想做个家庭相册，让爸妈打开链接就能看照片，不用注册。周末只有半天时间。帮我想想第一版能做什么，先问我一个最影响方案的问题。

如果它追问“照片可以让任何拿到链接的人看吗？”，你就接着回。

> 只能家里人看。把这个要求记在方案里，再给我一份按半小时拆分的开发清单。

等你回到电脑前，微信里就有了一份可以接着讨论的方案。整个过程只用到了手机上的文字聊天。

这就是我想用 [AgentDock](https://github.com/lengzhao/AgentDock) 解决的问题。电脑上已经有一个好用的 Agent，离开电脑以后，能不能像给朋友发微信一样找它办事？

**手机负责发消息，Mac 负责运行 Agent，AgentDock 把两边接起来。** 如果你已经在 Mac 上用 Codex，下面就从这里开始。无需另租服务器，也不用自己写微信机器人。

## 先准备一台能用 Codex 的 Mac

这篇以首次安装、微信私聊和 Codex 为例。AgentDock 目前还在早期开发，暂时没有打包好的安装程序，需要从源码编译。微信接入使用 ClawBot（iLink），目前支持私聊文字，暂不支持群聊、图片和语音。真实账号能否接通，需要用自己的微信扫码验证。

打开 Mac 的「终端」，逐行运行下面的命令。

```bash
git --version
go version
npx --version
codex --version
```

四条命令都应该打印版本号。Go 需要 1.26.1 或更高版本。缺少 Go 可以从 [Go 下载页](https://go.dev/dl/) 安装，缺少 npx 可以安装 [Node.js](https://nodejs.org/)。AgentDock 会用 npx 启动连接 Codex 的适配器，第一次运行需要联网下载。

再运行一次 `codex`，确认它能回答“你好”。如果还没登录，先执行 `codex login`。等终端里的助手能正常回答，再退出 Codex，回到命令行。

## 第一步，装好 AgentDock

在一个打算长期保留的目录里执行下面三条命令。

```bash
git clone https://github.com/lengzhao/AgentDock.git
cd AgentDock
go build -o bin/agentdock ./cmd/agentdock
```

编译完成后，程序就在 `bin/agentdock`。后面的命令都在这个 AgentDock 目录里运行。装好后台服务以后也要保留这个目录，服务会从这里启动程序。

## 第二步，用微信扫码连接

告诉 AgentDock 你要用哪个助手、从哪里接收消息。

```bash
bin/agentdock setup --agent codex --platform weixin
```

用自己的微信扫描终端里的二维码，在手机上确认登录。如果手机显示验证码，按提示回到终端输入。

配置完成后，终端会提示已写入配置文件。登录凭据默认保存在 macOS 钥匙串里，配置文件只保存引用。扫码账号用于绑定助手的所有者。

如果你之前已经配好了飞书和 Agent，只想加一个微信入口，用 `bin/agentdock setup --platform weixin` 即可。省略 `--agent` 会保留已有的 Agent 配置。已安装后台服务的用户执行 `bin/agentdock service restart` 后就可以直接试发消息。

## 第三步，发出第一条任务

首次安装先让助手在当前终端里运行，方便看到启动信息。

```bash
bin/agentdock run
```

保持终端打开，回到微信，找到刚刚绑定的 ClawBot 会话。可以直接复制这段话进去。

> 今天有三件事，下午三点前交周报、取快递、准备明早的演示。我现在只有四十分钟。帮我排个顺序，每项给一个能马上开始的动作。

收到回复后，再发一句。

> 快递已经取了。把剩下的事压缩成两行，方便我贴进备忘录。

第一条能收到回答，说明消息已经走了一个来回。第二条如果只剩周报和演示，说明这次追问也接上了前文。

接下来，试试给助手一条更贴合自己习惯的指令。

> 接下来我会陆续发一些零散想法。每次先用一句话复述，再问我一个关键问题。等我说“整理”，再按目标、已决定的事、待确认的事、下一步输出。

这样就有了一个随手可用的想法整理助手。这条约定适用于当前对话，重启后能否延续取决于具体的 Agent 和适配器。

## 第四步，关掉终端也能用

确认微信能收到回复后，回到终端按 `Ctrl+C` 停止前台进程，然后安装并启动后台服务。

```bash
bin/agentdock service install
bin/agentdock status
```

确认服务在运行后，关掉终端，再从微信主动发一条新消息。比如“把今天的周报写成一个三行模板”。如果仍能收到回复，以后就可以直接从微信找它了。

**关掉终端可以，Mac 仍需保持唤醒和联网。** 出门时如果合上笔记本让它进入睡眠，助手也可能暂时收不到消息。家里有一台常开的 Mac mini，就很适合放在上面跑。

想暂时停用时，在 AgentDock 目录执行 `bin/agentdock service stop`。需要时用 `bin/agentdock service start` 重新启动。

## 微信没回复，先查哪一步？

在另一个终端窗口进入同一个 AgentDock 目录，保持前台程序或后台服务运行，再依次检查。

| 想确认的事 | 命令 |
|---|---|
| 后台服务是否在运行 | `bin/agentdock status` |
| 当前微信账号是否已绑定 | `bin/agentdock access --platform weixin status` |
| 微信消息能否到达这台 Mac | `bin/agentdock verify --platform weixin` |
| 本机配置和依赖有没有异常 | `bin/agentdock doctor` |

运行 `verify` 后，把终端显示的校验串通过微信发给助手。如果校验通过却收不到普通回复，说明消息已经到达本机。接下来重点看终端里的 Agent 启动信息，确认 Codex 还能正常登录、npx 能启动适配器。

如果提示微信登录失效，重新执行 `bin/agentdock setup --platform weixin` 扫码登录，再重启服务。更多限制见[微信接入说明](https://github.com/lengzhao/AgentDock/blob/main/docs/weixin.md)。

## 换个入口，继续用自己熟悉的助手

如果你平时用的是 Claude Code，或者更想在飞书里工作，可以运行 `bin/agentdock onboard`，跟着向导选择 Agent 和消息平台。不同平台的授权步骤、不同助手的登录要求会有差别。

背后的会话管理、消息路由和 Agent 适配由 [AgentKit](https://github.com/lengzhao/agentkit) 提供。日常使用只需要安装 AgentDock。

第一次用，我建议挑一件你今天确实要做的小事，把原始材料发过去，顺手说清楚你想拿到什么。比如，与其只发“帮我写周报”，可以把这周做过的三件事贴进去，再加一句“写给项目负责人看，突出进展和需要他拍板的一个问题，150 字以内”。拿到第一版，直接在微信里继续改就行。
