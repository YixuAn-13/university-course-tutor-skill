# 多智能体协同、双轨视觉贴图与考前 PDF 实操手册

本手册仅在需要**多代理并行备课、原课件高清截图、自制高清教学理解图或考前记忆 PDF 导出**时按需查阅；所有方法均课程无关、跨平台（同时覆盖 **macOS/Linux `bash/zsh`** 与 **Windows PowerShell**），不绑定特定机器路径。

---

## 一、多智能体能力自适应与优雅降级

### 1. 四类工具无关的逻辑角色（与双脑黄金搭档）
无论当前环境有几个模型，高质量教学闭环都由四个逻辑职责组成：
- **主讲总控（Orchestrator / Teacher —— 本地环境由 Gemini / Neon 唯一担任）**：**绝对唯一面向学生对接**！负责全局调度、定节奏、派后台单、**只将后台结果当作准确输入参考，由自己彻底重构为清爽排版与流畅人话后授课和汇报**，并负责出题批改与错题池管理。
- **资料审计员（Auditor，全局只读 —— 优先派给 GPT / Codex 等严谨模型）**：盘点多版本课件、教材、考纲与删减范围，抓课件笔误并标注证据来源。
- **硬核验算员（Solver —— 优先派给强推理模型）**：负责易错计算、算法/状态机/协议多步推演与真题满分步骤，**所有数值题必须反代验算**。
- **质检审查员（Verifier，只读挑错 —— 优先异构独立复查）**：独立复核算术与逻辑硬伤、核对考纲小考点有无漏项，并把关“零基础能否一读即懂”。

> **双脑强强联合 & 分工透明可控原则**：在 Antigravity 等本地环境搭配 Codex CLI / GPT 时，最大化发挥 **GPT 幕后准确严谨处理重活** + **Gemini 前台总指挥、清爽排版、说人话交接** 的互补优势。**每次启用后台代理或分派重任务时，用 2～3 行主动向学生交代「后台模型负责哪块硬活/验算、前台主讲负责什么、何时汇合交付」**，让学生心里有数、随时可控。

### 2. 三档优雅降级路由（按实际环境自动落位）

| 档位 | 适用环境与时机 | 推荐执行方式 |
| :--- | :--- | :--- |
| **Tier 0：单模型自驱** | 纯网页 AI，或无外部 CLI 时的**平时单章轻松跟课** | 单模型内部自觉走完「先审资料边界 → 先算后讲（严禁边讲边心算）→ 清爽人话授课 → 章末对照考纲自查」；同一对话跨多章较长时，按需输出一份精炼学情与错题快照防遗忘。 |
| **Tier 1：双脑协同（主脑 + 本地只读 CLI）** | Antigravity / 本地 IDE 配外部推理 CLI（如 Codex CLI / GPT、Claude Code 或未来任意推理 CLI） | **前台讲课与后台备课并行**：主讲模型唯一面向学生授课并交代分工；后台派生只读子代理预先扫课件、核对考纲差异、验算大题或做独立审查，仅回传精炼准确底稿供主讲消化改写。 |
| **Tier 2：原生蜂群（Swarm）** | 仅用于**考前多章并行冲刺 / 重建整套突破包** | 按章节或输出文件实行**互斥所有权**（严禁两代理写同一文件），备课代理同步截原图，配独立 `verifier` 交叉抓算错与漏点，达标后收口交回主脑统一重构人话授课。 |

