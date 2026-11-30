# readme-craft

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue" alt="版本 1.0.0">
  <img src="https://img.shields.io/github/stars/erinwangstudio-art/readme-craft?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/github/last-commit/erinwangstudio-art/readme-craft" alt="最近更新">
  <img src="https://img.shields.io/badge/agent-skill-4b6bdb" alt="AI Agent skill">
  <img src="https://img.shields.io/badge/zero--dependency-important" alt="零依赖">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT 许可证">
</p>

**一个面向 AI Agent 的 README 写作 skill：按用户决策顺序写、审、优化项目 README，让项目更容易被找到、理解和使用。**

![readme-craft 用户优先 README 方法概览](./assets/readme-craft-overview-v3.svg)

## 它能写出什么样的 README

本项目的README就是使用这个skill生成。

其他真实项目实际项目效果：** [dsh-trafficlight](https://github.com/erinwangstudio-art/dsh-trafficlight)。

## 为什么需要它

很多 README 先讲技术栈、堆功能，最后才给安装方式，文字为主，重点不聚焦。读者真正想知道的是：**这是什么、能不能解决我的问题、我的系统/agent可以用吗、有其他依赖才能怎么安装和使用、遇到问题找谁**。

`readme-craft` 把这条用户决策路径变成可复用的写作、审阅和优化方法。它不是给所有项目套同一份模板，而是帮助 Agent 结合项目事实，写出更清晰、更可信、更容易被发现的 README。

## 核心特性

| 能力 | 说明 |
|---|---|
| 🧭 用户决策顺序 | 从项目定位、价值与视觉证据，到信任、安装、使用和反馈 |
| 🔎 搜索友好 | 组织标题、简介、关键词、Topics 和图片替代文本，让项目更容易被相关搜索发现 |
| 🖼️ 真实视觉证据 | 优先使用项目真实截图、GIF 或 Demo；不把概念图冒充产品截图 |
| ✏️ 模型无关的 SVG 介绍图 | 用原生 SVG 绘制简洁、可编辑、文字准确的项目介绍图，并检查尺寸、留白、标签与 GitHub 渲染效果 |
| 🛡️ 信任前置 | 说明兼容性、权限、数据处理方式和已知限制 |
| 🧩 DSH 插件支持 | 补充 Discover 描述、locale meta、安装方式与构建脚本授权等注意点 |
| 📝 README 审阅 | 指出具体问题，按优先级给出修改建议，也可直接重写选定章节 |

## 安装

### 方式一：让 DSH 帮你安装

在 DSH 中把下面这段话发给 Agent：

> 帮我安装 `readme-craft` skill：从 `https://github.com/erinwangstudio-art/readme-craft` 获取，把它安装到我的用户级 skills 目录，并告诉我如何调用。

### 方式二：手动安装到支持 Agent Skills 的工具

```bash
git clone https://github.com/erinwangstudio-art/readme-craft.git
```

将仓库中的 `SKILL.md` 及其所需文件放进目标 Agent 的 skills 目录。不同 Agent 的安装目录和发现方式可能不同，请按对应工具的说明配置；`SKILL.md` 是核心指令文件。

> 这是纯 Markdown 与 SVG 的 skill 项目，没有构建脚本，不需要安装时执行构建代码。

## 快速开始

在支持该 skill 的 Agent 中，可以直接提出任务：

```text
帮我为当前项目写一份 README：先检查项目文件，按目标用户的决策顺序组织内容，并给出可复制的安装和快速开始示例。
```

也可以让 Agent 审阅或优化已有 README：

```text
请按 readme-craft 的用户视角框架审阅这份 README，列出高、中、低优先级的问题，并先不要修改文件。
```

```text
帮我优化这个项目 README 的搜索可发现性；保留真实能力，不要编造用户、指标或兼容信息。
```

## 适用场景

| 场景                             | 适用性               |
| ------------------------------ | ----------------- |
| 个人开源项目、工具和库的 README            | 适用                |
| DSH 插件的 README 与 Discover meta | 适用                |
| 需要项目介绍图或真实效果图的 README          | 适用；SVG 介绍图不依赖图像模型 |
| 通用散文或内部技术文档                    | 非主要用途             |

## 隐私与兼容

- Skill 本体由 Markdown 和 SVG 组成，不自带运行脚本或网络调用。
- 生成结果由所使用的 Agent 和模型执行；能力、工具支持及图片预览方式因环境而异。
- SVG 介绍图应先渲染预览，确认文字、布局和对比度后再用于公开 README。
- Agent 的 skill 安装路径因产品而异；请遵循目标 Agent 的安装说明。

## 反馈与贡献

发现问题、想补充项目类型建议，或希望改进 SVG 图示流程？欢迎 [提交 Issue](https://github.com/erinwangstudio-art/readme-craft/issues) 或 Pull Request。

提 Issue 时请说明项目类型、目标读者、当前 README 的问题；如涉及输出异常，也请附上相关指令和 Agent/模型环境。

## License

[MIT](./LICENSE)
