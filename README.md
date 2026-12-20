# interactive-web-narrative

一套面向 AI Agent（Codex / Antigravity / Claude Code 等）的**交互式叙事网页、HTML PPT 与中文配套演讲稿**工程与审稿 Skill。

核心目标：**让画面、排版、交互与口播文案克制而有呼吸感地共同讲好一个完整的故事**——根治 AI 生成网页常见的卡片堆砌、四角噪音、黑框遮丑、英文直译腔、职场黑话与紧凑笔记本屏碰撞问题。

---

## 目录结构

```text
interactive-web-narrative/
├── SKILL.md                                # 主规范：叙事节奏、视觉克制、中文文案五维审稿与双视口 QA
└── references/
    ├── typography-hierarchy-guide.md       # 延伸手册 1：反“AI 味堆砌”与网页排版信息层级实战
    ├── presentation-speech-guide.md        # 延伸手册 2：中文课堂展示与 PPT 配套演讲稿写作与审稿
    └── narrative-speech-based-motion.md    # 延伸手册 3：页面与演讲稿定稿后的语义 Motion & Trigger 四步编排
```

---

## 核心机制

### 1. 两阶段使用协议（陈述 → 提问）
本 Skill 拒绝“写完直接交差”，所有文件均按两阶段设计：
1. **动手前（第一部分 · 陈述）**：确立叙事弧线、信息层级上限、中文语感基线与视口红线；
2. **初稿完成后（第二部分 · 提问）**：强制 Agent 切换为苛刻审稿人，对照真实渲染画面（`1180×750` 与 `1440×900`）与纯文本逐条举证诊断；硬伤（溢出、碰撞、孤字、断词、同色隐身字）直接修复并复验，重大文案或结构改写先呈现逐句方案由人拍板。

### 2. 视觉媒介开关：创意编程模式默认 `OFF`
- 默认以**排版层级、摄影/实拍、清晰图解、SVG 与克制 CSS 动效**为核心，禁止为了“显得高级”强塞 Canvas 粒子、WebGL 或无意义的 3D 特效；
- 仅当主题本身属于创意编程/生成艺术或用户明确要求时，才开启并叠加 `creative-coding-web`。

### 3. 四大模块与三阶段流转
| 阶段 / 模块 | 核心解决的问题 |
| :--- | :--- |
| **阶段一 · [SKILL.md](./SKILL.md)** | 留白铺垫与镜头随重点移动、交互做减法、真实事实强校验、零黑框蒙版、单文件离线秒开、`1180×750` 紧凑视口零碰撞 |
| **阶段一 · [typography-hierarchy-guide.md](./references/typography-hierarchy-guide.md)** | 清理四角装饰癖、同义复读、教程腔、单屏文字砖头；建立三级信息上限、防断词/防孤字与标点悬挂 |
| **阶段二 · [presentation-speech-guide.md](./references/presentation-speech-guide.md)** | 按语速倒推演讲稿字数与翻页锚点、破除连续“一二三报数腔”、严审中文动宾搭配、根治英文直译式“的”字名词化与职场黑话 |
| **阶段三 · [narrative-speech-based-motion.md](./references/narrative-speech-based-motion.md)** | 页面与演讲稿定稿后启动：先像精读论文一样吃透整篇命题、听众认知转折与每页形式层级，再检索开源动效库按语义选型，用纯 GPU `transform/opacity` 根治重排顶跳并贴合演讲停顿，最后实机 7 问严审 |

---

## 使用方式

将本仓库克隆到你的全局 Skills 目录即可（以 Codex / Antigravity 常用路径为例）：

```bash
git clone https://github.com/Luzhile/interactive-web-narrative.git ~/.codex/skills/interactive-web-narrative
```

在提示词或全局指令中指明制作交互叙事网页、HTML PPT 或配套演讲稿时加载本 Skill：

```text
请读取 interactive-web-narrative/SKILL.md，按其中的两阶段协议帮我整改这个 HTML 演示文稿，并配套撰写 8 分钟课堂演讲稿。
```
