# 一、认知增量循环（Cognitive Delta Loop）

> **一句话概括**：把人与 AI 协作过程中产生的信息增量（*Delta*），经过分流过滤、抗遗忘排程与反事实追问检验，沉淀为人脑真正长期拥有的判断力与收益（*Alpha*），并用真实派上用场的反馈持续优化下一轮捕获排序。

---

## 1. 第一性原理：为什么 AI 越强，人越需要认知增量循环？

AI 让「获取答案」的阻力降到了接近零。但认知科学揭示了一个反直觉现象：**当获取端几乎零摩擦时，如果内化端也零摩擦，理解就会迅速退化为「流畅性错觉（Fluency Illusion）」**——对话当下觉得全懂了，两天后面对同样的问题或类似变体依然不会迁移。

**Cognitive Delta Loop（认知增量循环）** 对人机学习链路做了**双端对称重构**：

- **捕获端极低阻力（Zero-Friction Capture）**：人在思考流中发出的 `/btw` 旁问、手写困惑、`原以为 → 实际是` 信念反转、品味红线与编辑器选中内容，应以近乎零打断的代价被收集进缓冲候诊室（`Card Inbox`），绝不强迫用户当场写完标准闪卡。
- **内化端人工补回两种良性阻力（Desirable Friction）**：
  1. **SRS 时间阻力（防「真懂但忘」）**：通过内置 FSRS-6 间隔排程，在遗忘临界点迫使大脑主动提取。
  2. **Socratic Tutor 思考阻力（防「没真懂」）**：不直接灌输答案，而是感知卡片记忆阶位，追问机制原理、边界条件、反事实反例与跨场景迁移。

### AI 侧记忆 vs. 人脑侧认知增量

| 维度 | AI 侧记忆（如 Agent Deck Dreaming） | 人脑侧认知增量（Cognitive Delta） |
| :--- | :--- | :--- |
| **服务对象** | 下一次派活的 AI Agent | 负责验收、决策、架构判断与跨领域迁移的人 |
| **保留重点** | 工具偏好、路径约束、单项目踩坑规则 | 跨项目概念、本质辨析、信念纠错、品味与验收红线 |
| **丢弃内容** | 通用概念常识、用户的科普追问过程 | 一次性调试噪音、琐碎静态命令行参数 |

---

## 2. 端到端闭环数据流

```mermaid
flowchart LR
    SrcRaw["AI 会话与旁问<br/>(Agent Deck API + 并行合并 _btw-feed.md)"] --> Rules["共享规则与 Alpha 画像引擎<br/>(delta-rules.js + delta.js)"]
    SrcDone["已完成任务显式手标<br/>(Agent Deck/done/*.md markerOnly)"] --> Rules
    SrcDigest["日记与 Dream 记忆<br/>(昨天的问题 / 手写问句 / 多行记忆答案)"] --> Rules
    SrcPaste["粘贴 AI 对话<br/>(本地规则提取 / BYOK AI 深挖 1–3 条)"] --> Rules
    SrcPaste -->|"BYOK 直出草稿"| Inbox["Card Inbox/YYYY-MM-DD.md<br/>(候诊室缓冲池)"]
    Editor["编辑器抓行/快捷新增<br/>(send-to-inbox / 反转模板)"] --> Inbox
    Editor -->|"send-to-tutor / 顶部新增"| TutorQ["Card Inbox/Tutor Queue.md<br/>(心智模型与假设检验队列)"]

    Rules -->|"customIgnore / 噪音 / 块级私密"| Drop["丢弃出学习流"]
    Rules -->|"仅单项目高频词"| Gloss["项目术语表"]
    Rules -->|"P0/P1 候选 (⚡ 一键入候诊)"| Inbox
    Rules -->|"直接收进"| Active["正式笔记 / 本地 FSRS-6 / Anki"]
    Rules -->|"心智模型 / 高风险假设"| TutorQ
    Rules -->|"命中已有 SRS 卡 (旧卡复发)"| Lapse["Wild Lapse 回炉<br/>(带新语境追问 / 提前复习)"]

    Inbox -->|"全键盘审批 / 周预算 / 合并多卡"| Active
    Inbox -->|"收进记录 key"| PromotedLog["Card Inbox/_promoted.md (private: true)"]
    Inbox -->|"放过记录 key"| DismissLog["Card Inbox/_dismissed.md (private: true)"]
    PromotedLog --> Rules
    DismissLog --> Rules

    Active -->|"刷卡 / 成熟卡场景考我 / 水蛭回炉"| Tutor["Socratic Tutor<br/>(防剧透 / 阶段感知 / 原位替换)"]
    Lapse --> Tutor
    TutorQ -->|"队列内联追问"| Tutor
    Tutor -->|"断点存草稿"| Inbox
    Tutor -->|"一键替换原卡"| Active

    Active -->|"现实派上用场 (★ / S 键)"| HelpedLog["Card Inbox/_helped.md (private: true)"]
    Active -->|"已过时退卡 / 合并退卡"| RetiredLog["Card Inbox/_retired.md (private: true)"]
    HelpedLog -->|"+12..+18 高效用域提权"| Rules
    RetiredLog -->|"[obsolete] 过滤与降权"| Rules
```

