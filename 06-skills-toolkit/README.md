# Skills Toolkit: Unlock Claude Code's Hidden Superpowers

## What Are Skills?

Think of a skill as a specialist you can call in at any moment. Normally, if you want Claude Code to do something a specific way — say, always write a professional commit message, or always brainstorm before jumping to a solution — you'd have to explain that every single time. A skill file bakes those instructions in permanently. You install it once, activate it when you need it, and Claude Code follows those instructions precisely without you having to repeat yourself.

Skills are just markdown files (simple text files with some formatting) that live in a hidden folder on your computer called `~/.claude/`. When you activate a skill, Claude Code reads that file and uses it as its playbook for that task. You are not changing how Claude Code works globally — you are giving it a specific set of rules to follow for a specific job.

The result: you get consistent, high-quality output every time, without becoming a prompt-engineering expert. A good skill is the difference between Claude Code doing something "pretty well" and doing it exactly the way a professional would.

---

## Why This Curated List?

There are hundreds of possible skills floating around. Most of them are built for software developers. This list is different — these are the skills most useful for non-technical professionals: managers, founders, consultants, writers, and anyone who wants Claude Code to be genuinely useful in their day-to-day work. They are battle-tested, well-documented, and worth installing before anything else.

---

## How to Install Skills

Skills live in a hidden folder that Claude Code created on your computer when you installed it. The folder is called `~/.claude/` (the `~` means "your home folder"). You don't need to go hunting for it — here is the easiest way to get started.

### The Easiest Way: Ask Claude Code to Do It

Open Claude Code and say:

> "Install the superpowers skill pack from https://github.com/pimzino/claude-superpowers"

Claude Code will handle the download and placement for you.

### Manual Installation (If You Prefer)

1. Download the skill file (usually a `.md` file) from its source
2. Place it in `~/.claude/skills/` on your computer
3. If the `skills/` folder does not exist yet, create it — Claude Code will recognize it automatically

