# Third-Party Notices / 第三方声明

本仓库自身内容按 Apache License 2.0 发布，见 [LICENSE](LICENSE)。以下第三方内容随本仓库分发或作为来源被引用，各按原许可使用。凡标注“修改”的，即为本仓库对上游原文所做的改动。

## 汇总

| 组件 | 版权 | 许可 | 在本仓库的位置 | 是否修改 |
| --- | --- | --- | --- | --- |
| Humanizer-zh（op7418） | Copyright (c) 2026 歸藏 | MIT | `SKILL.md` 的 `# Humanizer-zh` 段落 | 是：删除 frontmatter，激活条件改为默认生效 |
| Taste Skill（Leonxlnx/taste-skill） | Copyright (c) 2026 Leonxlnx | MIT | `SKILL.md` 中的 Taste Skill 段落；`references/`、`subskills/`、`library/`、`scripts/`、`assets/`、`tools/`；`LICENSE-tasteskill` | 否：逐字节复制（根 `SKILL.md` 段落仅换行统一为 LF） |
| demolab（google-gemini/demolab） | Google Gemini / demolab contributors | Apache-2.0 | `demolab/`、`demolab/LICENSE` | 否：逐字节复制 |
| blader/humanizer | Copyright (c) 2025 Siqi Chen | MIT | 未单独收录，作为 Humanizer-zh 的结构来源被引用 | 否 |
| hardikpandya/stop-slop | Copyright (c) 2025 Hardik Pandya | MIT | 未单独收录，作为 Humanizer-zh 的参考来源被引用 | 否 |
| Wikipedia: Signs of AI writing | Wikipedia contributors | CC BY-SA 4.0 | 未收录正文，仅在 Humanizer-zh 来源清单中引用 | 否 |
| deepseek-stack（aicodeking） | Copyright (c) 2026 AICodeKing | MIT | 旧版本曾合并在 `deepseek-stack.md`，提交 `51b5dff` 已移除，当前树中不包含其内容 | 当时曾改写措辞 |

## 1. Humanizer-zh

- 上游：https://github.com/op7418/Humanizer-zh
- 取用版本：`main` 分支 `SKILL.md` 的正文（上游 metadata 标注 revision 2026-09-23）。
- 位置：本仓库 `SKILL.md` 的 `# Humanizer-zh` 段落。
- 修改说明：
  - 删除上游 frontmatter（`name`、`description`、`allowed-tools`、`metadata`）。
  - 激活条件：上游仅在用户显式给出提示词时生效，本仓库改为默认自动生效（见 `SKILL.md` 开头「规则块、生效条件与优先级」）。
  - 在冲突处理中列为低于 No AI smell 自有规则的导入块。
  - 规则正文（`# Humanizer-zh` 之后的内容）与上游该版本一致。
- 上游 metadata 记载的来源：基于 blader/humanizer v3.0.0 与 Humanizer-zh PR 39 的结构修订；参考 hardikpandya/stop-slop。
- 许可：MIT，版权声明：Copyright (c) 2026 歸藏。

## 2. Taste Skill

- 上游：https://github.com/Leonxlnx/taste-skill
- 取用版本：分支 `codex/v2.6.1`，提交 `afa7e533d7f4cae9521e916af84255fc475947b4`，目录 `skills/taste-skill/`。
- 位置：
  - 嵌入在根 `SKILL.md` 中的完整 `SKILL.md` 正文（含 frontmatter、两段 `<!-- full -->` 块）。
  - `references/`（43 个文档）、`subskills/`（15 个子技能，37 个文件）、`library/`（13 个 JSON）、`scripts/`（319 个文件）、`assets/`（5396 个文件）、`tools/`（69 个文件）。
  - `LICENSE-tasteskill` 为上游根 `LICENSE` 原文（MIT，Copyright (c) 2026 Leonxlnx）。
