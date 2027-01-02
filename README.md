# No AI smell skill

给 Agent 用的写作与前端规则：去掉文本里的 AI 模板痕迹，约束注释、排版和 React 界面输出。仓库根目录的 `SKILL.md` 就是技能本体，按 Agent Skills 的目录约定加载，不绑定具体客户端。

## 安装

### npx skills

```bash
npx skills add Qxyz17/no-ai-smell-skill --skill no-ai-smell -g
```

`-g` 装到用户目录；不传则装进当前项目。目标客户端可用 `-a <agent>` 指定，例如 `-a claude-code`；`npx skills add Qxyz17/no-ai-smell-skill --list` 可以先看仓库里能识别出的技能。

### 手动克隆

克隆到任意支持 Agent Skills 的客户端会扫描的 skills 目录，目录名用 `no-ai-smell`：

```bash
git clone https://github.com/Qxyz17/no-ai-smell-skill.git ~/.agents/skills/no-ai-smell
```

也可以放进项目的 `.agents/skills/no-ai-smell`，或客户端自己的 skills 目录（例如 Claude Code 的 `~/.claude/skills/no-ai-smell`、DSH 的 `~/.dsh/skills/no-ai-smell` 或 `~/.agents/skills/no-ai-smell`）。Windows 下把 `~` 换成 `%USERPROFILE%`。

## 用法

用户说“太 AI 了”“去 AI 味”“改得像人写的”“remove AI smell”时加载；没明确提这些词时，Humanizer-zh 那部分规则也默认自动执行（相对上游的改动见 `THIRD-PARTY-NOTICES.md`）。

## 文件

- `SKILL.md`：frontmatter 加 No AI smell 自有规则、Humanizer-zh、Taste Skill 2.6。
- `THIRD-PARTY-NOTICES.md`：第三方来源、许可、修改声明。
- `references/`、`subskills/`、`library/`、`scripts/`、`assets/`、`tools/`：Taste Skill 的完整原文和配套文件，来自 Leonxlnx/taste-skill 的 `codex/v2.6.1` 分支 `skills/taste-skill/`，原目录结构逐字节保留。`SKILL.md` 里 Taste Skill 段落引用的相对路径直接指向这些目录，不需要再拉原仓库。
- `demolab/`：来自 google-gemini/demolab 的四个独立技能，原目录结构和脚本、参考文件都保留，入口是 `demolab/skills/<name>/SKILL.md`，许可证在 `demolab/LICENSE`。

## 许可

本仓库自身内容按 Apache License 2.0 发布，见 `LICENSE`。随附第三方内容按各自许可：Taste Skill 为 MIT，见 `LICENSE-tasteskill`；demolab 为 Apache-2.0，见 `demolab/LICENSE`；Humanizer-zh 为 MIT，声明与许可全文见 `THIRD-PARTY-NOTICES.md`。
