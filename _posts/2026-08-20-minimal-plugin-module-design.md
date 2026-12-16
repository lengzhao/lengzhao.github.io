---
layout: post
title: "PluginKit：一个极简的 Go 插件装配框架"
subtitle: "从一个可运行的文本处理程序，看懂类型注册、实例图和 AgentKit 的装配方式"
date: 2026-12-16 10:00:00 +0800
permalink: /2026/12/16/pluginkit/
tags: Go PluginKit AgentKit 架构设计
---

假设你在写一个文本处理程序。第一版只有两步，去掉首尾空白，再给每行加一个前缀。直接调用两个函数就够了。

后来有的使用方需要换顺序，有的想连续加两次相同的前缀，还有人想把整条处理流程当作另一个流程中的一步。此时，哪些东西应该由 Go 代码决定，哪些适合交给配置？

[PluginKit](https://github.com/lengzhao/pluginkit) 给出的分工是：**Go 接口约束能力，构造函数创建实例，配置描述实例之间的依赖，根插件决定怎样执行。**

下面先跑一个完整的小程序，再看同样的机制如何用于 [AgentKit](https://github.com/lengzhao/agentkit)。

## 从一份配置开始

把下面的内容保存为 `steps.yaml`。

```yaml
mark:
  use: prefix
  config:
    text: "> "

main:
  use: pipeline
  deps:
    steps:
      - use: trim
      - mark
      - mark
```

这份配置里有三个容易混淆的概念。

- **类型**。前缀插件的类型名是 `prefix`，通过 `use` 选择构造函数。
- **实例**。`mark` 是一个配置好文本的前缀实例。可以再声明一个不同名字的实例，给它另一段文本。
- **依赖**。`main` 的 `steps` 列出了三个位置。第一个位置内联创建 `trim`，后两个位置都引用 `mark`。

这里有一个刻意设计的小细节：**同一份实例只需要构建一次，业务代码却可以调用它两次。** 构建顺序和执行顺序由不同的东西决定。

## 一个可运行的 Go 示例

示例固定使用 [PluginKit v0.2.1](https://github.com/lengzhao/pluginkit/tree/v0.2.1)。准备好 Go 1.26.1 或更高版本，在存放 `steps.yaml` 的空项目目录中执行：

```bash
go mod init example.com/steps
go get github.com/lengzhao/pluginkit@v0.2.1 gopkg.in/yaml.v3@v3.0.1
```

将以下代码保存为 `main.go`。

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"
	"strings"

	"github.com/lengzhao/pluginkit"
	"github.com/lengzhao/pluginkit/build"
	"gopkg.in/yaml.v3"
)

type Step interface {
	Apply(string) string
}

type trim struct{}

func (trim) Apply(s string) string { return strings.TrimSpace(s) }

type prefix struct {
	Text string `json:"text"`
}

func (p prefix) Apply(s string) string { return p.Text + s }

type pipeline struct {
	Steps []Step `json:"steps"`
}

func (p pipeline) Apply(s string) string {
	for _, step := range p.Steps {
		s = step.Apply(s)
	}
	return s
}

func init() {
	pluginkit.Register("trim", func() (*trim, error) {
		return &trim{}, nil
	})
	pluginkit.Register("prefix", func(cfg prefix) (*prefix, error) {
		return &cfg, nil
	})
	pluginkit.Register("pipeline", func(_ struct{}, deps pipeline) (*pipeline, error) {
		return &deps, nil
	})
}

func main() {
	data, err := os.ReadFile("steps.yaml")
	if err != nil {
		log.Fatal(err)
	}
	var graph map[string]any
	if err := yaml.Unmarshal(data, &graph); err != nil {
		log.Fatal(err)
	}
	err = build.WithRoot[Step](context.Background(), graph, "main",
		func(_ context.Context, root Step) error {
			fmt.Println(root.Apply("  hello  "))
			return nil
		})
	if err != nil {
		log.Fatal(err)
	}
}
```

执行 `go run .`，输出如下。

```text
> > hello
```

可以试着删掉最后一个 `- mark`，再运行一次。输出只剩一个前缀。也可以把前缀文本改成 `"[INFO] "`，两个引用位置会一起变化。

## 扩展点到底在哪里

回到程序里最重要的一行。

```go
Steps []Step `json:"steps"`
```

字段类型说明这条流水线接受一组实现了 `Step` 的对象。切片允许装配多个实例，标签把字段映射到配置中的 `steps`。如果写成单个 `Step` 字段，使用方就只接收一个实例。

因此，插件作者只要实现 `Apply(string) string`，无需知道自己将被放到哪条流水线里。一个应用可以把它用作预处理步骤，另一个应用可以把它用作最终输出格式化器。

`pipeline` 本身也实现了 `Step`。于是可以把上面的 `main` 当作另一个流程的子步骤。在同一份 YAML 顶层追加：

```yaml
outer:
  use: pipeline
  deps:
    steps:
      - main
      - use: prefix
        config:
          text: "result: "
```

把 `WithRoot` 的根 ID 从 `"main"` 换成 `"outer"`，输出就变成 `result: > > hello`。组合逻辑仍然只有那一个循环。

这也给出了设计新插件时很实用的判断方法。如果你想让一组能力作为整体被复用，先问这组能力能否实现与单个成员相同的接口。

## 注册阶段和启动阶段各做什么

示例中的三个构造函数刚好覆盖了 PluginKit 支持的三种形态。

| 构造函数 | 用途 | 示例 |
|---|---|---|
| `func() (T, error)` | 只需构造实例 | 去掉首尾空白 |
| `func(Config) (T, error)` | 实例有自己的参数 | 指定前缀文本 |
| `func(Config, Deps) (T, error)` | 实例依赖其他插件 | 组合多个处理步骤 |

放在 `init()` 中的 `Register` 只登记类型和构造函数。配置由应用在启动时读取。拆分成多个 Go 包以后，要确保需要的插件包已被程序导入，才能执行相应的注册代码。新增一种未编译进程序的实现仍需重新构建二进制文件。

示例让 `prefix` 同时充当配置和实例，让 `pipeline` 同时充当依赖声明和实例，以减少代码。真实服务常把它们分开。例如数据库插件的配置保存连接参数，实例持有连接池，使用方只依赖一个查询接口。

还有一个细节：引用同一个实例意味着共享它的状态。不可变的前缀可以安全复用。如果插件内部保存当前请求的临时数据，就需要重新考虑它的作用域和并发保护。

## 选择合适的构建入口

| 入口 | 适用场景 |
|---|---|
| `build.WithRoot[T]` | 在一次回调里使用根实例，结束后由框架清理资源 |
| `build.Build[T]` | 从指定根构建实例图，同时拿到构建结果，供后续检查或接线 |
| `build.BuildInto` | 已经有应用结构体，需要直接填充其中的依赖字段 |
| `app.Run` | 根实例实现了 `pluginkit.Runnable`，希望使用通用启动入口 |

示例选择 `WithRoot[Step]`，所以根实例只需满足 `Step` 接口。框架在调用回调之前完成依赖检查、构造和可选的 `Prepare`，在回调结束后按逆序清理资源，共享依赖只关闭一次。

如果回调启动了使用这些依赖的 goroutine，就要在返回前等待它们结束。把根实例保存到全局变量留给以后使用，会让实例的使用时间超过资源的有效期。

可以做一个失败实验：把 `main` 的步骤中任意一个 `- mark` 改成 `- main`。这意味着流水线需要先获得自己才能完成构造。构建阶段会报告循环依赖，文本处理不会开始。

## AgentKit 如何使用同一个机制

看一段来自 [AgentKit coding preset](https://github.com/lengzhao/agentkit/blob/6815482/presets/coding.yaml) 的真实配置。这里只节选了工作区和会话存储，完整运行还需要基础配置。

```yaml
workspace.default:
  use: workspace/default
  config:
    scope: local

sessionStore.default:
  use: session/store
  config:
    dir: sessions
  deps:
    workspace: workspace.default
```

对应到前面的例子，`workspace.default` 和 `mark` 一样，都是被其他组件按 ID 引用的实例。会话存储通过 `deps.workspace` 获得工作区能力，通过 `config.dir` 知道将会话放在哪个目录。工作区的构造细节留在工作区插件内部。

再看 [AgentKit 的 agent/chain](https://github.com/lengzhao/agentkit/blob/6815482/docs/guides/agent-chain.zh.md)。它把一组 Agent 组合成另一个 Agent。下面把文档中的依赖关系展开为配置片段，假设两个子 Agent 已在完整实例图中定义。

```yaml
agent.pipeline.default:
  use: agent/chain
  config:
    id: pipeline
    nodes: [router, coding]
  deps:
    agents: [agent.router.default, agent.coding.default]
```

这里有两套名字，分别解决两个问题。

- `deps.agents` 使用实例图里的 ID，让 PluginKit 找到要注入的对象。
- `config.nodes` 使用 Agent 自己的业务 ID，让链式 Agent 知道先调用谁、再调用谁。

链中节点共享会话，首个节点负责记录用户输入，后续节点沿用该会话继续执行。这些规则由 AgentKit 的链式 Agent 实现。PluginKit 只需保证构造时能提供符合接口的依赖。

这种分工也适用于数据处理程序。相同的依赖图可以交给串行执行器或并行执行器。怎样调度、失败时是否继续、执行结果保存在哪里，都应该由了解业务的组合组件决定。

## 什么时候值得引入 PluginKit

如果程序里只有一个固定实现，显式调用构造函数通常最清楚。出现下面几种情况时，插件装配开始有价值。

1. 同一个二进制程序要支持多套能力组合，部署时才能确定选哪一种。
2. 几个模块需要复用同一个工作区、客户端或存储实例，并且要有明确的资源归属。
3. 组合本身也值得复用，例如把一条文本流程作为另一个流程的步骤，或者把多个 Agent 组合为一个 Agent。

我会先写好普通的 Go 接口和构造函数，等到确实需要由配置选择实现时，再把装配交给框架。这样业务代码即使脱离配置文件，也能直接构造和测试。

项目入口：[PluginKit](https://github.com/lengzhao/pluginkit) · [AgentKit](https://github.com/lengzhao/agentkit)
