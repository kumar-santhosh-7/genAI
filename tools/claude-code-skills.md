---
title: Claude Code skills (30 picks by job)
category: extension
website:
repo:
licence: varies by skill
language:
version_reviewed:
tags: [claude-code, skills, plugins, agents]
created: 2026-12-19
updated: 2026-12-19
last_verified: 2026-12-19
---

# Claude Code skills (30 picks by job)

> A skill is a folder with a `SKILL.md` that teaches Claude Code a task or a way of working. This note lists 30 third-party skills and plugins sorted by job. For each one it gives the GitHub repo, what the project says it does, its licence and the install commands from its README.

Every repo, description, licence and command below was checked against the project's GitHub page and README on 2026-12-19. Projects change, so if a command fails, check the repo's README.

## How skills work

- At the start of each session, Claude reads the name and description of every installed skill. It loads the full instructions only when a task calls for them. So each installed skill costs a little context, even when it is never used.
- Many of these projects ship as **plugins**, which bundle skills with commands, hooks or agents. A plugin is installed from a **marketplace**, which is a Git repo with a `.claude-plugin/marketplace.json` file.

## Installing: the general patterns

```bash
# 1. Plugin marketplace, inside Claude Code
/plugin marketplace add owner/repo          # register the repo's marketplace
/plugin install plugin-name@marketplace     # install a plugin from it
/plugin                                     # or browse and install from the menu
# The same from the terminal:
claude plugin marketplace add owner/repo
claude plugin install plugin-name@marketplace

# 2. The open skills CLI (works with Claude Code and other agents)
npx skills add owner/repo                   # pick the skills to install when asked
npx skills add owner/repo --list            # see what the repo contains first

# 3. By hand: copy a folder that contains SKILL.md, then restart Claude Code
git clone https://github.com/owner/repo
cp -r repo/skill-name ~/.claude/skills/
```

Type `/skills` in Claude Code to see what is installed.

## Add them one at a time

Pick the job that matches your work and add one skill a week. Use each new skill on real work for a full week before adding the next.

- **Less to read.** Fewer installed skills give Claude fewer descriptions to choose from, so it picks better.
- **You can see what changed.** If answers get better or worse, you know which skill caused it.
- **No clashes.** Two skills that both tell Claude how to plan can conflict.
- **Remove freely.** If a skill never fires in a week of real work, delete it.

Skills, plugins and their installers are third-party code. They run with your agent's access, and some installers change your agent's settings. Read the repo before you install. Of these 30, only `anthropics/skills` is made by Anthropic.

## At a glance

