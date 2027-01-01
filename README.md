# No AI smell skill

给 Agent 用的写作与前端规则：去掉文本里的 AI 模板痕迹，约束注释、排版和 React 界面输出。仓库根目录的 `SKILL.md` 就是技能本体。

## 安装

克隆到任意一个 DSH 扫描的 skills 目录，目录名用 `no-ai-smell`：

```powershell
git clone https://github.com/Qxyz17/no-ai-smell-skill.git "$HOME\.agents\skills\no-ai-smell"
```

也可以放进项目的 `.dsh/skills/no-ai-smell` 或 `.agents/skills/no-ai-smell`，以及用户目录的 `~/.dsh/skills/no-ai-smell`。DSH 自动发现，新会话即可加载。

## 用法

用户说“太 AI 了”“去 AI 味”“改得像人写的”“remove AI smell”时加载；没明确提这些词时，Humanizer-zh 那部分规则也默认自动执行。

## 文件

- `SKILL.md`：frontmatter 加 No AI smell 自有规则、Humanizer-zh、Taste Skill 2.6。
- `demolab/`：来自 google-gemini/demolab 的四个独立技能，原目录结构和脚本、参考文件都保留，入口是 `demolab/skills/<name>/SKILL.md`，许可证在 `demolab/LICENSE`。

## 许可

Apache License 2.0