On Windows, your home folder is typically `C:\Users\YourName\`, so the full path would be `C:\Users\YourName\.claude\skills\`.

---

## How to Activate a Skill

Once a skill is installed, you have three ways to use it:

**Option 1 — Type the skill name directly:**
```
/commit
/brainstorming
/pdf
```

**Option 2 — Ask Claude Code to use it:**
> "Use the brainstorming skill for this task."
> "Apply the commit skill and save my changes."

**Option 3 — Set it as a standing rule in your CLAUDE.md:**
> "Always use the commit skill when committing code."

This last option is the most powerful. Your `CLAUDE.md` file is your personal rulebook for Claude Code. If you add a skill instruction there, it applies automatically to every session.

---

## The Curated Skills List

### Workflow & Productivity

These skills change how Claude Code approaches problems — making it more structured, more thorough, and easier to pick back up after a break.

| Skill | What It Does | When to Use It |
|---|---|---|
| `superpowers:brainstorming` | Leads you through a structured brainstorm before diving in | Starting anything new: a feature, a strategy, a document |
| `superpowers:writing-plans` | Turns your rough idea into a clear, step-by-step plan | Before any multi-step project |
| `superpowers:systematic-debugging` | Diagnoses problems methodically instead of guessing | When something breaks and you need a proper diagnosis |
| `superpowers:handoff` | Saves a session summary so you can pick up exactly where you left off | End of any working session |

**superpowers:brainstorming** — Before Claude Code writes a single line of code or starts any task, this skill leads both of you through a structured thinking process. You end up with a clearer goal, better options considered, and fewer surprises later. Think of it as making Claude Code slow down and think with you, rather than just acting.

**superpowers:writing-plans** — Takes whatever you describe and produces a numbered, organized plan with clear tasks. Perfect when you know what you want but are not sure of the right order or steps.

**superpowers:systematic-debugging** — When something is broken, there is a temptation to just try random fixes. This skill forces a methodical diagnosis: what is the symptom, what are the possible causes, what is the test for each one. Much faster than guessing.

**superpowers:handoff** — Claude Code does not remember previous sessions by default. This skill writes a summary of where you are, what was decided, and what comes next — so your next session picks up without re-explaining everything.

---

### Git & Code Management

These are useful even if you have never written code yourself. If you manage engineers or a GitHub repository, these skills enforce good habits automatically.

| Skill | What It Does | When to Use It |
|---|---|---|
| `commit-commands:commit` | Commits code with a proper, descriptive message following best practices | Every time you save code changes |
| `commit-commands:commit-push-pr` | Commits, pushes to GitHub, and opens a Pull Request in one step | When you want changes reviewed on GitHub |
| `commit-commands:clean_gone` | Removes old local branches that no longer exist on GitHub | Periodic cleanup of your repository |

**commit-commands:commit** — Without this skill, commit messages often end up vague ("fixed stuff", "update"). With it, Claude Code writes messages that clearly describe what changed and why — which matters when you or your team need to understand history six months from now.

**commit-commands:commit-push-pr** — Three steps that developers do constantly, done in one. Saves time and reduces the chance of forgetting a step.

**commit-commands:clean_gone** — Over time, repositories accumulate "ghost branches" — branches that were deleted on GitHub but still appear on your local machine. This skill cleans them up with one command.

---

### Code Review & Quality

For non-technical managers and founders who want a sanity check on the work their engineers produce.

| Skill | What It Does | When to Use It |
|---|---|---|
| `pr-review-toolkit:review-pr` | Full review of a Pull Request using multiple reviewer perspectives | When an engineer submits code for approval |
| `feature-dev:code-reviewer` | Reviews code for bugs, logic errors, and quality issues | Quick check on any piece of code |

**pr-review-toolkit:review-pr** — This skill does not just skim code. It applies multiple review lenses: security, logic, readability, potential bugs, and more. Useful if you are a manager who wants to understand what an engineer submitted before approving it, even without reading every line yourself.

**feature-dev:code-reviewer** — A focused code review skill. Point it at a file or a change and it will flag real problems, not just style preferences.

---

### Document & Content Creation

Skills for working with the file formats you use every day. No special software required.

| Skill | What It Does | When to Use It |
|---|---|---|
| `document-skills:pdf` | Create, read, edit, and work with PDF files | Any PDF task |
| `document-skills:docx` | Create, read, edit, and work with Word documents | Any Word document task |
| `document-skills:pptx` | Create or edit PowerPoint presentations | Building or updating slide decks |
| `document-skills:xlsx` | Work with spreadsheet files | Any Excel or spreadsheet task |

These four skills give Claude Code everything it needs to handle business documents properly — correct formatting, proper structure, and the ability to read existing files and edit them intelligently.

---

### Design & Frontend

| Skill | What It Does | When to Use It |
|---|---|---|
| `frontend-design` | Creates distinctive, high-quality web interface designs | Building a product, website, or landing page |

**frontend-design** — If you are building anything with a visual front end, this skill ensures Claude Code designs it with care — not just functional, but genuinely good-looking and well-structured.

---

### AI Development

| Skill | What It Does | When to Use It |
|---|---|---|
| `claude-api:claude-api` | Specialized guidance for building apps with the Claude API | Only if you are creating AI-powered tools |

This one is specifically for building applications that use Claude as their AI engine. Skip it for now unless that applies to you.

---

## Building Your Own Skills

You do not need to write code to create a skill. If you find yourself explaining the same thing to Claude Code repeatedly, that is a sign you should turn it into a skill.

Just describe what you want and ask:

> "Create a skill file that always formats my weekly status report like this: [paste your example]. Tell me where to save it."

Claude Code will write the skill file and give you the exact location to put it. From then on, activating that skill means your reports come out consistently formatted, every time, with no extra prompting from you.

---

## Starter Pack: Where to Begin

If you are new to skills, do not install everything at once. Start with these five. They cover the most common situations and will immediately make your Claude Code sessions more productive.

| Priority | Skill | Why Start Here |
|---|---|---|
| 1 | `superpowers:brainstorming` | Prevents jumping to solutions too fast — huge time saver |
| 2 | `superpowers:writing-plans` | Turns vague ideas into clear action |
| 3 | `document-skills:pdf` | You will use this constantly |
| 4 | `document-skills:docx` | Same — everyday business use |
| 5 | `superpowers:handoff` | Protects your work between sessions |

Install these, use them for a week, and then come back to add more based on what you find yourself needing.

---

## Where to Find More Skills

- [Claude Superpowers](https://github.com/pimzino/claude-superpowers) — The `superpowers` skill pack
- [Commit Commands](https://github.com/pimzino/claude-commit-commands) — Git workflow skills
- [PR Review Toolkit](https://github.com/pimzino/claude-pr-review-toolkit) — Code review skills
- [Document Skills](https://github.com/pimzino/claude-document-skills) — PDF, Word, PowerPoint, Excel
- [Feature Dev](https://github.com/pimzino/claude-feature-dev) — Code review and development skills

Each repository has installation instructions. When in doubt, paste the URL into Claude Code and ask it to install the skills for you.
