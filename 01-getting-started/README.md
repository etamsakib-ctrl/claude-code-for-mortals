# Getting Started with Claude Code

Welcome. This guide will walk you through everything you need to get Claude Code running on your computer — even if you have never written a line of code in your life. Take it one step at a time and you will be up and running in about 15 minutes.

---

## What is Claude Code?

Claude is an AI assistant made by Anthropic. You may already use it through a web browser at claude.ai — you type a question, it answers. That works great for one-off questions and writing tasks.

Claude Code is a different way to use that same AI. Instead of a web page, you talk to Claude directly from your computer, inside a window called a terminal. The big difference: Claude Code can actually *do things* on your computer. It can read files, create files, search through folders, run programs, and help you get work done — not just answer questions about how to do it.

Think of it this way. The web version of Claude is like calling a knowledgeable friend on the phone. Claude Code is like having that friend sitting right next to you, with access to your desk, your documents, and your tools. They can pick things up, look things over, and help you act — not just advise.

This makes Claude Code genuinely useful for professionals who are not developers: people who manage documents, write reports, organise data, draft communications, or just want a capable assistant that can interact with their actual files.

---

## What You Need Before You Start

You do not need to be technical. You just need four things:

**1. An Anthropic account**
This is the account you use to access Claude. If you do not have one, go to [anthropic.com](https://anthropic.com) and sign up. It is free to create an account.

**2. Node.js installed on your computer**
Node.js is a program that lets your computer run JavaScript-based tools. Claude Code is one of those tools. You do not need to know anything about JavaScript — you just need Node.js installed so Claude Code has something to run on. Think of it like installing a printer driver: you do not need to understand it, you just need it there.

**3. A terminal**
A terminal (also called a command prompt or command line) is a text-based window where you type instructions directly to your computer. Instead of clicking buttons, you type short commands. It sounds intimidating but you will only need a handful of simple ones.

**4. A Windows or Mac computer**
Both work. The steps are slightly different and are covered separately below.

---

## Installation: Windows

### Step 1 — Install Node.js

1. Open your web browser and go to [nodejs.org](https://nodejs.org)
2. You will see two download buttons. Click the one that says **LTS** (this stands for Long Term Support — it is the stable, recommended version)
3. Run the installer that downloads. Click through the prompts and accept the defaults. You do not need to change any settings
4. When it finishes, restart your computer if prompted

What this does: puts Node.js on your computer so it can run tools like Claude Code.

### Step 2 — Open a Terminal

1. Press the **Windows key** on your keyboard
2. Type `PowerShell` and press Enter
3. A blue or dark window with a blinking cursor will appear — that is your terminal

### Step 3 — Install Claude Code

In the terminal window, type exactly this and press Enter:

```
npm install -g @anthropic-ai/claude-code
```

What this does: `npm` is a tool that came with Node.js. It is like an app store for developer tools. This command tells it to download and install Claude Code on your computer. The `-g` means "install it globally so I can use it from anywhere."

You will see some text scroll past as it downloads. When you get your cursor back, it is done.

---

## Installation: Mac

### Step 1 — Install Node.js

**Option A — Simple (recommended):**
1. Open your web browser and go to [nodejs.org](https://nodejs.org)
2. Click the **LTS** download button
3. Run the installer and accept the defaults

**Option B — Via Homebrew (if you already use Homebrew):**
```
brew install node
```

### Step 2 — Open Terminal

1. Press **Command + Space** to open Spotlight search
2. Type `Terminal` and press Enter
3. A window with a blinking cursor will appear — that is your terminal

### Step 3 — Install Claude Code

In the terminal, type exactly this and press Enter:

```
npm install -g @anthropic-ai/claude-code
```

Same as Windows: this downloads and installs Claude Code so you can use it anywhere on your Mac.

If you see a message about permissions, see the troubleshooting section at the bottom of this guide.

---

## Starting Claude Code for the First Time

### Step 1 — Navigate to a Folder

Before starting, decide which folder on your computer you want to work in. Claude Code will be able to see and work with files in that folder.

In your terminal, type this to go to your Documents folder:

**Windows:**
```
cd C:\Users\YourName\Documents
```
Replace `YourName` with your actual Windows username.

**Mac:**
```
cd ~/Documents
```

What `cd` means: "change directory." It is how you move between folders in a terminal. Think of it like double-clicking a folder to open it, but with text.

### Step 2 — Start Claude Code

Type this and press Enter:

```
claude
```

That is it. Just the word `claude`.

### Step 3 — Authenticate

The first time you run Claude Code, it will ask you to log in with your Anthropic account. It will either:

- Open a browser window and ask you to sign in, or
- Give you a link to visit to complete authentication

Follow the steps on screen. Once you are logged in, Claude Code will remember your account for future sessions.

### What You Will See

After logging in, you will see a prompt — something like a `>` symbol — waiting for you to type. That is Claude Code, ready to help. Type a message just like you would in a chat window and press Enter.

---

## Your First 5 Commands to Try

These are simple things you can ask Claude Code right now. Type each prompt exactly as shown (or in your own words — Claude understands natural language).

---

**1. "Explain what's in this folder"**

Type:
```
Explain what's in this folder
```

What happens: Claude Code will look at all the files and folders in your current location and give you a plain-English summary of what it finds. Useful when you open a project or folder you are not familiar with.

---

**2. "Create a new file called notes.txt with today's date"**

Type:
```
Create a new file called notes.txt and put today's date at the top
```

What happens: Claude Code will create a new text file in your current folder and write today's date into it. You can verify by opening the file in any text editor.

---

**3. "Read the file notes.txt and summarise it"**

Type:
```
Read the file notes.txt and summarise what's in it
```

What happens: Claude Code will open the file, read its contents, and give you a summary. This works with much larger documents too — reports, meeting notes, long emails saved as files.

---

**4. "What can you help me with?"**

Type:
```
What can you help me with?
```

What happens: Claude Code will explain its capabilities in the context of your current folder and computer. It is a good way to discover things you might not have thought to ask.

---

**5. "Help me write an email to my team about [topic]"**

Type:
```
Help me write an email to my team about the upcoming budget review
```

(Replace "budget review" with whatever topic you actually need.)

What happens: Claude Code will draft a professional email for you. You can ask it to adjust the tone, make it shorter, or add specific points — just keep the conversation going.

---

## What to Do If Something Goes Wrong

**"npm is not recognised" or "node is not found"**
Node.js did not install correctly, or your terminal needs to be restarted. Close the terminal, open a new one, and try the `npm install` command again. If it still fails, go back to nodejs.org and reinstall.

**Permission error on Mac (something about "EACCES" or "permission denied")**
Try running the install command with `sudo` in front:
```
sudo npm install -g @anthropic-ai/claude-code
```
This tells your Mac to run the command with administrator-level permission. It will ask for your Mac login password.

**Permission error on Windows**
Close PowerShell and reopen it by right-clicking on it and choosing "Run as administrator." Then try the install command again.

**Authentication error or "not logged in"**
Just run `claude` again. It will prompt you to log in. Follow the on-screen steps. Make sure you are using the same email address as your Anthropic account.

**"I have no idea what just happened"**
That is completely fine. Type this into Claude Code:
```
Something went wrong and I am not sure what. Here is what I saw: [paste the message]
```
Claude Code can read its own error messages and explain what they mean. You can also just describe the problem in plain English — you do not need to know technical terminology.

**Nothing seems to be working at all**
Try closing everything, reopening your terminal, and running `claude` again. Most issues clear up with a fresh start.

---

## Next Steps

Once you are comfortable with the basics, head over to the next section of this guide series to learn how to use Claude Code with real documents, files, and day-to-day professional tasks.

You have done the hard part. Everything from here is just practice.
