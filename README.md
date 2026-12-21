# xdanger.skills

Personal collection of [Claude Code Skills](https://docs.anthropic.com/en/docs/claude-code/skills) for extending AI agent capabilities.

## Skills

| Skill                                       | Description                                                                          |
| ------------------------------------------- | ------------------------------------------------------------------------------------ |
| [git-commit](skills/git-commit)             | Conventional Commits + Gitmoji 标准化原子提交                                        |
| [human-comms](skills/human-comms)           | 真人沟通：面向外部顾问、银行、合作方与同事校准邮件、短信与 IM，重留白与外柔内硬      |
| [tech-comms](skills/tech-comms)             | 技术协作与 AI 交接：面向评审、文档读者与下游 Agent，重消歧、边界与只定 WHAT 不定 HOW |
| [deep-dive](skills/deep-dive)               | 结构化深度学习：前置铺垫、分层讲解、机制准确的记忆钩子与延伸路径                     |
| [video-generation](skills/video-generation) | Seedance 2.0 AI 视频生成，支持文生视频、图生视频、多模态参考与视频编辑               |
| [pr-shepherd](skills/pr-shepherd)           | 全自动护送 PR 到合并：修复 CI、回应评审、严格门禁校验后合并并清理                    |

## Usage

```bash
npx skills add https://github.com/xdanger/skills --skill git-commit
npx skills add https://github.com/xdanger/skills --skill human-comms
npx skills add https://github.com/xdanger/skills --skill tech-comms
npx skills add https://github.com/xdanger/skills --skill deep-dive
npx skills add https://github.com/xdanger/skills --skill video-generation
npx skills add https://github.com/xdanger/skills --skill pr-shepherd
```

## Structure

```
├── skills/                  # Self-authored skills
│   ├── git-commit/
│   ├── human-comms/
│   ├── tech-comms/
│   ├── deep-dive/
│   ├── video-generation/
│   └── pr-shepherd/
├── .agents/skills/          # Third-party / upstream skills
│   ├── git-commit/
│   └── skill-creator/
├── AGENTS.md                # Agent instructions
└── CLAUDE.md                → AGENTS.md
```

## Development

Install [mise](https://mise.jdx.dev/installing-mise.html). After reviewing `mise.toml`, trust
the repository configuration and provision the pinned AutoCorrect release and JavaScript
dependencies:

```bash
mise trust
mise install
pnpm install --frozen-lockfile
```

Run `pnpm lint` to check the repository or `pnpm format` to apply formatting fixes.

## License

Repository-owned content is licensed under the [MIT License](LICENSE). Bundled third-party
content retains its original terms, including the
[skill-creator license](.agents/skills/skill-creator/LICENSE.txt).
