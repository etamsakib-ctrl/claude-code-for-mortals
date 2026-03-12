# Intermediate Features — Getting More Out of Claude Code

You know the basics. Now let's talk about the features that separate casual users from people who really get results. These are not technical concepts — they're practical tools that save you time and give you more control.

---

## 1. Memory — Making Claude Code Remember Things

By default, Claude Code knows nothing about you when you start a new session. Every time you open it, you're starting from scratch. Memory changes that.

### What memory means

Claude Code can remember things about you, your projects, and your preferences — so you don't have to repeat yourself every time.

### Two kinds of memory

**Within a session (temporary):**
Claude Code remembers everything said in the current conversation. If you told it you're a marketing manager ten minutes ago, it still knows. But when you close the session and start a new one, that context is gone.

**Across sessions (persistent):**
With a bit of setup, Claude Code can remember things permanently — your role, your preferences, rules you want it to follow. This is done through a file called CLAUDE.md, covered in section 6 below.

### How to tell Claude Code to remember something

Just say it plainly:
```
Remember that I prefer formal email tone.
```
```
Always refer to our product as "the platform", not "the app".
```
```
My name is Aftab and I work in B2B sales.
```

Claude Code will hold onto this for the rest of the session. To make it stick across sessions, ask it to save it to your CLAUDE.md file.

### Why this matters

You stop re-explaining yourself every time. Your instructions carry forward. Claude Code starts to feel less like a stranger and more like a briefed assistant.

---

## 2. Slash Commands — Shortcuts That Do Things Instantly

Slash commands are shortcuts built into Claude Code. Instead of typing a long instruction, you type `/something` and it triggers a preset action immediately.

### The most useful slash commands for non-technical users

| Command | What it does |
|---|---|
| `/help` | Shows what Claude Code can do — good starting point if you're lost |
| `/clear` | Clears the current conversation and starts fresh |
| `/cost` | Shows how many tokens (processing units) you've used in this session |
| `/memory` | Shows what Claude Code currently remembers about you |
| `/review` | Asks Claude Code to review and summarise the work done so far |

### How to discover more

Just type `/` and pause. Claude Code will show you a list of available commands you can browse. No need to memorise them.

### Why slash commands are worth using

They're faster than typing instructions, and they're consistent — `/clear` always does the same thing, every time. Once you have a few memorised, they become second nature.

---

## 3. Hooks — Automatic Actions Triggered by Events

A hook is a rule you set that says: "When X happens, automatically do Y."

You don't need to be watching or give instructions — the hook runs on its own, every time the trigger happens.

### Examples in plain English

**"Every time Claude Code edits a file, automatically show me a summary of what changed."**
This means you always get a plain-English recap of file changes, without having to ask.

**"Before Claude Code runs any command, ask me to confirm."**
This acts as a safety gate — nothing runs without your explicit approval.

**"After every task is completed, save a log of what was done."**
Useful for keeping a record of changes made to a project.

### Why hooks matter

They give you guardrails without slowing you down. Instead of watching over every action, you set rules once and they enforce themselves quietly in the background.

### How to set them up

Hooks live in Claude Code's settings configuration. You don't need to write code — you can ask Claude Code to set one up for you:
```
Set up a hook so that before you run any terminal command,
you ask me to confirm first.
```
```
After every file edit, show me a one-line summary of what changed.
```

Claude Code will walk you through it.

---

## 4. MCP — Model Context Protocol

MCP is a way to plug external tools and services into Claude Code. Think of it as a way to give Claude Code access to other apps you already use.

### What this means in practice

Without MCP, Claude Code only works with files on your computer. With MCP, you can connect it to other services — and it can act on your behalf there too.

### Examples of what MCP unlocks

- **Gmail** — Claude Code can read your emails, draft replies, and search your inbox
- **Figma** — Claude Code can read your design files and understand your layouts
- **GitHub** — Claude Code can manage your code repositories, create issues, review pull requests
- **Slack** — Claude Code can read messages and send updates to channels
- **Google Calendar** — Claude Code can read and create calendar events
- **Databases** — Claude Code can query your data directly

### Why this is powerful

Instead of switching between five different apps, you can give Claude Code a single instruction — and it coordinates across all of them.

For example:
```
Look at the latest email from our design team, check if the
Figma file they mentioned has been updated, and draft a reply
summarising what I see.
```

Without MCP, that would take you 10 minutes of clicking around. With MCP, Claude Code handles it.

### How to explore what's available

Ask Claude Code directly:
```
What MCP tools do I have available?
```
```
Can you connect to Gmail? Show me what you can do with it.
```

You can also browse the official MCP server directory at [modelcontextprotocol.io](https://modelcontextprotocol.io) to see what integrations exist.

---

## 5. CLAUDE.md — Giving Claude Code Standing Instructions

CLAUDE.md is a file you create in your project folder. Claude Code reads it automatically at the start of every session. It's your standing briefing document — you write it once, and it applies every time.

### Think of it like this

Imagine you hired a new assistant and gave them a one-page briefing before they started: who you are, how you like things done, what they should never do without asking. CLAUDE.md is exactly that — but for Claude Code.

### What to put in it

**Your role and context:**
```
I'm a marketing manager at a B2B SaaS company called Acme Corp.
Our main product is a project management tool for enterprise teams.
```

**Tone preferences:**
```
Always write in plain English. No jargon, no buzzwords.
Keep responses concise unless I ask for detail.
```

**Rules:**
```
Never delete files without asking me first.
Always show me a plan before making changes.
When in doubt, ask — don't guess.
```

**Shortcuts and definitions:**
```
When I say "write a post", I mean a LinkedIn post under 150 words.
When I say "the deck", I mean the sales presentation in /Documents/sales-deck.pptx.
```

### How to create your first CLAUDE.md

You don't need to write it from scratch. Just ask:
```
Create a CLAUDE.md file for this project based on what you know about me.
```

Claude Code will draft one based on the conversation so far. You can review it, edit it, and add anything it missed. From that point on, it loads automatically every session.

### Where the file lives

CLAUDE.md goes in the root of your project folder — the main folder you're working in. If you want instructions to apply across all your projects, you can also create a global CLAUDE.md in your home directory. Claude Code will find and read both.

---

## Quick Wins — Things to Try This Week

Work through these one at a time. Each one takes less than five minutes and will noticeably improve how you work with Claude Code.

- [ ] **Set up your first CLAUDE.md.** Ask Claude Code: "Create a CLAUDE.md for this project." Review what it writes and add anything important it missed.

- [ ] **Try one slash command today.** Start with `/help` to see what's available, then try `/clear` at the start of your next session to see how it feels to begin fresh.

- [ ] **Ask what MCP tools are available.** Type: "What MCP tools do I have access to?" — you may be surprised what's already connected.

- [ ] **Tell Claude Code one thing to always remember.** Pick one preference — your tone, your role, a shortcut you use often — and say: "Add this to my CLAUDE.md so you remember it every session."

---

Next: [04-real-world-use-cases](../04-real-world-use-cases/) — putting these skills to work on real tasks.
