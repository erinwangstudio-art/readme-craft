# README 示例：dsh-trafficlight

以下片段展示 `readme-craft` 用户优先的 README 结构。示例基于 [dsh-trafficlight](https://github.com/erinwangstudio-art/dsh-trafficlight) 的真实功能和真实截图，图片文件位于同目录的 `../assets/dsh-trafficlight-overview.png`。

````markdown
# dsh-trafficlight

**任务状态灯（dsh-trafficlight）**是 DeepSeek Harness 的会话状态监控插件。订阅会话后，可在 macOS 全局悬浮窗或 DSH 侧栏里查看进度：红灯表示等待你批准或回答，黄灯表示正在执行，绿灯表示已完成。

![dsh-trafficlight 悬浮窗中的红灯阻塞、黄灯执行中和绿灯完成状态](../assets/dsh-trafficlight-overview.png)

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
````

实际项目 README 还可以继续补充配置、兼容性、隐私和问题反馈。示例图片是产品截图，不是 AI 生成的仿制界面。
