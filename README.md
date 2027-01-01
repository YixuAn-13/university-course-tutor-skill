# 🎓 University Course Tutor Skill

> **Turn any AI assistant from a stiff outline-dumper into a zero-foundation, plain-language university course tutor & high-score exam coach.**
>
> 把 AI 从“冷冰冰罗列知识点的提纲复读机”，升级成**会“说人话”、懂呼吸排版、能双脑协同、自带高清教学配图与独立过关测验**的大学专业课零基础导师——通用于**操作系统、数据库系统、计算机网络、编译原理、计算机组成原理、数据结构与算法**等任意硬核专业课。

---

## 为什么需要这个 Skill？（痛点直击）

用普通 AI 学大学专业课时，几乎人人都会踩中这五个坑：
1. **满屏八股提纲**：上来就贴 `1. 背景 / 2. 类比 / 3. 步骤 / 4. 优缺点` 或密集“加粗标签 + 无序列表”，看起来像维基百科，根本进不了脑子。
2. **默认你早就会前置知识**：动辄甩出一堆未铺垫的专业黑话与公式，学生被迫反复在侧边栏追问，越学越慢。
3. **只讲不练、听懂 ≠ 会做**：听完感觉全懂了，一上考场手算还是漏步骤、简答题只会说大白话拿不到采分点。
4. **画大饼估时 + 偷工减料提速**：说好“30 分钟速通一章”，结果学了 3 小时；一催赶时间就把讲解缩成晦涩摘要，反而更费时间。
5. **复杂机制纯文字干讲或画简陋 ASCII 框**：页表翻译、并发事务隔离、状态机、时序图只靠嘴说或歪扭字符框，极难建立直观心智模型。

`university-course-tutor` 正是从真实大学专业课零基础学习到期末冲高分的全程磨合中蒸馏出来的**通用可复用 Agent Skill**。

---

## 五大核心亮点

1. **反教条 & 一条因果链丝滑推进**
   - 像真人导师一样聊天授课，彻底戒掉八股模板与机械刷屏卡片；用**「问题来了 → 想出解法 → 刚跑通又撞上新痛点 → 自然长出下一个概念」**的一根逻辑主线，把零基础知识像剥洋葱一样一步步讲透。
2. **清爽呼吸排版（内容不缩减，一眼扫得进）**
   - 拒绝密不透风的文字墙与百科式列表堆砌；用**问题/直觉式小标题 + 2～4 行短段落 + 关键概念高亮 + 好心算小数字不跳步推演**，搭配易记外号与防坑口诀，读起来毫无压力。
3. **双脑黄金搭档（Gemini 前台 + GPT 幕后）& 单模型优雅降级**
   - 在 Antigravity 等本地环境搭配 Codex CLI / GPT 时，**幕后 GPT 专职只读审计多版本课件、硬核验算与漏项复核，前台由主讲模型（如 Gemini / Neon）唯一面向学生彻底改写为人话授课**并透明交代分工；无本地 CLI 时自动优雅降级为单模型自驱，零门槛开跑。
4. **双轨高清视觉贴图（严禁本地 TUI/ASCII 敷衍）**
   - 轨道 A：用 `pdftoppm` 直接截取原课件/教材高清页直贴带看（标清页码与看图重点）；
   - 轨道 B：用 HTML+CSS 截图或代码同步制作高颜值高清中文 PNG 教学理解图，直观拆透每一步流程与易混对比。
5. **独立测验、口语升格规范句式 & 三档模式自适应**
   - 每 1～2 块强制留独立小测，批改时**先肯定直觉，再把口语化回答升级为考场满分采分句式**，错题入池并用变式题二次验收；
   - 默认 **🟢 平时跟课深学档**，随时间压力无缝切换 **🟡 期中/期末系统复习档**（提速只改“短词/数字快答”，绝不降讲解质量）与 **🔴 考前 24h 急救突击档**（高频模拟题带讲 + 可选好记忆 A4 打印 PDF）。

---

## 视觉示例画廊（Visual Gallery）

以下 3 张高清中文教学理解图均直接按本 Skill 轨道 B（HTML+CSS → Headless 浏览器 2x 截图）生成，展示本 Skill 跨学科的真实授课视觉水准：

### 1. 操作系统 — 基本分页地址翻译 4 步全流程（带好心算具体数字与越界分支）
![操作系统基本分页地址翻译全流程](./assets/os-paging-translation.png)

### 2. 操作系统 — 快表（TLB）vs 普通页表：同场景双路径对照与 EAT 实算
![快表 TLB 与普通页表双路径对照](./assets/os-tlb-vs-pagetable.png)

### 3. 数据库系统 — 三大并发读异常同场景对照 & SQL 隔离级别防线
![数据库三大并发读异常与 SQL 隔离级别对照](./assets/db-concurrency-isolation.png)

---

## 仓库结构

```text
university-course-tutor-skill/
├── SKILL.md                          # 核心 Agent Skill 主文件（约 80 行精炼渐进披露）
├── PORTABLE_PROMPT.md                # 纯网页 AI（ChatGPT/Gemini/Claude/DeepSeek/Kimi）一键复制版
├── references/
│   └── tooling-and-agents.md         # 按需查阅：双脑协同 CLI、双轨高清贴图与考前 PDF 导出实操手册
├── assets/                           # 跨学科高清教学视觉示例图（OS / DB）
├── README.md
└── LICENSE
```

---

## 快速安装与使用

### 方式一：本地 Agent 工具一键安装（Antigravity / Codex CLI / Claude Code / Cursor）

将本仓库克隆到你的全局 `~/.agents/skills/university-course-tutor` 目录即可自动被支持 Agent Skills 规范的工具发现与加载：

**macOS / Linux (`bash/zsh`)**：
```bash
git clone https://github.com/YixuAn-13/university-course-tutor-skill.git ~/.agents/skills/university-course-tutor
```

**Windows (`PowerShell`)**：
```powershell
git clone https://github.com/YixuAn-13/university-course-tutor-skill.git "$HOME\.agents\skills\university-course-tutor"
```

安装完成后，在任意课程工作目录新建对话，直接说：
> “用 `university-course-tutor` 技能带我从零系统学习这门课（原始课件只读勿改），先盘点资料，然后从第 X 章开讲。”

### 方式二：纯网页 AI 零安装使用（ChatGPT / Gemini Web / Claude / DeepSeek / Kimi）

无需安装任何工具，直接打开 [PORTABLE_PROMPT.md](./PORTABLE_PROMPT.md)：
1. 复制其中的「通用导师系统提示词」；
2. 填好底部的 6 行 `[新课程信息表]`；
3. 连同你的课件 / 教材 / 考纲附件一起发送，立刻开课！

---

## 姐妹仓库（Companion Repository）

如果你希望在 Antigravity（Gemini）中系统化调度本地 Codex CLI（GPT）组成**“前台总控 + 幕后只读审计/编码/验算/审查”**的工程与学习双脑架构，推荐同时安装本仓库的姐妹项目：

- 🔗 **[antigravity-codex-orchestrator-skill](https://github.com/YixuAn-13/antigravity-codex-orchestrator-skill)** — Antigravity + 本地 Codex CLI 双脑协同编排技能。

---

## License

本项目采用 [MIT License](./LICENSE) 开源，欢迎自由使用、改进与分享。
