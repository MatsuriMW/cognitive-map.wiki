# Cognitive Map（认知地图）

> **核心愿景**：在人机协作时代，把与 AI 交互产生的 **信息增量（Delta）** 持续复利为人脑真正拥有的长期 **认知收益（Alpha）**；并以 **建筑学语言** 呈现记忆动力学，让抽象的认知科学在 Obsidian 中生长为一座可漫步、可体检、会新陈代谢的个人空间记忆宫殿。

**Cognitive Map（认知地图）**（Obsidian 插件社区显示名 **Cognitive Map**，兼容保留底层插件目录 ID `card-walk`）由两大互相咬合的核心支柱驱动：

1. **[认知增量循环（Cognitive Delta Loop）](Cognitive-Delta-Loop)**：从发现提问、低摩擦候诊分诊、苏格拉底反事实深挖，到现实命中 `★`（Alpha）与过时淘汰（`[obsolete]`）反哺下一轮捕获排序的完整闭环。
2. **[认知地图（Cognitive Map：用建筑学呈现认知科学）](Cognitive-Map-Architecture)**：以凯文·林奇《城市意象》、爱德华·塔夫特高信息密度标高基准与 **FSRS-6** 记忆动力学为骨架，构建「右栏唯一控制台 × 主区 2.5D 实时联动城市沙盘」。

![认知地图实机全景：左侧精确对齐 FSRS-6 稳定度 0d–180d 标高基准，中区展示按学科锚定的 2.5D 街坊肌理、居中街区名牌 ◇ 与独立地标尖塔 ◆，北侧虚线框标出缺卡重点主题，右下角集成活力 / 透视 / 跟随 / 指南入口](https://raw.githubusercontent.com/MatsuriMW/cognitive-map/main/docs/cognitive-map-overview.png)

---

## 为什么做 Cognitive Map？

传统的间隔重复软件往往同时面临两个断层：

- **上游捕获断层**：日常阅读、工作和与 AI 对话产生了大量高质量追问与信念反转，但要么随会话流逝，要么盲目制卡导致牌堆通胀、焦虑堆积。
- **全局空间失明**：刷卡时永远只见单张卡片的局部队列，看不见知识网络的全貌——哪些学科长期丰沛、哪些重点领域还是空坑、哪些记忆正在遗忘边缘风化、哪些只是缺双链或重复编号的结构噪音。

Cognitive Map 用两套互补机制弥合这两个断层：

![从均质高度网格演进为建筑学认知空间沙盘](https://raw.githubusercontent.com/MatsuriMW/cognitive-map/main/docs/cognitive-map-architecture.svg)

---

## 文档导航

| 篇章 | 核心内容 |
| :--- | :--- |
| **[一、认知增量循环（Cognitive Delta Loop）](Cognitive-Delta-Loop)** | *Delta → Alpha* 第一性原理、捕获端极低阻力 vs. 内化端双良性阻力（SRS × Socratic Tutor）、四源融合扫描、4 桶路由与 `#ct/*` 卡型、7 天周预算与 Alpha 正负效用反哺 |
| **[二、认知地图（Cognitive Map：用建筑学呈现认知科学）](Cognitive-Map-Architecture)** | FSRS-6 DSR 三元组建筑几何映射、对数标高压缩与成熟度阶位、四态动力学与 `1/2/3/4` 预浇筑标尺、Tutor `-Z` 地下桩基、Inbox 脚手架、Alpha CBD 活力视图与 9 类原地体检 |
| **[设计思想与理论谱系（Design Philosophy）](Design-Philosophy)** | 凯文·林奇《城市意象》、爱德华·塔夫特真实标高基准、Method of Loci 空间恒常性、Bjork 必要难度、无焦虑温和设计以及离线优先 Markdown-first 工程边界 |
| **[Complete English Guide](English-Guide)** | Full English overview of the Cognitive Delta Loop, 2.5D Architectural Cognitive Map (with English SVG diagrams), and design philosophy |

---

## 快速上手概览

1. **排程双引擎，开箱离线即用**：默认自带零依赖 **FSRS-6 / FSRS-5** 引擎（与 Anki `26.9.4` / `fsrs-rs v6.6.2` 公式对齐），状态存于插件目录 `fsrs-state.json` 随库跨端同步；也可一键切换 **AnkiConnect** + 可选 **Upstash Redis** 手机实时中继，或从本机 Anki 导入历史进度、导出标准 `revlog.csv`。
2. **双栏实时联动**：在右侧栏 **打开认知地图侧栏** 温柔刷卡（支持 **Play / Classic** 双模式、单手 `Space / Enter` 连刷、`C` 逐级展开母块、`Z` 多步撤销、`S` 点亮现实命中 `★`、原地 **Socratic Tutor** 对话与替换原卡）；在主工作区 **打开认知地图全景沙盘**，以城市建筑视角纵览全局并指哪打哪。
3. **Markdown-first 与人工把关**：所有卡片以 Obsidian 原生 `#card` / `==挖空==` / `[[双链]]` / `#ct/*` 存在，脚本与 AI 只生成 `Card Inbox` 待审草稿，任何进入正式牌组的改动都必须经过人工确认。
