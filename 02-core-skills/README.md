# Core Skills — The 20% That Does 80% of the Work

You don't need to master every feature of Claude Code. These core skills cover the vast majority of real day-to-day tasks. Learn these, and you'll be productive immediately.

---

## 1. Giving Claude Code a Task

The clearer your instruction, the better the result. Think of it like briefing a smart assistant who is new to your situation — they need context, not just a command.

**What makes a good instruction:**
- Be specific about what you want
- Give enough context so Claude Code understands the situation
- State the outcome you want, not just the action

**Bad example:**
```
Fix the button.
```

**Good example:**
```
The "Submit" button on the contact form is not sending emails.
Look at the form handler file and tell me what might be causing it,
but don't change anything yet.
```

**The magic phrase — use this when you're not sure:**
```
Do X, then show me what you did before doing anything permanent.
```

This tells Claude Code to explain its plan first, so you can review before anything changes.

---

## 2. Working with Files

Claude Code can read, edit, and create files. You don't need to know how to do any of this yourself — just describe what you want in plain English.

### Read a file
```
Read the file called config.txt and tell me what's in it.
```
```
Open the homepage template and explain what it does.
```

### Edit a file
```
In the file newsletter.html, change the footer text from
"Copyright 2023" to "Copyright 2026".
```
```
Update the prices in products.csv — item A should be $49, item B should be $79.
```

### Create a new file
```
Create a new file called notes.txt in the Documents folder
and put this text inside it: [your text here]
```
```
Create a simple HTML page that shows a "Coming Soon" message.
Save it as coming-soon.html.
```

**Important: Always review before approving.**

Claude Code will show you exactly what it plans to do before it does it. You'll see the changes highlighted — what's being added, removed, or modified. Never approve a change you don't understand. If something looks off, ask for an explanation first.

---

## 3. Asking Claude Code to Explain Things

Claude Code is not just a tool for making changes — it's also useful for understanding things. You can ask it to explain anything in plain English.

### Explain a file
```
Explain what this file does in plain English, like I'm not technical.
```

### Explain an error
```
I got this error message: [paste the error here]
What does it mean and what should I do about it?
```

### Ask why it did something
```
Why did you change it that way? Is there another approach?
```
```
What would happen if I said no to that change?
```

Claude Code can explain its own actions and decisions. Use this freely — there are no dumb questions, and asking "why" often leads to better results.

---

## 4. Undoing and Starting Over

Made a mistake? Changed your mind? No problem.

### Say undo
```
Undo that last change.
```
```
Go back to how it was before.
```

### Tell Claude Code it got something wrong
```
That's not what I meant. The email should go to the customer,
not the admin. Try again.
```
```
You misunderstood — I want to change the color of the header,
not the whole page background.
```

### Start completely fresh
```
Let's start over. Ignore everything we just did and approach this differently.
```

### Git is your safety net

Git is a tool that automatically keeps a history of every change made to your files. Think of it like tracked changes in a Word document, but for any kind of file — and much more powerful.

Claude Code uses git automatically. This means:
- Every change is recorded
- You can go back to any earlier version
- Nothing is ever truly lost

You don't need to understand git to benefit from it. Just know it's working in the background to protect you.

---

## 5. Conversation vs One-Shot Commands

There are two ways to work with Claude Code:

### One-shot command
You give a single, complete instruction and get a result. No back-and-forth needed.

**Best for:** clear, well-defined tasks
```
Convert this list of names from all-caps to title case: JOHN SMITH, JANE DOE
```

### Conversation
You go back and forth, refining the result as you go.

**Best for:** tasks where you're not sure exactly what you want yet, or where you need to review and adjust

```
Write a short bio for my LinkedIn profile.
[Claude responds]
Good start, but make it sound less formal and more like how I actually talk.
[Claude responds]
Perfect. Now add a line about my background in healthcare.
```

**Keeping context across a session:** Claude Code remembers everything said earlier in the same conversation. You don't need to repeat yourself. If you start a new session (close and reopen the app), the context resets — so for longer projects, keep working in the same session or remind Claude Code of relevant background at the start.

---

## 6. Writing Better Prompts (No Technical Knowledge Required)

The quality of your prompt directly affects the quality of the result. These techniques work for any kind of task.

### Be specific
```
Write a 3-paragraph welcome email for new customers of a fitness app.
```
is much better than:
```
Write an email.
```

### Give context
```
I'm a marketing manager at a small SaaS company. We're announcing
a price increase to existing customers. Write a message that's honest
but doesn't cause panic.
```

### State constraints
```
Write a product description for this item. Keep it under 80 words.
Don't use any buzzwords or superlatives.
```

### Ask for options
```
Give me 3 different subject lines for this email — one formal,
one casual, one that creates urgency.
```

### Iterate
```
Good. Now make it slightly more formal.
```
```
The second version is closest. Can you make it a bit shorter?
```

You don't need to write the perfect prompt the first time. Start with what you have, then refine.

---

## 7. Permission and Approval

Claude Code will never make a permanent change without showing you first and asking for your approval.

**Before any change, you'll see:**
- What file is being affected
- Exactly what is being added or removed
- A prompt asking you to approve or decline

### How to say no
```
No
```
```
Stop, don't do that.
```
```
Wait — explain what that change will do before I approve it.
```

### How to ask for more explanation
```
What will happen if I approve this?
```
```
Is this change reversible?
```
```
Show me the before and after so I can compare.
```

**Rule of thumb:** If you don't understand what a change does, don't approve it. Ask first. Claude Code is there to help you understand, not just to act.

---

## Quick Reference

| What you want to do | What to say |
|---|---|
| Read a file | "Read [filename] and tell me what's in it" |
| Edit a file | "In [filename], change X to Y" |
| Create a file | "Create a new file called [name] with this content: ..." |
| Explain something | "Explain what this does in plain English" |
| Understand an error | "What does this error mean: [paste error]" |
| Undo a change | "Undo that" or "Go back to how it was" |
| Start fresh | "Let's start over" |
| Pause before changes | "Show me what you plan to do before doing anything permanent" |
| Say no | "No" or "Stop" |

---

Next: [03-real-world-examples](../03-real-world-examples/) — seeing these skills in action on real tasks.
