---
name: lzl-alllog
description: 全量挖掘 CC+Codex+ZCode+MiniMax Code+Antigravity 五源历史会话攒简历素材（随手记录+主动梳理双模式，挑选确认后落盘，按项目汇总成素材库），为简历优化做准备。首次使用引导存储目录配置并支持全量扫描；简历视角去黑话与私有代号。触发词："全量记一下"、"挖简历素材"、"素材库"、"/lzl-alllog"、"/alllog"。数据存配置数据根（默认 ~/alllog）。
---

# lzl-alllog 简历素材·全量记录

**仅手动触发**：用户显式输入 `/lzl-alllog`、`/alllog`（或点名 lzl-alllog / alllog）才运行，对话中出现“素材库”“记简历”等词不得自动调用本 skill。

把五源（CC / Codex / ZCode / MiniMax Code / Antigravity）历史会话挖成高质量简历素材（项目经历 / 技术亮点 / 量化成果），用户挑选后落盘并按项目汇总成简历素材库。与 `lzl-worklog` 存储互不干扰。

## 按需参考文档（长细则拆在 `references/`，按模式读取）

| 文件 | 内容 | 何时读取 |
|------|------|---------|
| [references/five-sources.md](references/five-sources.md) | 五源路径、时区归一规范及 5 段固定给死的会话查询脚本 | 模式 A 主动梳理 / 全量扫描时必读 |
| [references/curation-and-summary.md](references/curation-and-summary.md) | 去黑话/去自嗨/STAR 铁律、模式 A 详规、五源覆盖度回执表、汇总模式及素材库模板 | 模式 A 提炼候选或汇总素材库时必读 |

## 闸口铁律（最高优先级，覆盖一切执行惯性）

以下闸口必须**停轮等待**：展示选项/候选后**立即结束本轮回复**，用户未回复前禁止任何扫描、深读、落盘：

| 闸口 | 时机 |
|------|------|
| ⓪ 存储目录确认 | 首次使用且未检测到存储配置（无环境变量且无配置文件） |
| ① 模式选择 | 裸调用 `/lzl-alllog`（或 `/alllog`）且用户没说要做哪个 |
| ② 日期范围 | 模式 A 第 1 步（**全量扫描模式直接跳过本闸口**） |
| ③ 条目确认 | 模式 A 第 4 步（面对按事情提炼的 STAR 候选清单，必须精确到条目编号） |

- **禁止自问自答**：同一回合内提问又自行回答继续执行 = 违规。
- 回答含糊（“都行”“好”“随便”）≠ 明确选择，必须再问；**无确认 = 0 条写入**，绝不默认全选。
- **快速路由**：
  - 裸调用无参数 → 闸口①问：“全量扫描（建初始底账） / 主动梳理挖素材 / 随手记一条 / 出简历素材库？”
  - “全量记一下：…” / “记简历：…” → 模式 B（直接走下方步骤，零跳转）
  - “全量扫描 / 全量挖掘” → 读 `references/five-sources.md` + `references/curation-and-summary.md` 走模式 A（全量，跳过闸口②）
  - “挖简历素材 / 梳理素材” → 读上述两份 reference 走模式 A
  - “素材库 / 汇总简历素材 / 出简历素材库” → 读 `references/curation-and-summary.md` 走汇总模式

## 存储布局

- 数据根 `$ALLLOG_DATA_ROOT`：优先 `LZL_ALLLOG_DATA_ROOT`（兼容 `ALLLOG_DATA_ROOT`），其次 `~/.config/lzl-alllog/config.json`（兼容 `~/.config/alllog/config.json`），默认 `~/alllog`（可执行解析副本见 `scripts/paths.py`）。
- **首次使用初始化（闸口⓪，硬停轮）**：若环境变量和配置文件均不存在，展示 3 项后立即停轮等待选择：① 【推荐】全局 `~/alllog`；② 当前工作区 `./素材/`；③ 自定义绝对路径。选定后写入 `~/.config/lzl-alllog/config.json`（`{"data_root": "<路径>"}`）。
- 目录结构（以记录/生成当天 `YYYY-MM-DD` 命名，**不按周锚定**）：
  - `$ALLLOG_DATA_ROOT/素材/日志/<YYYY-MM-DD>.md`：**唯一事实底账**，只追加从不覆盖；去重、续挖停点、汇总一律全量读取所有日期文件。
  - `$ALLLOG_DATA_ROOT/素材/整理/<YYYY-MM-DD>.md`：按项目归组的派生快照（同日覆盖重生成），只服务下游简历制作，不参与 alllog 任何读取与判定。
- 单行条目格式（`## MM-DD` 分节）：
  ```markdown
  ## 08-16
  - [项目名] 做了什么 + 用了什么技术 + 结果/量化（缺失记"待补充"，禁止编造）
  ```

## 记录 · 模式 B：随手记录（零跳转）

1. 取 `$TODAY=$(date +%F)`，定位 `$ALLLOG_DATA_ROOT/素材/日志/$TODAY.md`（不存在则创建含目录）。
2. 执行**跨文件去重**：读取 `素材/日志/` 下**所有** `.md`（不看 `整理/`）；若项目名相同且要点语义相同 → 跳过提示；同项目不同要点 → 正常追加。
3. 以 `## MM-DD` 分节追加 `- [项目名] <一句话或 STAR 要点>`，缺失量化记“待补充”，绝不编造；只追加从不覆盖历史条目。

## 记录 · 模式 A（主动梳理）与汇总

- **模式 A**：必须读取 [references/five-sources.md](references/five-sources.md)（严格使用五段给死脚本）与 [references/curation-and-summary.md](references/curation-and-summary.md)（按业务主线聚类、去黑话/去 AI 痕迹、同屏附五源覆盖度回执、过闸口③确认后再跨文件去重落盘）。
- **汇总**：必须读取 [references/curation-and-summary.md](references/curation-and-summary.md)，全量读取 `素材/日志/*.md` 合成当日快照 `$ALLLOG_DATA_ROOT/素材/整理/$TODAY.md`（绝不动 `日志/`）。
