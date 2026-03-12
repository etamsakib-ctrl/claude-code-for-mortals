# Mastery: Using Claude Code at a High Level

Mastery isn't about knowing every feature. It's about thinking differently — using Claude Code as a thought partner, not just a tool. When you reach this level, you stop asking "what can Claude Code do?" and start asking "what do I want to accomplish?" — then letting Claude Code figure out the how.

---

## Agents and Subagents — Claude Code Doing Multiple Things at Once

**In plain English:** An "agent" is Claude Code working autonomously on a task, making its own decisions as it goes — without you guiding every step. A "subagent" is Claude Code spinning up a helper to work on a smaller piece of the task in parallel, then combining the results.

**Real example:**

> "Research the top 5 competitors in our space. Write a one-paragraph summary for each, and compile everything into a single report I can share with my team."

Claude Code can break this into five parallel subtasks — one per competitor — then assemble the final report. What might take you two hours of Googling and writing can happen in minutes.

**Why this matters:** Complex, multi-step work that used to be a half-day project can become a quick request.

**How to trigger it:** You don't need to do anything special. Just describe a complex task in full. Claude Code recognizes when it makes sense to work in parallel and does it automatically.

---

## Running Parallel Tasks

**What it means:** Claude Code working on multiple independent things at the same time, rather than one after another.

**Example:**

> "While you're drafting the follow-up email to the client, also pull the key numbers from this spreadsheet and summarize them so I can include them in the email."

Claude Code handles both at once, then brings you the results together.

**How to phrase parallel requests:** Connect your tasks with "while you're at it," "also," or "at the same time." Or just list multiple tasks in one message — Claude Code will handle the sequencing.

**When it helps most:**
- Research tasks where you need information from multiple sources
- Drafting multiple documents or emails at once
- Analysis where you need to process several pieces of data simultaneously

---

## Building a Professional Daily Workflow

The professionals who get the most out of Claude Code treat it like a chief of staff — someone who knows their priorities, their style, and their standing instructions.

**Morning — brief Claude Code on the day:**

> "Here's what's on my plate today: [paste agenda or list]. What should I tackle first, and is there anything I should prepare in advance?"

Use your CLAUDE.md file to give Claude Code standing context so you don't re-explain yourself every day.

**During the day — use Claude Code for the cognitive heavy lifting:**
- First drafts of emails, proposals, reports
- Quick research and summaries before meetings
- Reviewing documents and pulling out the important parts
- Thinking through decisions by talking them out loud

**End of day — close the loop:**

> "Summarize what we worked on today and list any open items I haven't finished yet."

This takes 30 seconds and keeps you organized without building a to-do list manually.

**Weekly — update your CLAUDE.md:**

Spend five minutes each week adding anything new you've learned about how you like to work. New preferences, standing instructions, recurring tasks. The more context Claude Code has, the less you have to repeat yourself.

---

## Combining Claude Code with Other Tools (via MCP)

MCP (Model Context Protocol) is what lets Claude Code connect to your actual tools — not just answer questions, but take action inside the apps you already use.

**Claude Code + Gmail:**
- Draft replies to complex email threads
- Summarize long email chains into a few bullet points
- Search your inbox for specific conversations

**Claude Code + GitHub:**
- Review code changes and get plain-English explanations
- Manage issues and pull requests — even if you don't write code yourself
- Keep track of what your technical team is working on

**Claude Code + Figma:**
- Read design files and generate written descriptions
- Check whether a design matches the agreed spec
- Produce handoff notes for developers

**Claude Code + your calendar:**
- Plan your week and identify conflicts
- Prepare briefings before important meetings
- Block time for focused work based on your priorities

**The bigger picture:** Claude Code becomes the connective tissue between all your tools. Instead of switching between five apps and manually copying information between them, you describe what you need and Claude Code reaches across your tools to make it happen.

---

## Building Your Own Skill Files

A skill file is a markdown file that gives Claude Code a specific set of instructions for a recurring task. Think of it as a saved recipe — you write it once, and Claude Code follows it the same way every time.

**Example:** A "weekly-report" skill that says:

- Always use the same section headings
- Lead with a one-sentence summary
- List wins, blockers, and next steps
- Keep the whole thing under one page

**How to create your first skill:**

Just describe what you want to Claude Code and ask it to write the file:

> "I want a skill file for writing my weekly status report. It should always follow this format: [describe your format]. Save it as a skill file I can reuse."

**Where skills live:** `~/.claude/skills/` — a folder Claude Code knows to look in.

**Why it matters:** You stop re-explaining yourself. The skill file remembers how you like things done, so every time you trigger that skill, the output is consistent and on your terms.

---

## How Power Users Think

The people who get the most out of Claude Code share a few habits:

**They invest time upfront to save time later.** Five minutes writing good context in CLAUDE.md saves 50 minutes of back-and-forth over the course of a week.

**They never approve something they don't understand.** If Claude Code produces something and you're not sure what it does or why — ask before using it. This is especially important for anything that affects other people or external systems.

**They treat Claude Code as a collaborator, not a vending machine.** A vending machine gives you exactly what you press. A collaborator helps you figure out what you actually need. Push back, ask follow-up questions, say "that's not quite right — here's what I meant."

**They iterate.** The first draft is never the final output. Power users ask for revisions: "Make this more concise," "Change the tone — this sounds too formal," "Add a section on risks."

**They build systems.** CLAUDE.md for standing context. Skill files for recurring tasks. Hooks to automate the repetitive stuff. The goal is for Claude Code to get better at helping you over time — not to start from scratch every session.

**They know when NOT to use Claude Code.** Quick factual lookups you can do in seconds yourself. Tasks where you need 100% guaranteed precision and there's no room for error. Anything where a human relationship or judgment call is the whole point.

---

## Mastery Checklist

Work through these to know you've reached a high level:

- [ ] Set up a daily workflow habit — morning brief, end-of-day summary
- [ ] Connect at least one external tool via MCP (Gmail, GitHub, Figma, or another)
- [ ] Create your first custom skill file for a task you repeat regularly
- [ ] Build an end-of-week review routine where Claude Code summarizes progress and open items
- [ ] Update your CLAUDE.md at least once based on something you've learned about your own preferences

When you've checked all five, you're no longer just using Claude Code. You're working with it.