- **Tier 1 通用只读语义契约（适配任意本地 CLI）**：
  - 若需完整的双脑工程级 CLI 调度规范，可配合姐妹仓库 [antigravity-codex-orchestrator-skill](https://github.com/YixuAn-13/antigravity-codex-orchestrator-skill) 或用户自己的本地 CLI 协同指南；配置冲突时严格遵循以下覆盖优先级：
    **`用户当轮指定 > 当前目录 AGENTS.md > 本对话现场架构 > 个人本地 CLI 指南默认`**
  - **跨工具语义契约 4 要素**：`1) 章节范围与目标` `2) 原始课程目录绝对只读红线` `3) 必须核对的考纲/例题与反算要求` `4) 仅输出精炼结构化底稿（带证据分级）`。
  - **Codex CLI 跨平台参考示例**（其他 CLI 按自身参数映射；需多轮返工或试多条路时，去掉 `--ephemeral` 并用 `resume`/`fork` 续接）：

  **macOS / Linux (`bash/zsh`)**：
  ```bash
  codex exec -m <model> -s read-only --ephemeral --skip-git-repo-check \
    -c model_reasoning_effort=high -o ".codex-tasks/out.md" - < ".codex-tasks/audit.md"
  ```

  **Windows (`PowerShell`)**（路径含空格或单引号等特殊字符时统一用双引号包裹；`<codex_cli>` 可直接填 `codex` 或 PATH 中的脚本路径）：
  ```powershell
  Get-Content -Raw ".codex-tasks\audit.md" -Encoding UTF8 | & "<codex_cli>" exec `
    -m <model> -s read-only --ephemeral --skip-git-repo-check `
    -c model_reasoning_effort=high -o ".codex-tasks\out.md" -
  ```

### 3. 读写边界与四大反模式红线
- **读写权限分层**：资料审计与验算使用严格 `read-only`；渲染截图、生成 HTML 与导出 PDF 时，**仅允许写入隔离的临时/输出目录**（如 `.codex-tasks/` 或 `scratch/`），原始课程目录始终全局只读。
1. **严禁照搬后台压缩要点**：后台产出只是教案原料，主讲必须补足类比与因果过渡、彻底改写成人话再教。
2. **严禁为多代理而多代理**：平时每周学 1～2 小节切勿硬开大蜂群，省时间省额度。
3. **严禁缺独立验算/质检**：复杂计算题与考纲覆盖最易产生自讲自验盲区，Tier 1/2 必设独立复核，Tier 0 必做反代验算。
4. **严禁污染原始课程资料或写入冲突**：原始课程目录全局只读；多代理并发写入隔离输出目录时实行文件级互斥所有权。

---

## 二、双轨视觉辅助：原件直贴与自制教学理解图

**双轨统一规则**：在支持浏览器截图或代码绘图的本地环境中，凡遇到**核心机制、架构、状态机、分步流程或易混对比**，统一执行以下双轨标准（**贴图前必须先用看图工具自查**，确认中文字体正常、无文字重叠、无裁切）：

### 轨道 A：原件图直贴（有原件必直贴）
- **现成图片**：课程目录下已有的板书拍照、讲义插图或真题图（PNG/JPG），核对清晰后直贴对话带看。
- **PDF 课件/教材页**：用 Poppler 的 `pdftoppm` 导出高清 PNG 到隔离临时目录（常规 `150` DPI，复杂小字图表可提至 `200`～`300` DPI；跨平台参数一致）：

  ```bash
  # macOS / Linux (brew install poppler 或 apt install poppler-utils)
  pdftoppm -png -r 150 -f <页码> -l <页码> "<源PDF路径>" "<隔离临时目录>/slide"
  ```
  ```powershell
  # Windows PowerShell (MiKTeX / Poppler for Windows)
  pdftoppm -png -r 150 -f <页码> -l <页码> "<源PDF路径>" "<隔离临时目录>\slide"
  ```
- 嵌入对话时一并写清：**来源文件名 + 页码 + 重点看图里哪 2～3 处**（若原课件存在印刷笔误或双标准画法，当场点明排雷）。

### 轨道 B：自制教学理解图（同步绘制高清 PNG，严禁本地 TUI/ASCII 敷衍）
- 对核心机制、架构、状态机、分步流程或易混双路径对比，**在支持浏览器截图或代码绘图的本地环境中，同步制作高颜值高清中文 PNG 教学理解图直贴对话，严禁图省事用简陋的 ASCII / TUI 字符框敷衍！**
  - **推荐做法**：优先用 **HTML+CSS 卡片/流程图 + Headless 浏览器 `--screenshot`**（最易控制中文排版、配色与留白，输出到隔离临时目录），或用 **Python（`matplotlib`/`Pillow`）** 绘制（显式指定中文字体如 `PingFang SC` / `Noto Sans CJK SC` / `Microsoft YaHei` 防方框乱码）。
  - **HTML 转高清 PNG 参考命令**（跨平台）：
    ```bash
    # macOS / Linux（按环境选择 google-chrome / chromium / chrome / msedge）
    "$BROWSER" --headless=new --disable-gpu --window-size=1400,820 \
      --force-device-scale-factor=2 --screenshot="<隔离临时目录>/diagram.png" "file:///tmp/diagram.html"
    ```
  - **纯文本兜底边界**：仅在完全没有绘图与贴图能力的纯文本网页聊天环境里，才退回使用简洁文本示意与页码指引。
  - **视觉标准**：单图只讲透 1 个核心机制或 1 组对比、字号醒目、箭头方向明确、配色区分角色/路径，**贴给学生前必须用看图工具自查无重叠、无裁切、无乱码**。

---

## 三、考前速记 PDF 导出与视觉质检配方（🔴/🟡 按需使用）

当学生在考前需要一份方便打印或平板速背的 PDF 时，走三步闭环：

1. **编写好记忆 HTML + CSS 源稿（⚠️ 内容保真红线）**
   - **若用户明确要求「原封不动整理成 PDF」**：严禁删减、改写或重排原文语义，仅做版式美化与防断页排版；若是自由整理的考前速记卡，再用护眼浅色卡片、双栏网格突出「公式口诀 / 对比表 / 满分模板 / 防坑红线」。
   - 声明 `<meta charset="UTF-8">`，`@page { size: A4; margin: 12mm 11mm; }`；所有卡片、例题框与小表格加 `break-inside: avoid; page-break-inside: avoid;`，长表加 `thead { display: table-header-group; }` 防跨页丢表头。

2. **Headless 浏览器导出 PDF（跨平台浏览器探测 + 非 ASCII 路径安全写法）**
   - **macOS / Linux (`bash/zsh`)**：
     ```bash
     BROWSER=$(command -v google-chrome || command -v chromium || command -v chromium-browser || command -v msedge || echo "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome")
     TMP_HTML="/tmp/exam_sheet.html"
     TMP_PDF="/tmp/exam_sheet.pdf"
     "$BROWSER" --headless=new --disable-gpu --no-pdf-header-footer --print-to-pdf="$TMP_PDF" "file://$TMP_HTML"
     [ -s "$TMP_PDF" ] && cp "$TMP_PDF" "<最终目标路径>.pdf"
     ```
   - **Windows (`PowerShell`)**（Windows 下直接传中文或特殊字符输出路径给浏览器易静默失败，务必先写入纯 ASCII 临时路径，确认非空后再复制到目标中文路径）：
     ```powershell
     $browser = @(
       "chrome", "chromium", "msedge",
       "$env:ProgramFiles\Google\Chrome\Application\chrome.exe",
       "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe"
     ) | ForEach-Object { (Get-Command $_ -ErrorAction SilentlyContinue).Source } |
         Where-Object { $_ } | Select-Object -First 1

     $tmpDir  = Join-Path $env:TEMP "course_tutor_pdf"
     New-Item -ItemType Directory -Force -Path $tmpDir | Out-Null
     $tmpHtml = Join-Path $tmpDir "sheet.html"
     $tmpPdf  = Join-Path $tmpDir "sheet.pdf"
     $uri     = ([System.Uri]$tmpHtml).AbsoluteUri

     & $browser --headless=new --disable-gpu --no-pdf-header-footer --print-to-pdf="$tmpPdf" "$uri"
     if ((Test-Path $tmpPdf) -and ((Get-Item $tmpPdf).Length -gt 5000)) {
         Copy-Item $tmpPdf "<最终目标路径>.pdf" -Force
     }
     ```

3. **`pdftoppm` 逐页转 PNG 视觉质检（严禁盲交）**
   - 执行 `pdftoppm -png -r 150 "<临时PDF>" "<检查目录>/page"` 并逐页查看 5 项：① 无卡片/表格被拦腰截断；② 无右侧文字裁切或双栏重叠；③ 无几乎全白的浪费尾页；④ 中文与数学符号（`≤`、`⊕`、`τ`、`×`）无方框乱码；⑤ 视觉层次清爽易扫背。有瑕疵即微调 CSS 重导直至过关。
