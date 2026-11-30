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

下面用你的真实项目 **dsh-trafficlight** 展示 readme-craft 的写法：先说明插件用途，展示真实悬浮窗，再回答安装、状态含义和使用方式。

![dsh-trafficlight 悬浮窗中的红灯阻塞、黄灯执行中和绿灯完成状态](./assets/dsh-trafficlight-overview.png)

```markdown
# dsh-trafficlight

**任务状态灯（dsh-trafficlight）**是 DeepSeek Harness 的会话状态监控插件。订阅会话后，可在 macOS 全局悬浮窗或 DSH 侧栏里查看进度：红灯表示等待你批准或回答，黄灯表示正在执行，绿灯表示已完成。

![dsh-trafficlight 悬浮窗中的红灯阻塞、黄灯执行中和绿灯完成状态](./assets/dsh-trafficlight-overview.png)

## 快速开始

在 DSH Desktop 中安装：

```bash
dsh plugin --profile desktop add https://github.com/erinwangstudio-art/dsh-trafficlight.git
```

安装后重启 DSH，打开一个会话并点击顶部的「🚦订阅」。

## 状态含义

| 灯 | 含义 |
|---|---|
| 🔴 红 | 等待批准，或需要你回答问题 |
| 🟡 黄 | 当前回合正在执行 |
| 🟢 绿 | 当前回合已完成 |
| ⚪ 灰 | 空闲或离线 |
```

这段示例基于真实项目内容和真实截图，不是虚构项目。完整项目说明见 [dsh-trafficlight](https://github.com/erinwangstudio-art/dsh-trafficlight)。
## 为什么需要它


大多数 README 是"作者视角"：先讲技术栈、再列一堆功能、最后甩一个文档站链接。用户扫两眼就关掉了，因为他的真实问题没被回答——**这是什么、能不能解决我的问题、我敢不敢装、怎么装、怎么用、坏了找谁**。


`readme-craft` 把这套决策顺序变成一套固定框架，让 DSH 直接按它写、按它审、按它改。它不是模板文案生成器，而是一套**用户视角的检查清单**。


## 核心特性


- **6 段用户决策框架**：标题 → 痛点与视觉证据 → 信任 → 安装 → 快速开始 → 兜底，一段都不能少
- **搜索优先**：标题/名称权重最高、前 200 字关键词布局、图片 alt 文本也带关键词
- **视觉优先**：第②段必须有截图/GIF/Demo，用真实输出，不用理想化假图
- **信任前置**：隐私、权限、兼容风险提前写，说清风险反而更可信
