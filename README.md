# readme-craft

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue" alt="版本 1.0.0">
  <img src="https://img.shields.io/github/stars/erinwangstudio-art/readme-craft?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/github/last-commit/erinwangstudio-art/readme-craft" alt="最近更新">
  <img src="https://img.shields.io/badge/DSH-skill-4b6bdb" alt="DSH skill">
  <img src="https://img.shields.io/badge/zero--dependency-important" alt="零依赖">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT 许可证">
</p>

**一个让 DeepSeek Harness 按"用户视角"写、审、优化 README 的 skill。写出能被搜到、让人想装、装完会用的项目门面。**

## 它能写出什么样的 README

下面是一段用 `readme-craft` 生成的真实结构（示意项目 `focus-timer`）：

```markdown
# focus-timer
A terminal Pomodoro timer for developers who want deep work without leaving the keyboard.

![focus-timer running in a terminal](./docs/focus-timer-demo.gif)

## Why this exists
你不想切到网页计时器……

## Quick start
ft start          # begins a 25-minute focus block
ft log --week     # shows this week's sessions
```

每个章节都在回答读者的下一个问题：[看完整生成示例](./examples/sample-output.md)。

## 为什么需要它

大多数 README 是"作者视角"：先讲技术栈、再列一堆功能、最后甩一个文档站链接。用户扫两眼就关掉了，因为他的真实问题没被回答——**这是什么、能不能解决我的问题、我敢不敢装、怎么装、怎么用、坏了找谁**。

`readme-craft` 把这套决策顺序变成一套固定框架，让 DSH 直接按它写、按它审、按它改。它不是模板文案生成器，而是一套**用户视角的检查清单**。

## 核心特性

- **6 段用户决策框架**：标题 → 痛点与视觉证据 → 信任 → 安装 → 快速开始 → 兜底，一段都不能少
- **搜索优先**：标题/名称权重最高、前 200 字关键词布局、图片 alt 文本也带关键词
- **视觉优先**：第②段必须有截图/GIF/Demo，用真实输出，不用理想化假图
- **信任前置**：隐私、权限、兼容风险提前写，说清风险反而更可信
- **自包含**：把 README 当全部文档，不写"详见文档站"的空话
- **DSH 插件专属**：`locale` meta 写法、Discover 搜索权重、Git 安装与构建授权说明
- **审阅模式**：给出现有 README 时，逐段打分并按高/中/低优先级给改动建议

## 安装

### 方式一：让 DSH 帮你装（最简单）

打开 DSH，把下面这段话发给 Agent：

> 帮我安装 readme-craft skill。仓库地址是
> https://github.com/erinwangstudio-art/readme-craft，
> 请把它放到 `~/.dsh/skills/readme-craft/SKILL.md`（若目录不存在请先创建），
> 装好后告诉我怎么调用。

### 方式二：手动安装

```bash
git clone https://github.com/erinwangstudio-art/readme-craft.git
mkdir -p ~/.dsh/skills
cp -R readme-craft ~/.dsh/skills/readme-craft
```

安装后重启 DSH，skill 会出现在可用 skill 列表里。

> 本 skill 是纯 Markdown，没有构建脚本，不需要任何构建授权。

## 快速开始

```bash
# 写一份全新的 README
/readme-craft 帮我写一份 XXX 的 README

# 点评已有 README（贴内容或给仓库链接）
/readme-craft 点评一下这个 README

# 优化已有项目的搜索关键词
/readme-craft 帮我优化这个项目 README 的搜索关键词
```

不用 `/readme-craft` 前缀也行——直接说"帮我写 README"，DSH 也会按这套框架执行。

## 适用场景

| 场景 | 是否适用 |
|---|---|
| 开源项目 / 个人项目的 README | 适用 |
| DSH 插件的 README 与 `locale` meta | 适用 |
| 让项目更容易被 GitHub / Discover 搜到 | 适用 |
| 通用散文、内部技术文档 | 不适用 |

## 隐私与兼容

- 纯本地 Markdown skill，无脚本、无网络请求、无数据上传
- 需要 DSH 支持用户级 skill（skill 目录 `~/.dsh/skills/`）
- 生成的建议以模型能力为准，内容质量取决于 DSH 使用的模型

## 反馈与贡献

发现问题、想加新的框架规则，或想补一个示例？欢迎开 Issue：

[提交 Issue](https://github.com/erinwangstudio-art/readme-craft/issues)

也欢迎 PR——比如针对某一类项目（CLI 工具、组件库、AI Agent）的专属模板。提 Issue 时请附上：
- 你想写 README 的项目类型
- 当前 README 的问题或你的具体需求
- 如果是 bug，附上触发时的对话或指令

## License

[MIT](./LICENSE)
