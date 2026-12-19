---
title: Claude Code skills (The Skill Plan list)
category: extension
website: https://claude.ai/artifact/U3ESUU6PFWFzQbYt5tKBUB
repo:
licence: varies by skill
language:
version_reviewed:
tags: [claude-code, skills, agents]
created: 2026-12-19
updated: 2026-12-19
last_verified: 2026-12-19
---

# Claude Code skills (The Skill Plan list)

> A skill is a folder with a `SKILL.md` that teaches Claude Code a task or a way of working. This note keeps the list of 30 third-party skills from the guide "The Skill Plan", sorted by job, and the guide's main advice: add one skill a week instead of installing all 30.

## Key features

- At the start of every session, Claude reads the name and description of each installed skill. It loads the rest of a skill only when the skill is relevant. So every installed skill costs a little, even when it isn't used. The guide says 140 skills make Claude slower and more confused.
- Skills can be installed with the skills CLI, from a Claude Code plugin marketplace, or by copying the folder by hand.

## Getting started

These are the three ways to install a skill, according to the guide. If one fails, the repo's README has the exact install line.

```bash
# 1. Skills CLI: copies the skill into Claude Code and asks which skills to install
npx skills add owner/repo

# 2. As a plugin, inside Claude Code: add the repo as a marketplace, then install it from the menu
/plugin marketplace add owner/repo
/plugin

# 3. By hand: copy the folder that contains SKILL.md, then restart Claude Code
git clone https://github.com/owner/repo
cp -r repo/skill-name ~/.claude/skills/
```

To see what is installed, type `/skills` in Claude Code.

## When to use it (and when not)

The guide's method is to pick the row that matches your job and add one skill a week. Use each new skill on real work for a full week before adding the next. Its reasons:

- **Less to read.** Fewer installed skills give Claude fewer names and descriptions to choose from, so it picks better.
- **You can see what changed.** If answers get better or worse, you know which skill caused it.
- **No clashes.** Two skills that both tell Claude how to plan can conflict.
- **Remove freely.** If a skill never fires in a week of real work, delete it.

Skills are third-party code and instructions that run with your agent's access. Read a skill's files before you install it. Of these 30, only `anthropics/skills` is made by Anthropic.

## The 30, by job

The descriptions are the guide's claims. They haven't been tested here. On 2026-12-19, every repo below opened on GitHub. That check confirms only that the repos exist; their contents haven't been reviewed.

### Writing code

| # | Skill | What it does (per the guide) | Repo |
|---|---|---|---|
| 1 | Superpowers | Makes Claude plan and test before it writes code | [obra/superpowers](https://github.com/obra/superpowers) |
| 2 | Matt Pocock Skills | Skills for working engineers | [mattpocock/skills](https://github.com/mattpocock/skills) |
| 3 | ECC | A large pack of skills and agents | [affaan-m/ECC](https://github.com/affaan-m/ECC) |
| 4 | Karpathy Skills | A single file that corrects bad coding habits | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) |
| 5 | Ponytail | Writes much less code | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| 6 | Agent Skills | How senior engineers ship | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) |

### Research

| # | Skill | What it does (per the guide) | Repo |
|---|---|---|---|
| 1 | Graphify | Turns a codebase into a map | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) |
| 2 | Agent Reach | Reads Reddit, X and YouTube for you | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) |
| 3 | Understand Anything | A guided tour of any codebase | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) |
| 4 | Last 30 Days | What people said about a topic this month | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) |
| 5 | Career Ops | Finds jobs and tailors your CV | [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) |
| 6 | Rea | Takes any app apart | [morluto/rea](https://github.com/morluto/rea) |

### Burning tokens

The guide's label for this row. It mixes token savers with full workflow packs.

| # | Skill | What it does (per the guide) | Repo |
|---|---|---|---|
| 1 | gstack | A full startup team inside Claude | [garrytan/gstack](https://github.com/garrytan/gstack) |
| 2 | Caveman | Short replies that save tokens | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) |
| 3 | Claude-Mem | Remembers past sessions | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) |
| 4 | Headroom | Shrinks what Claude has to read | [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) |
| 5 | GSD | Plans and builds step by step | [gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done) |
| 6 | BMAD Method | An agile team inside Claude | [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) |

### Design

| # | Skill | What it does (per the guide) | Repo |
|---|---|---|---|
| 1 | UI UX Pro Max | UI design knowledge | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| 2 | Taste | Avoids generic-looking sites | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| 3 | Archify | Turns an idea into a live diagram | [tt-a1i/archify](https://github.com/tt-a1i/archify) |
| 4 | Impeccable | Design vocabulary for your agent | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |
| 5 | PPT Master | PowerPoint decks built from your documents | [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) |
| 6 | Diagram Design | Magazine-style diagrams | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) |

### Writing and video

| # | Skill | What it does (per the guide) | Repo |
|---|---|---|---|
| 1 | Anthropic Skills | Official skills from Anthropic | [anthropics/skills](https://github.com/anthropics/skills) |
| 2 | OpenMontage | A video studio for your agent | [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) |
| 3 | HyperFrames | Turns web code into video | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) |
| 4 | Humanizer | Takes the AI feel out of writing | [blader/humanizer](https://github.com/blader/humanizer) |
| 5 | I Have ADHD | Answer first, no rambling | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) |
| 6 | Marketing Skills | SEO, copywriting and growth | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |

## My notes

Which row is mine, which skills I tried, and whether each one earned its place.

## Sources

- "The Skill Plan: 30 Claude skills that actually work", by Ash & Claude. The repo list comes from the cards in the Skill Plan reel, December 2026: https://claude.ai/artifact/U3ESUU6PFWFzQbYt5tKBUB
