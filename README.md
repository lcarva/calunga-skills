# Calunga Skills

[Agent Skills](https://agentskills.io/specification) for the
[Calunga](https://github.com/calungaproject) project.

## Available Skills

| Skill | Description |
|---|---|
| [backport-cve-fix](skills/backport-cve-fix/SKILL.md) | Backport a security fix for a known CVE or PYSEC advisory to an older version of a Python package |

## Usage

These skills work with any agent that supports the
[Agent Skills](https://agentskills.io/specification) format, including
[Claude Code](https://docs.anthropic.com/en/docs/claude-code),
[GitHub Copilot](https://github.com/features/copilot), and
[OpenAI Codex](https://openai.com/index/codex/).

Clone this repo, then symlink individual skill directories into a location
where your agent discovers skills. Agents typically scan `~/.agents/skills/`
(user-level) and `<project>/.agents/skills/` (project-level). Each skill
must appear as a direct subdirectory, e.g.
`~/.agents/skills/backport-cve-fix/SKILL.md`.
