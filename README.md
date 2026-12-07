## Education

- [Learn a New Topic Systematically](education/learn-a-new-topic.md) — Learn an unfamiliar subject through a knowledge map, a sourced real-world case, staged explanations, and adaptive checks.
- [Full-Sentence English Study Workflow — Books and TV](education/full-sentence-study-workflow-books-tv.md) — Build a source-verified English study system with Codex for analysis and SiliconFlow HY for Chinese Meaning translations.

## Skills and Plugin

This repository is also a skills-only Plugin for ChatGPT and Codex. The original
Markdown prompts remain available for copying, while the Skills provide
automatically discoverable workflows.

### Included Skills

- `learn-new-topic` — Teach a complete beginner with a knowledge map, a
  researched real-world case, staged explanations, and understanding checks.
- `cs-tutor` — Teach a computer-science concept picture-first: an HTML lesson
  page with a brief version, real diagrams, and an everyday-analogy picture,
  then one Socratic question at a time until you can apply and explain it.

### Install for local testing

Add this repository as a plugin marketplace:

```bash
codex plugin marketplace add jinyu-cai/prompt-skills --ref main
```

Then open the ChatGPT desktop app, select ChatGPT **Work** or **Codex**, open
**Plugins**, choose the marketplace source, and install **Prompt Skills**.

### Use a skill in Claude Code or Antigravity

Each folder in `plugins/prompt-skills/skills/` is a standard Agent Skill. Copy
or symlink it into the agent's skills folder:

- Claude Code: `~/.claude/skills/<skill-name>/`
- Antigravity: `~/.gemini/config/skills/<skill-name>/`

Then call it by name, for example `/cs-tutor TCP handshake`.

### ChatGPT web availability

Skills bundled in Plugins can run in ChatGPT **Work** on the web. A local
marketplace is used for desktop development and testing. To make this Plugin
available on the web, publish it to the universal Plugins Directory or share
the locally installed Plugin with an eligible ChatGPT workspace.

In a regular ChatGPT conversation without Work or Plugins access, copy and use
the Markdown prompt from the Education section instead.
