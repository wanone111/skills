# wanone Skills

个人沉淀的 Agent Skills 仓库（`wanone111/skills`），遵循通用 Agent Skills 规范（`skills/<skill-name>/SKILL.md`），适用于 Orca、Antigravity、Claude Code、Codex、Gemini CLI 等工具。

## 已有 Skills

| Skill | 定位 |
| :--- | :--- |
| [`wanone`](skills/wanone/SKILL.md) | wanone 个人高频工具集：涵盖编码设计、方案选型、排障、PR 审阅合入、压测取证、文档写作与子代理宪法（不替代各仓 `AGENTS.md`）。 |

## 目录结构

```text
skills/
  └── wanone/
        ├── SKILL.md              # 极薄总控与按需路由表
        └── references/
              ├── coding-core.md            # 编码实现、SHIT 红线、增量构建与自测
              ├── decision-and-debug.md     # 方案选型、影响面评估、排障与查 how/why
              ├── review-and-pr.md          # 红线清单、独立对抗审查与 PR 清障合入
              ├── verification-and-bench.md # 三值裁决、压测打假、大日志取证与形式化校验
              ├── writing-taste.md          # 内部/公开写作、保真润色与文档减肥
              ├── worker.md                 # Worker 与多子代理宪法（派发首行必读）
              └── evolve-and-frame.md       # 任务升维、跨学科重述与纠偏自进化
```

## 安装与使用

- **跨机器安装**（通过 `skills.sh` CLI）：
  ```bash
  npx skills add wanone111/skills
  ```
- **本地实时生效**：将 `skills/<skill-name>` 目录软链（Windows Junction / Linux symlink）到各 Agent 的 skills 目录（如 `~/.agents/skills`、`~/.gemini/skills`、`~/.claude/skills`、`~/.codex/skills`、`~/.cc-switch/skills` 或 Orca Bot 的 `skills/`）。

## 编写原则

- **短而硬**：只写能改变决策的规则与稳定边界，不堆废话和易过时的仓库内部路径；能转 Lint/CI 的不留文字。
- **触发条件清晰**：`description` 明确说明适用与不适用场景。
- **按需加载**：主 `SKILL.md` 保持精简可扫读，长专项放 `references/`。