- 随目录保留的子声明：
  - `assets/glyphs/LICENSE.txt`：heroicons@2.2.0，MIT，Copyright (c) Tailwind Labs, Inc.；原文注明 path data 未改动。
  - `assets/icons/lucide-LICENSE.txt`：Lucide Icons，ISC License，Copyright (c) 2026 Lucide Icons and Contributors。
  - `assets/icons/vscode-LICENSE.txt`：vscode-icons，MIT，Copyright The vscode-icons Contributors。
  - `assets/studies/review/LICENSE.txt`：MIT，Copyright (c) 2026 Leonxlnx。
  - `assets/three/vendor/LICENSE`：MIT，Copyright © 2010-2024 three.js authors。
  - 字体：`assets/fonts/`、`assets/identity/fonts/`、`assets/lettering/`、`assets/poster/anybody/` 等目录下的 `OFL.txt`，SIL Open Font License 1.1，各字体版权与许可见对应 `OFL.txt`。
  - 图片与素材署名：`assets/studies/media/*/credits.json`、`assets/exemplars/*/img/credits.json`、`assets/layout/img/credits.json`、`assets/moments/_demo/credits.json`、`assets/scenes/_demo/credits.json`、`assets/sections/credits*.json`、`assets/sections/manifest*.json` 等文件保留了上游的上游来源、作者与许可字段，原样复制，未删改。
- 修改说明：无内容改动；文件按上游原始字节复制。根 `SKILL.md` 中的该段与上游 `skills/taste-skill/SKILL.md` 逐字节一致（仅换行按 LF 存放）。
- 许可：MIT，版权声明：Copyright (c) 2026 Leonxlnx。

## 3. demolab

- 上游：https://github.com/google-gemini/demolab
- 取用版本：提交 `19edd061dae1c4d792928177b7b8a16f0de8e7b6`（`main`）。
- 位置：`demolab/skills/<name>/…`（`deep-research`、`gemini-frontend-design`、`nano-banana-parallax`、`research-visuals` 四个技能，共 11 个文件）以及 `demolab/LICENSE`。
- 修改说明：无，文件逐字节复制；`demolab/LICENSE` 为上游根 `LICENSE`（Apache License 2.0）。上游仓库根目录未提供 `NOTICE` 文件，各技能脚本内的版权头（`Copyright 2026 Google LLC` / `SPDX-License-Identifier: Apache-2.0`）原样保留。
- 许可：Apache-2.0。

## 4. 引用来源（未大规模复制正文）

- blader/humanizer：https://github.com/blader/humanizer ，MIT，Copyright (c) 2025 Siqi Chen。作为 Humanizer-zh 的上游结构来源被引用。
- hardikpandya/stop-slop：https://github.com/hardikpandya/stop-slop ，MIT，Copyright (c) 2025 Hardik Pandya。作为简洁表达与编辑检查的参考来源被引用。
- Wikipedia: Signs of AI writing：https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing ，文本按 CC BY-SA 4.0 许可。作为 AI 写作特征的观察来源被引用，未复制其正文。

## 5. 历史版本中曾包含的 deepseek-stack

- 上游：https://github.com/aicodeking/deepseek-stack ，MIT，Copyright (c) 2026 AICodeKing。
- 早期版本曾把它 29 个技能的正文合并为 `deepseek-stack.md`（面向 DeepSeek 的措辞改为通用模型写法，历史提交可见）。提交 `51b5dff` 之后当前仓库树中不再包含其内容。

## 6. ISC License（Lucide Icons）

```
ISC License

Copyright (c) 2026 Lucide Icons and Contributors

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH
REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY
AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT,
INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM
LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR
OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR
PERFORMANCE OF THIS SOFTWARE.
```

完整原文见 `assets/icons/lucide-LICENSE.txt`。

## 7. MIT License 全文（适用于上面标注 MIT 的组件）

```
MIT License

Copyright notices:
- Humanizer-zh: Copyright (c) 2026 歸藏
- Taste Skill: Copyright (c) 2026 Leonxlnx
- heroicons: Copyright (c) Tailwind Labs, Inc.
- vscode-icons: Copyright The vscode-icons Contributors
- three.js: Copyright © 2010-2024 three.js authors
- blader/humanizer: Copyright (c) 2025 Siqi Chen
- hardikpandya/stop-slop: Copyright (c) 2025 Hardik Pandya
- deepseek-stack: Copyright (c) 2026 AICodeKing

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