---

## 3. 两层正交分类体系

### 3.1 上游 4 桶路由：决定信息该去哪里

| 知识层级 | 判断信号 | 去向 | 是否进 SRS |
| :--- | :--- | :--- | :--- |
| **1. 临时项目细节** | 单项目一次性修 bug、临时脚本参数、局部样式微调 | 丢弃出学习流（留在会话记录或工作日志） | 否 |
| **2. 项目专有术语** | 仅单项目内部高频、不跨项目复用的模块或业务词 | 追加至项目术语表 | 否 |
| **3. 原子可复习知识** | 跨 `>= 2` 项目概念、反直觉纠错、信念翻转、品味/验收红线 | `Card Inbox/YYYY-MM-DD.md`（SRS 候诊池） | 人工审批后入库 |
| **4. 结构 / 全局知识** | 系统心智模型、架构全貌、工程权衡、高风险假设 | `Card Inbox/Tutor Queue.md`（Tutor 队列） | 仅暴露断点时回流 |

### 3.2 下游 `#ct/*` 卡型分层：决定用什么强度维持

统一使用 `#ct/` 前缀（避开与 Flashcards `basicTag: "card"` 冲突），问答卡中置于 `#card` 之前；抽取权重按类型分层调节：

| 标签 | 含义 | 适用场景 | 推荐权重 | 自动映射信号 |
| :--- | :--- | :--- | :---: | :--- |
| `#ct/term` | 术语 / Term | 反复打断思考流的高频底层词 | `0.5` | 概念提问（是什么 / 什么意思 / 解释一下） |
| `#ct/contrast` | 辨析 / Contrast | 易混概念的本质差异与边界 | `1.2` | 辨析与假设追问（为什么 / 有什么区别） |
| `#ct/correction` | 纠错 / Correction | 「原以为 X，实际 Y」、认知翻转与踩坑点 | `1.8` | 信念反转语句（`BELIEF_UPDATE_RE`）与旧卡复发 |
| `#ct/check` | 验收 / Check | 审阅代码或 AI 产出必查的品味与工程红线 | `1.5` | 验收与品味规则（`TASTE_CHECK_RE`） |
| `#ct/tutor` | 追问 / Tutor | 仅用于 `inboxFolder` 内的 `- [ ]` 队列项 | 不进 SRS | 对话暴露断点后存草稿回流 |

---

## 4. 四源融合收割、零写入脉搏与极低摩擦分诊