| Job | Skill | Repo | Licence | How it installs |
|---|---|---|---|---|
| Writing code | Superpowers | [obra/superpowers](https://github.com/obra/superpowers) | MIT | Plugin (official marketplace) |
| Writing code | Matt Pocock Skills | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT | Plugin (official marketplace), skills CLI |
| Writing code | ECC | [affaan-m/ECC](https://github.com/affaan-m/ECC) | MIT | Own installer, plugin |
| Writing code | Karpathy Skills | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | None stated | Plugin, or one CLAUDE.md file |
| Writing code | Ponytail | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | MIT | Plugin |
| Writing code | Agent Skills | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | MIT | Skills CLI, plugin |
| Research | Graphify | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Apache-2.0 | Python CLI, then `graphify install` |
| Research | Agent Reach | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | MIT | The agent installs it from a doc |
| Research | Understand Anything | [KnowifyLab/Understand-Anything](https://github.com/KnowifyLab/Understand-Anything) | MIT | Plugin |
| Research | Last 30 Days | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | MIT | Plugin, skills CLI |
| Research | Career Ops | [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | MIT | Own installer |
| Research | Rea | [morluto/rea](https://github.com/morluto/rea) | MIT | Own installer |
| Saving tokens and workflow | gstack | [garrytan/gstack](https://github.com/garrytan/gstack) | MIT | Clone and run setup |
| Saving tokens and workflow | Caveman | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Apache-2.0 | Own installer |
| Saving tokens and workflow | Claude-Mem | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | Apache-2.0 | Own installer, plugin |
| Saving tokens and workflow | Headroom | [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Apache-2.0 | Python CLI that wraps Claude Code |
| Saving tokens and workflow | GSD Core | [open-gsd/gsd-core](https://github.com/open-gsd/gsd-core) | MIT | Own installer |
| Saving tokens and workflow | BMAD Method | [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | Custom (see LICENSE) | Own installer, plugin |
| Design | UI UX Pro Max | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | MIT | Plugin |
| Design | Taste | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | MIT | Plugin, skills CLI |
| Design | Archify | [tt-a1i/archify](https://github.com/tt-a1i/archify) | Apache-2.0 | Skills CLI |
| Design | Impeccable | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Apache-2.0 | Own installer, plugin |
| Design | PPT Master | [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | MIT | Clone, then pip install |
| Design | Diagram Design | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | MIT | Skills CLI, plugin |
| Writing and video | Anthropic Skills | [anthropics/skills](https://github.com/anthropics/skills) | Varies by skill | Plugin |
| Writing and video | OpenMontage | [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | AGPL-3.0 | Clone, then make setup |
| Writing and video | HyperFrames | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Apache-2.0 | Skills CLI, plugin |
| Writing and video | Humanizer | [blader/humanizer](https://github.com/blader/humanizer) | MIT | Plugin |
| Writing and video | I Have ADHD | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | MIT | Plugin |
| Writing and video | Marketing Skills | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT | Skills CLI, plugin |

## Writing code

### Superpowers

- **Repo:** https://github.com/obra/superpowers (MIT)
- **What it is:** A skills framework and development method for coding agents. It makes the agent plan and test before it writes code.

```bash
/plugin install superpowers@claude-plugins-official
# or from the author's own marketplace
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

### Matt Pocock Skills

- **Repo:** https://github.com/mattpocock/skills (MIT). Site: https://aihero.dev/skills
- **What it is:** Engineering skills taken from the author's own `.agents` directory.

```bash
claude plugin install mattpocock-skills@claude-plugins-official
# or with the skills CLI (add -a <agent> to target another agent)
npx skills@latest add mattpocock/skills
```

### ECC

- **Repo:** https://github.com/affaan-m/ECC (MIT). Site: https://ecc.tools
- **What it is:** A large pack of skills, rules, memory, security checks and agents for Claude Code, Codex, OpenCode, Cursor and others.

```bash
npx ecc-universal@2.2.3 setup          # guided setup, the README's recommended route
# or as a Claude Code plugin
/plugin marketplace add https://github.com/affaan-m/ECC
/plugin install ecc@ecc
```

The README pins the installer version (2.2.3 when checked). Use the version it shows today. To remove ECC: `npx ecc-universal@<version> uninstall --dry-run`, then run it without `--dry-run`.

### Karpathy Skills

- **Repo:** https://github.com/multica-ai/andrej-karpathy-skills (no licence file). It used to be `forrestchang/andrej-karpathy-skills`, and the old address redirects here.
- **What it is:** A single `CLAUDE.md` file that improves Claude Code's coding behaviour. It is based on Andrej Karpathy's observations about common LLM coding mistakes.

```bash
/plugin marketplace add multica-ai/andrej-karpathy-skills
/plugin install andrej-karpathy-skills@karpathy-skills
# or append the file to your project's CLAUDE.md
curl https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md >> CLAUDE.md
```

### Ponytail

- **Repo:** https://github.com/DietrichGebert/ponytail (MIT). Site: https://ponytail.dev
- **What it is:** Makes the agent write as little code as possible, on the principle that the best code is the code you never write.

```bash
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

### Agent Skills (Addy Osmani)

- **Repo:** https://github.com/addyosmani/agent-skills (MIT). Site: https://skills.addy.ie
- **What it is:** Production engineering skills for coding agents, with commands `/spec`, `/plan`, `/build`, `/test`, `/review` and `/ship`.

```bash
npx skills add addyosmani/agent-skills --list                      # browse first
npx skills add addyosmani/agent-skills --skill test-driven-development
npx skills add addyosmani/agent-skills                             # install everything
# or as a plugin
/plugin marketplace add addyosmani/agent-skills
/plugin install agent-skills@addy-agent-skills
```

## Research

### Graphify

- **Repo:** https://github.com/Graphify-Labs/graphify (Apache-2.0). Site: https://graphify.com. The default branch is `v8`.
- **What it is:** Turns a codebase, with its docs, SQL schemas, configs and PDFs, into a knowledge graph you can query. Parsing happens locally, and no vector store is involved.

```bash
uv tool install graphifyy      # or: pipx install graphifyy
graphify install               # registers the /graphify skill with your assistant
# then, inside Claude Code:
/graphify .
```

The PyPI package is `graphifyy`, with two y's. Other `graphify*` packages on PyPI are not part of this project.

### Agent Reach

- **Repo:** https://github.com/Panniantong/Agent-Reach (MIT). The README is in Chinese.
- **What it is:** Lets an agent read and search X (Twitter), Reddit, YouTube, GitHub, Bilibili and XiaoHongShu through one CLI, with no API fees.
- **Install:** The README tells you to paste a line like this into your agent. The agent then follows the linked guide, installing `uv` if needed and keeping everything in `~/.agent-reach/`.

```text
Install Agent Reach for me: https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md
```

The PyPI package called `agent-reach` is not this project. Read `docs/install.md` before asking an agent to follow it.

### Understand Anything

- **Repo:** https://github.com/KnowifyLab/Understand-Anything (MIT). Site: https://understand-anything.com. It used to be `Egonex-AI/Understand-Anything`, and the old address redirects here.
- **What it is:** Turns code into an interactive knowledge graph that you can explore, search and ask questions about.

```bash
/plugin marketplace add KnowifyLab/Understand-Anything
/plugin install understand-anything
```

### Last 30 Days

- **Repo:** https://github.com/mvanhorn/last30days-skill (MIT)
- **What it is:** Researches what people said about a topic in the last 30 days across Reddit, X, YouTube, TikTok, Hacker News, Polymarket and more.

```bash
/plugin marketplace add mvanhorn/last30days-skill
/plugin install last30days
# or
npx skills add mvanhorn/last30days-skill -g -a claude-code
```

### Career Ops

- **Repo:** https://github.com/career-ops-hq/career-ops (MIT). Site: https://career-ops.org
- **What it is:** A local job-search agent. It scores job postings against your CV, tailors a resume and cover letter, helps you prepare for interviews and tracks your applications. You submit the applications yourself.

```bash
npx @santifer/career-ops init
claude                                  # open Claude Code in the new folder
npx playwright install chromium         # only needed for PDF output
```

### Rea

- **Repo:** https://github.com/morluto/rea (MIT). Site: https://rea.tools
- **What it is:** Reverse engineering for agents, from an app's behaviour down to its native binaries.

```bash
# needs Node.js; run it from a trusted folder outside the project you will analyze
npx rea-agents setup
```

The full setup guide is at https://rea.tools/get-started/

## Saving tokens and workflow

### gstack

- **Repo:** https://github.com/garrytan/gstack (MIT)
- **What it is:** Review, QA, a guard against destructive commands, and pull requests that carry evidence of their testing, for code written by agents.

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup
```

### Caveman

- **Repo:** https://github.com/JuliusBrussee/caveman (Apache-2.0). Docs: https://docs.caveman.so/caveman
- **What it is:** A skill plus a local proxy that gives shorter answers and smaller tool output. The original output can always be recovered.

```bash
npx @caveman-ai/cli@latest      # needs Node.js 22.13+
caveman setup                   # reopens the setup screen later
```

The installer finds your agents and logins and shows what it will change before it changes anything.

### Claude-Mem

- **Repo:** https://github.com/thedotmack/claude-mem (Apache-2.0). Site: https://claude-mem.ai
- **What it is:** Records what the agent does in each session, compresses it with AI, and feeds the relevant parts into later sessions.

```bash
npx claude-mem install
# or
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

### Headroom

- **Repo:** https://github.com/headroomlabs-ai/headroom (Apache-2.0). Docs: https://docs.headroomlabs.ai/docs
- **What it is:** Compresses tool output, logs, files and RAG chunks before they reach the model. It comes as a library, a proxy and an MCP server. The project claims about 20% fewer tokens for coding agents.

```bash
uv tool install --python 3.13 "headroom-ai[all]"   # or: pip install "headroom-ai[all]"
headroom wrap claude                               # run Claude Code through Headroom
```

### GSD Core (formerly Get Shit Done)

- **Repo:** https://github.com/open-gsd/gsd-core (MIT). Site: https://opengsd.net. The original repo, `gsd-build/get-shit-done`, is archived and points here.
- **What it is:** Meta-prompting, context engineering and spec-driven development for Claude Code. It plans and builds step by step.

```bash
npx @opengsd/gsd-core@latest
# then, inside Claude Code:
/gsd-new-project      # new project
/gsd-onboard          # existing codebase
```

### BMAD Method

- **Repo:** https://github.com/bmad-code-org/BMAD-METHOD (custom licence; GitHub can't classify it, so read `LICENSE`)
- **What it is:** Breakthrough Method for Agile AI-Driven Development, which runs an agile team of agent roles inside Claude Code.

```bash
npx bmad-method install -m method -t claude-code -y
# or as plugins
/plugin marketplace add bmad-code-org/bmad-plugins
/plugin install bmad-method@bmad
/plugin install bmad-core-tools@bmad
```

## Design

### UI UX Pro Max

- **Repo:** https://github.com/nextlevelbuilder/ui-ux-pro-max-skill (MIT). Site: https://www.uupm.cc/
- **What it is:** UI and UX design knowledge for building professional interfaces on several platforms.

```bash
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

### Taste

- **Repo:** https://github.com/Leonxlnx/taste-skill (MIT). Site: https://tasteskill.dev
- **What it is:** Gives coding agents design taste, through art direction, reference images and a check in the browser, so pages don't look like generic AI output.

```bash
/plugin marketplace add Leonxlnx/taste-skill
/plugin install taste-skill@taste-skill
# or
npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"
```

### Archify

- **Repo:** https://github.com/tt-a1i/archify (Apache-2.0). Site: https://archify.si
- **What it is:** Turns an idea, a plan or a codebase into an interactive diagram or a one-page answer. It has 10 diagram types, an architecture diagnosis, story videos and pull-request walkthroughs.

```bash
npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent claude-code --global --copy --yes
```

### Impeccable

- **Repo:** https://github.com/pbakaus/impeccable (Apache-2.0). Site: https://impeccable.style
- **What it is:** Design vocabulary for coding agents. You steer with commands like *polish* and *bolder*, review with *critique* and *audit*, and catch generic AI design before it ships.

```bash
npx impeccable install          # finds your tools, offers project or global install and a design hook
# or, inside Claude Code
/plugin marketplace add pbakaus/impeccable
/plugin                         # then install Impeccable from the menu
```

### PPT Master

- **Repo:** https://github.com/hugohe3/ppt-master (MIT). Examples: https://hugohe3.github.io/ppt-master-examples/
- **What it is:** Turns documents or topics into native PowerPoint decks, with real shapes, transitions, charts and tables, narration from speaker notes, and your own `.pptx` templates.

```bash
# needs Python 3.10–3.14
git clone https://github.com/hugohe3/ppt-master.git
cd ppt-master
pip install -r requirements.txt
# then open the folder in Claude Code and ask for a deck
```

Windows needs a few extra steps, covered in the [Windows installation guide](https://github.com/hugohe3/ppt-master/blob/main/docs/windows-installation.md).

### Diagram Design

- **Repo:** https://github.com/cathrynlavery/diagram-design (MIT). Site: https://diagramdesign.dev
- **What it is:** Editorial-style diagrams as self-contained HTML and SVG, with 54 diagram types.

```bash
npx skills add cathrynlavery/diagram-design
# or
/plugin marketplace add cathrynlavery/diagram-design
/plugin install diagram-design@diagram-design
```

## Writing and video

### Anthropic Skills

- **Repo:** https://github.com/anthropics/skills (licence varies by skill; there is no repo-wide licence)
- **What it is:** Anthropic's public repository of Agent Skills. It includes the document skills for Word, PDF, PowerPoint and Excel, plus example skills.

```bash
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

### OpenMontage

- **Repo:** https://github.com/OpenMontageInc/OpenMontage (AGPL-3.0). Site: https://openmontage.video/
- **What it is:** An open-source video production system. It turns a plain-language prompt into a finished video, covering the script, animation, voice-over, editing and rendering.

```bash
git clone https://github.com/OpenMontageInc/OpenMontage.git
cd OpenMontage
make setup
# then open the folder in Claude Code and describe the video you want
```

### HyperFrames

- **Repo:** https://github.com/heygen-com/hyperframes (Apache-2.0). Site: https://hyperframes.studio
- **What it is:** An open-source AI video editor from HeyGen. You write HTML and it renders MP4.

```bash
npx skills add heygen-com/hyperframes        # choose "Core Skills" when asked
# or
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
```

### Humanizer

- **Repo:** https://github.com/blader/humanizer (MIT)
- **What it is:** Removes signs of AI-generated writing from text.

```bash
/plugin marketplace add blader/humanizer
/plugin install humanizer@humanizer
```

### I Have ADHD

- **Repo:** https://github.com/ayghri/i-have-adhd (MIT)
- **What it is:** Makes the agent give the answer first instead of burying it, for ADHD-friendly output.

```bash
claude plugin marketplace add ayghri/i-have-adhd
claude plugin install i-have-adhd@i-have-adhd
```

### Marketing Skills

- **Repo:** https://github.com/coreyhaines31/marketingskills (MIT). Site: https://marketing-skills.com
- **What it is:** Marketing skills covering conversion-rate optimization, copywriting, SEO, analytics and growth engineering.

```bash
npx skills add coreyhaines31/marketingskills --list                  # browse
npx skills add coreyhaines31/marketingskills --skill cro copywriting
# or
/plugin marketplace add coreyhaines31/marketingskills
/plugin install marketing-skills
```

## My notes

Which job is mine, which skills I tried, and whether each one earned its place.

## Sources

- Each project's GitHub repo and README, linked above, checked on 2026-12-19.
- The selection of 30 projects and the advice to add one skill at a time come from "The Skill Plan" guide by Ash & Claude (December 2026).
