# Claude Code Basics (Part 1): Getting AI to Read Your Files with File Paths

## Why Does This Matter?

Picture this: your project folder has 50 files in it, and you want the AI to look at one specific file. If all you say is "take a look at that config file," the AI is going to be lost — which config? In which folder? What's it called?

**A file path is like a file's unique ID number** — no two are alike, anywhere on the system. Learning to communicate with the AI using file paths is the first step toward working together efficiently.

---

## What Is an Absolute Path?

Every file on your computer has an "address" called a **path**.

There are two kinds:

| Type | Example | Key Trait |
| --- | --- | --- |
| **Relative path** | `` ./src/main.py `` | Starts from "where you are now" — easy to mix up |
| **Absolute path** | `` /workspaces/my-project/src/main.py `` | Starts from the root directory — globally unique |
**When talking to the AI, always use absolute paths.** The AI has no idea which folder you're currently sitting in — only an absolute path lets it find the file with certainty.

---

## How to Copy a File's Absolute Path in GitHub Codespace

In the GitHub Codespace file browser (the Explorer panel on the left):

1. **Locate your file** — find the file you want in the file tree on the left
2. **Right-click the file name** — a context menu will pop up
3. **Select "Copy Path"** — this copies the file's **absolute path**

You'll end up with something like this on your clipboard:

```
/workspaces/your-repo-name/src/components/Button.tsx

```

> **Quick tip:** You'll also see a "Copy Relative Path" option in that menu. Ignore it — always go with "Copy Path."

---

## How to Ask the AI to Read the File

Once you've copied the path, just type something like this into the Claude Code input box:

```
Can you look at this file for me: /workspaces/my-project/src/config.json

```

Or keep it short:

```
Read /workspaces/my-project/src/config.json

```

The AI will automatically read the file and respond based on its contents.

---

## Mini Exercise: Try It Yourself

**Goal:** Get Claude Code to read any file in your project.

**Steps:**

1. In the Explorer panel on the left side of Codespace, pick any file (like `` README.md `` or anything you're familiar with)
2. Right-click the file and select **Copy Path**
3. Open Claude Code and type:

```
Take a look at this file and give me a quick summary of what it does: [paste your copied path here]

```

4. Hit Enter to send

**What to expect:** The AI will read the file and explain what it does in plain language.

---

## FAQ

**Q: What if my copied path has spaces in it?** A: No worries — just paste it as-is. The AI handles paths with spaces just fine.

**Q: The AI says it can't find my file. Now what?** A: Double-check the path. The most common culprits are:

- The file was moved or deleted
- Part of the path got cut off when you copied it
- You used a relative path instead of an absolute path

---

## Recap

- **Absolute path** = a file's unique ID — one of a kind across the entire system
- In Codespace, **right-click → Copy Path** gives you the absolute path
- When asking the AI to read a file, just paste the absolute path directly

Next up, we'll learn how to get the AI to read web pages.