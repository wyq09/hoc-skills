# hoc-skills — Agent 阅读指南

本仓库是 **老乡鸡家常烹饪技能（cooklikehoc）** 的可安装包，供 Cursor / Claude Code 等 Agent 通过 Skill 机制加载。

## 必读顺序

1. **`SKILL.md`** — 技能入口：触发条件（YAML `description`）、用户角色、完整工作流程、输出模板、注意事项。
2. **`references/recipe_index.md`** — 本地菜品索引：不确定菜名/分类时先查此文件，勿凭空猜路径。
3. **`evals/evals.json`** — 评测用例：自测或 CI 时可对照 `prompt` / `expected_output`。

## 执行菜谱时的硬规则

- **数据来源**：菜谱正文只从上游仓库拉取，不要编造配比或步骤。  
  - Raw URL：`https://raw.githubusercontent.com/Gar-b-age/CookLikeHOC/main/{分类}/{菜名}.md`  
  - 路径含中文时必须 URL 编码（`SKILL.md` 内已有 Python 示例）。
- **份量**：默认按 2–4 人份缩放；用户指定人数则按人数；保持比例，数值取家庭合理精度（见 `SKILL.md`）。
- **交叉引用**：菜谱内链到 `/配料/xxx.md` 时，先完成主菜说明，再说明配料可买成品或按需再拉取配料文件。
- **合规表述**：数据来自开源整理，非老乡鸡官方；配料未公开处须如实说明。

## 仓库结构

| 路径 | 用途 |
|------|------|
| `SKILL.md` | Skill 定义与操作说明（含 frontmatter） |
| `references/recipe_index.md` | 分类与菜名清单 |
| `evals/evals.json` | 技能评测条目 |

## 安装到客户端

将整个目录放入宿主环境的 skills 目录（例如 Cursor 的 skills 或 Claude 的 `~/.claude/skills/`），确保 Agent 能发现 `SKILL.md` 的 `name` 与 `description` 字段。

## 维护提示

- 上游 CookLikeHOC 增删菜时，同步更新 `references/recipe_index.md`。
- 改触发范围时只改 `SKILL.md` 顶部 `description`，避免与正文矛盾。
