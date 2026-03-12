# Troubleshooting

Top 10 problems and fixes, written for someone with no technical background.

---

## 1. "claude: command not found"

**Means:** Claude Code isn't installed, or your terminal can't find it.

**Fix:** Reinstall with `npm install -g @anthropic-ai/claude-code` and restart your terminal.

---

## 2. "npm: command not found"

**Means:** Node.js isn't installed.

**Fix:** Go to nodejs.org, download the LTS version, install it, then try again.

---

## 3. Authentication error / login loop

**Means:** Claude Code can't connect to your Anthropic account.

**Fix:** Run `claude` again, follow the login prompts, and make sure you're using the email linked to your Anthropic account.

---

## 4. Claude Code made a change I didn't want

**Fix:** Type "undo that" or "revert the last change." If that doesn't work, git can restore it — ask Claude Code: "Restore the file to how it was before."

---

## 5. Claude Code seems to have "forgotten" what we discussed

**Means:** You started a new session and there's no persistent context.

**Fix:** Set up a CLAUDE.md file. Or start sessions with a brief: "Here's the context: [summary]"

---

## 6. Claude Code is running but nothing is happening

**Fix:** Press Ctrl+C to interrupt, then try again with a clearer instruction.

---

## 7. "Permission denied" error

**Fix (Windows):** Right-click Command Prompt and select "Run as administrator."

**Fix (Mac):** Type `sudo` before the command and enter your Mac password.

---

## 8. Claude Code deleted something I needed

**Fix:** Ask Claude Code: "Restore [filename] using git." Git keeps a history of all changes.

---

## 9. The output is too long / too short / wrong format

**Fix:** Just tell it. "Make it shorter." / "Give me more detail on point 3." / "Format this as a bulleted list."

---

## 10. I don't know what went wrong — it just stopped working

**Fix:** Type `/clear` to reset the conversation, then describe your problem to Claude Code. Claude Code can often diagnose its own issues.
