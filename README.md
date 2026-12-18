<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="fastbit-ljb — Multi-Agent Engineering &amp; LLM/UI Evaluation" src="./assets/banner-light.svg" width="100%" />
  </picture>
</p>

计算机科学与技术本科在读（2027 届 · 长沙），日常重度使用 **Antigravity / Codex / Claude Code** 做全栈开发、游戏模组、前端交互与大模型评测，但**绝不放权给 Agent 全包**——**先找行业标杆定标准，Agent 提速执行，人工与自动化测试严苛终审，未过验收线一律打回**。

---

### Featured Projects · 核心代表作

| 项目 | 定位与技术栈 | 实测结果与可查证物 |
|---|---|---|
| **[todocloud](https://github.com/fastbit-ljb/todocloud)** | 全栈多模态 AI 待办与规划应用<br>`Python` `FastAPI` `Kotlin` `PostgreSQL` `Redis` | 搭建个人记忆混合检索 RAG（倒排 BM25 + 稀疏向量 RRF + 绝对阈值拒答 + 防指令注入 + `[M#]` 引用核验）；30 题消融 Recall@3 **100%**、难负样本 **6/6**、无依据拒答 **4/4**（误拒答 **0%**）；重构减码 **23.8%**、360 条库检索延迟降 **85.7%（提速 7×）**，全量 **110 项 pytest** 跑通 GitHub CI。<br>直达报告：[RAG 30 题消融报告](https://github.com/fastbit-ljb/todocloud/blob/main/server/eval/rag_eval_report.md) · [7× 性能重构报告](https://github.com/fastbit-ljb/todocloud/blob/main/server/eval/rag_perf_report.md) |
| **[SlayTheSpire2-Seapunk](https://github.com/fastbit-ljb/SlayTheSpire2-Seapunk)** | 《杀戮尖塔 2》原创可玩角色模组（海洋混混）<br>`C#` `Godot` `Custom Skills` `Dual-Model QA` | 完整交付 **104 张卡牌、9 遗物、3 药水、35 状态**与中英双语 Release；对标官方原版大作建 **107 张**三视图与画风锚点（原版权重 **≥50%**），否决 AI 复用失效早期高分旧图，跨 Codex / Gemini 双模型盲比逐张人工终审。 |
| **[traffic_detection_core](https://github.com/fastbit-ljb/traffic_detection_core)** | 航拍智能交通目标检测与 4 模型对比 Web 系统<br>`Python` `YOLOv8` `Web QA` `Playwright` | 核查并清洗 VisDrone 数据集（**8,629 图 / 45.7 万有效框**），固定随机种子回画原图人工抽检；同口径 4 模型对比 + **25 项**边界回归用例 + 页面 `0/1/2` Rubric 分级走查。 |
| **[UI-components](https://github.com/fastbit-ljb/UI-components)** | 纯原生前端微交互 A/B 对照实验仓<br>`HTML` `CSS @property` `Vanilla JS` `GitHub Pages` | 同一日夜切换微交互开关的两套实现并排对照（CSS `@property` 单节点渐变 + 旋转陨石坑 + 防连点锁 vs 嵌套遮罩初版）。<br>在线体验：[Live A/B Demo](https://fastbit-ljb.github.io/UI-components/) |
| **[SlayTheSpire2-ModDevelopmentGuide](https://github.com/fastbit-ljb/SlayTheSpire2-ModDevelopmentGuide)**<br>**[SlayTheSpire2-SaberPresentation](https://github.com/fastbit-ljb/SlayTheSpire2-SaberPresentation)** | STS2 模组开发打包实战指南 &amp; 战斗动态演出模组<br>`C#` `Godot` `Steam Workshop` | 覆盖从反编译原版、API 适配到创意工坊发布的完整工程链路，以及零破坏原版玩法的动态悬停与技能演出实现。 |

---

### How I Work With AI Agents · 多 Agent 操盘与评测原则

1. **Benchmark-First Prompting（行业标杆先行）**：先拆解官方大作或行业一流样本，抽成视觉/交互锚点与正反例喂给模型对标模仿，不靠模糊形容词盲目抽卡。
2. **Dual-Model A/B &amp; Evidence-Pinned Critique（双模型盲评与证据定位）**：横向盲比两模型在网页交互、代码与生图上的输出，按 **指令遵循 &gt; 事实与忠实度 &gt; 实跑边界 &gt; 简洁度** 输出可复现、可定位证据的点评，识破长废话与拍马屁伪高分。
3. **Never Delegate Final Sign-Off（人控验收线，不达标打回）**：用 `git worktree` 强拆开发与独立复核，拒绝同一 Agent 自审自过；不接受口头“已完成”，必须查原图、浏览器实测、消融数据与全绿 CI 才放行。
4. **Error-Correction Pyramid（`Code &gt; Tests &gt; Prose`）**：反复出错的格式、截断、越权与边界问题直接写进后端校验和 `pytest` 硬拦；全局常驻提示词大扫除压减 **75% 字符**（`76 → 25` 行），低频流程拆按需 Skill。

---

### Tech Stack · 技术栈

**AI Evaluation &amp; Agent Workflow**

![Antigravity](https://img.shields.io/badge/Antigravity-0F5C4A?style=flat-square)
![Codex](https://img.shields.io/badge/Codex-111827?style=flat-square&logo=openai&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Hybrid RAG](https://img.shields.io/badge/Hybrid_RAG_%26_Eval-16755E?style=flat-square)
![Prompt & Rubric QA](https://img.shields.io/badge/Prompt_%26_Rubric_QA-1E293B?style=flat-square)
![SFT / DPO Eval](https://img.shields.io/badge/SFT_%2F_DPO_Eval-334155?style=flat-square)

**Languages &amp; Frameworks**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![SQL](https://img.shields.io/badge/PostgreSQL_%2F_SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Verification &amp; Infrastructure**

![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

### Contact

- Email: `2921331408@qq.com`
- Location: Changsha, China (CET-4)
