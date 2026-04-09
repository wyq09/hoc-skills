# hoc-skills

老乡鸡风格家常菜复刻 Skill（`cooklikehoc`），数据源自 [CookLikeHOC](https://github.com/Gar-b-age/CookLikeHOC)。

## 一句话安装（OpenClaw / 小龙虾生态）

已装 [OpenClaw](https://docs.openclaw.ai/tools/skills) CLI 时，在终端执行（**仅支持 HTTPS**）：

```bash
openclaw skills add https://github.com/wyq09/hoc-skills
```

- 一般会克隆到 `~/.openclaw/skills/`，可用 `openclaw skills list` 确认。
- **控制面板**：Skills 里若有「从 URL 添加」，粘贴同一 HTTPS 地址即可。
- 若你的版本只有 ClawHub _slug_ 安装（`openclaw skills install <slug>`），需先把本仓库发布到 [ClawHub](https://clawhub.ai)，或使用下方手动方式。

**手动（任意 Agent 宿主通用）**：

```bash
git clone https://github.com/wyq09/hoc-skills.git ~/.openclaw/skills/hoc-skills
```

（工作区优先加载时，可改为克隆到当前项目下的 `skills/hoc-skills`。）

---

**给 AI Agent**：请先阅读 [`AGENTS.md`](./AGENTS.md)，再读 `SKILL.md`。

**给人**：Cursor / Claude Code 等可将本仓库目录加入 skills；说明见 `AGENTS.md`。