1. **四源并行扫描 + 跨端防漏**：
   - **桌面会话接口**：读取外部工作流（如 Agent Deck 的 `api.getRecentQuestions`）中的行内 `/btw` 与旁路提问；
   - **跨端旁问流**：始终并行读取并去重 `_btw-feed.md`，确保手机或另一台设备产生的问题不遗漏；
   - **Dream 记忆正文**：提取 `refuted`（信念推翻 `P0`）与 `lesson`/`pattern` 的多行正文作参考答案；
   - **已完成任务手标（`markerOnly`）**：仅抓取 `术语更正：`、`验收通过：`、`Pin:`、`📌`、`❓`、`✍️ 答：` 及其下方缩进回答，跳过常规任务流水账；
   - **日记与粘贴对话**：自动识别日常日记中的简短列表问句、信念反转、品味规则（严格块级过滤 `privateLinks` 与密钥脱敏），也支持直接粘贴 ChatGPT / Claude / Gemini 对话做本地规则提取或 BYOK AI 深度挖掘 1–3 条高 Alpha 草稿。
2. **零写入增量脉搏（`peekDeltaPulse`）与 5 分钟缓存**：
   - 切入候诊室前就能在页签看到温和的 `✦N` 提示；收工明信片底部也提供一键收割跳板，利用刷完卡的余温顺手分诊。
3. **极低摩擦全键盘分诊与 7 天周预算**：
   - **一键入候诊（`⚡ 入候诊`）** 与 **一键直进（`P`）**；收割与待审共享光标（`↑/↓` 或 `j/k` 移动、`Space/Enter` 确认、`X/Backspace` 放过、`D` 延后 1 天、`T` 转 Tutor、`E` 原地编辑、`Z` 30 秒内多步撤销）；
   - **7 天周预算条（默认 7 张/周）** 与 **14 天「放凉了」折叠区**：主动节流注意带宽，拒绝无上限卡片膨胀；支持将多张零散草稿或老卡**合并提炼为 1 张高层次原则卡**。

---

## 5. 旧卡复发（Wild Lapse）与 Alpha 效用正负反哺闭环

这是认知增量循环最核心的「经验复利」机制：

- **旧卡复发识别**：如果今天提问命中库内已有卡片（通过词边界 + 语义重叠度匹配），系统不会制造重复卡，而是标出 **`旧卡复发`** 角标，提供一键 **「回炉追问」**（带着今天的新语境打开 Socratic Tutor 诊断为什么没迁移出来，并可直接原地「替换原卡」）和 **「提前复习」**（在本地 FSRS 中调回今日待复习队列）。
- **现实命中 `★`（正向 Alpha）**：刷卡揭开后或回看卡上直接按 `S` 或点 **`★` 按钮**，记录到 `Card Inbox/_helped.md`（`private: true`）。`buildAlphaProfile()` 会识别这些经过实战检验的高价值主题，在未来收割排序中给予 `+12..+18` 提权并点亮 `★ 高效用域` 徽标；在认知地图中，这些卡不仅戴上塔顶 `★` 信标，还会点亮整座街坊的 **Alpha CBD 院落**。
- **过时淘汰（负向纠偏）**：当一张卡的知识已经过时或已可完全交给工具代劳，可一键标为 **已过时退卡（`[obsolete]`）** 记入 `_retired.md`。退卡不会丢失历史痕迹，系统会自动跳过已淘汰键并对同类低效旧主题温和降权（合并提炼退卡 `[merged]` 豁免降权）。

---

## 6. 五条硬原则

1. **独立产品、纯 Markdown 开放契约**：插件与任何外部工具仅通过标准 Markdown 与可选 API 互通，完全离线可运行。
2. **人工审批不可绕过**：AI 与预筛规则永远只写 `Card Inbox/` 草稿，绝不静默篡改正式笔记或污染主牌组。
3. **块级隐私与密钥脱敏**：所有 `_*.md` 生命周期日志默认 `private: true`，扫描前先经规则脱敏 `sk-*` / `Bearer` / 环境变量密钥，并按 `privateLinks` 执行块级屏蔽。
4. **温和无焦虑**：用周预算与放凉折叠保护注意力，不显示威慑性红点或焦虑倒计时。
5. **代码同源零漂移**：共享 Pure-Node 规则层（`src/delta-rules.js` + `src/delta.js`）同时服务插件运行时、CLI 预筛与离线规则对比回放脚本。
