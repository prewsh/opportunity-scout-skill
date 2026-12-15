# Opportunity Scout

Build the career research agent from the Prompt Africa and Web3 Ladies workshop. The skill learns what you’re looking for, checks official listings, and saves a shortlist you can act on. It can also audit your career positioning and help you plan what to build at a hackathon.

## Install in Codex

1. Create an empty local folder for your agent, such as `my-opportunity-scout`. Open that folder as a project in Codex.
2. Paste this prompt into Codex.

   > Install the skill at https://github.com/prewsh/opportunity-scout-skill/tree/main/skills/opportunity-scout in this project’s .agents/skills/ directory. Copy the whole skill folder, including assets and references. Then use it to set up my personal Opportunity Scout. Interview me first. Keep my profile here and wait for me to request a test run.

3. If the skill isn’t listed yet, start a fresh Codex session in the project. Ask `$opportunity-scout Run a manual test and show me the report.`

## Install in Claude Code

1. Create an empty local project folder and start Claude Code from it.
2. Paste this prompt into Claude Code.

   > Pull https://github.com/prewsh/opportunity-scout-skill and copy skills/opportunity-scout into this project’s .claude/skills/ directory, with its assets and references. Then set up my personal Opportunity Scout. Interview me first. Keep my profile here and wait for me to request a test run.

3. If the skill isn’t listed yet, restart Claude Code in the project. Enter `/opportunity-scout Run a manual test and show me the report.`

### Manual installation

From your agent project, run the first command, then the two commands for your tool. You can also extract the workshop ZIP and use its `skills/opportunity-scout` directory as the copy source.

```sh
git clone https://github.com/prewsh/opportunity-scout-skill.git ../opportunity-scout-skill

# Codex
mkdir -p .agents/skills
cp -R ../opportunity-scout-skill/skills/opportunity-scout .agents/skills/

# Claude Code
mkdir -p .claude/skills
cp -R ../opportunity-scout-skill/skills/opportunity-scout .claude/skills/
```

Use the [Codex skill documentation](https://developers.openai.com/codex/skills) or [Claude Code skill documentation](https://code.claude.com/docs/en/skills) for discovery and install locations.

## Use the skill

- **Set up your project.** Answer the agent’s questions about your goals, location, time zone, and the kinds of opportunities you want. Add an optional résumé to the local `inputs/` folder.
- **Audit your positioning.** Ask “Review my public profile and portfolio against my goals and write `POSITIONING.md`.”
- **Run your first search.** Ask “Find open fellowships and speaking opportunities I’m eligible for. Check official pages and save today’s report.” Try sources and categories that fit your goals.
- **Plan a hackathon entry.** Ask “Check this hackathon’s brief and suggest one project I can demo by the deadline.” Include the official link.
- **Schedule after a manual run.** Check the links and eligibility in the first report. If your host supports scheduling, ask to run the skill at a time you choose. In Codex, you can request a project automation. In Claude Code, use a supported scheduling option in your environment or run the command manually. Confirm the runner can search the web and write to the same workspace. Email delivery requires a connected mail tool and your authorization.

The scout stores your preferences in `PROFILE.md`, your audit in `POSITIONING.md`, reports in `reports/`, and previously reported listings in `HISTORY.csv`. Keep these files and any résumés in your private workspace. Share the skill folder and this guide when publishing your own copy.

## Workshop

- [Watch the Web3 Ladies replay](https://www.youtube.com/watch?v=3sKqMZRu1TY)
- [Open the workshop site](https://prompt-africa-agent-workshop.woodsygoat512.chatgpt.site)
- [Read Prompt Africa’s introduction to AI skills](https://promptafrica.substack.com/p/ai-skills-explained-how-to-package)
