# AI-Native Project-Based Learning System

## Overview

Congratulations on finishing the currency-converter-app vibe coding exercise!

What you just experienced is a fundamentally different way to learn: instead of watching videos, taking notes, and then writing code, you **jumped straight into a project and picked up everything you needed along the way**.

That wasn't an accident — it's how this **AI-Native teaching system** is designed to work. Here are the core ideas behind it:

- **Projects first**: Every learning unit is a real, runnable mini project
- **AI-assisted throughout**: Six `` /teach-* `` commands cover the entire learning workflow
- **Instant feedback**: You see results after every small task
- **No barriers to entry**: If you can copy-paste and click a UI, you're ready to start

This tutorial walks you through the entire system so you can get the most out of it going forward.

---

## Learning Objectives

**Why should you care about this?**

You've already used this system once, but chances are you were just going on instinct. Understanding how it actually works will help you:

1. **Learn faster** — Know which command to reach for and when, so you don't waste time
2. **Learn deeper** — Turn your AI conversations into a personal knowledge base
3. **Learn more reliably** — Know what to do when you're stuck or something breaks

Whether you're tackling a simple algorithm problem, picking up a new programming language, building a themed project, or even working through a complex enterprise-grade application, the workflow is always the same.

**By the end of this tutorial, you'll be able to:**

1. Understand the complete learning flow starting from TICKET.md
2. Use all six `` /teach-* `` commands with confidence
3. Master the "3 Terminals" workflow for maximum efficiency
4. Turn your learning process into lasting knowledge assets

---

## Prerequisites

- Completed the currency-converter-app vibe coding exercise
- Comfortable with basic GitHub operations (fork or import, branch, clone)
- Familiar with GitHub Codespaces (or a local dev environment)
- Can type commands in a terminal

---

## What You'll Learn

The complete workflow for this teaching system:

1. **Starting from TICKET.md** — Finding your task entry point
2. **Setting up your workspace** — Fork/Import, Branch, Codespaces
3. **Navigating a mini project** — README.md and RESULT.md
4. *The six /teach- commands** — Learning, coding, asking, debugging, brainstorming, and submitting
5. **The 3-Terminal workflow** — One for learning, one for doing, one for running
6. **Building your knowledge base** — Turning AI conversations into study notes

---

## Key Concepts

### Everything Starts with TICKET.md

Every learning task begins with a **TICKET.md** file. This file typically corresponds to a ticket (task card) on a GitHub Project board.

Open TICKET.md and you'll find:

- **Objective** — What you'll learn and what you'll build
- **Actionable Items** — The specific steps to complete
- **Checklist** — A self-review checklist
- **GitHub link** — Points to the corresponding branch (each branch is a self-contained mini project)

**Your first move**: Click the GitHub link and take a look at what the mini project looks like.

### Setting Up Your Workspace

Before you dive in, get these things in order:

1. **Fork or Import the repo** — Fork the instructor's repo to your own GitHub account. Alternatively, if you've learned GitHub's Import Repository feature, that works too — it preserves all branches and commit history while decoupling from the upstream repo. The key is that all branches are available so you can switch between mini projects
2. **Switch to the project branch** — Each mini project lives on its own branch. Switch to the branch for the task you're working on (this way, the repo root always contains the current project's files)
3. **Create a personal branch** — Branch off from the project branch so you have your own workspace (this way, no matter what happens, you can always switch back to a clean state)
4. **Add your instructor as a Collaborator** — Editor permissions are ideal, so they can easily check your progress, offer help, and review your work
5. **Launch GitHub Codespaces** — Start a Codespace on your branch. **Important**: Remember to shut it down when you're done! If you forget, it auto-stops after 30 hours — but that wastes 30 minutes of your quota for nothing. You only get 60 free hours per month, so use them wisely. If you find yourself needing more, consider a $4/month GitHub Pro subscription, or set up a local dev environment on a Mac (MacBook Air, MacBook Pro, Mac mini, or Mac Studio all work)

### Project Structure (Per Branch)

Each branch represents one mini project. At the repo root, there are only two files you need to care about:

- **README.md** — A detailed tutorial covering the concepts to learn, the exercises to complete, and how to self-check and submit your work
- **RESULT.md** — The submission file generated by `` /teach-check `` after you complete the task

**A note for Chinese-speaking students**: Some branches include a Chinese version of the tutorial, **README-cn.md** (not guaranteed for every project). If a Chinese version exists, you can read it yourself or ask the AI to walk you through it.

Other files at the root (like CLAUDE.md, TEACHING.md, etc.) are for the AI and the instructor — you don't need to read them.

### The Six /teach-* Commands

These commands are the heart of the system. Each one has a `` -cn `` variant (e.g., `` /teach-code-cn ``) that switches the AI's responses to Chinese.

1. **/teach-start — Begin a learning session**

```
/teach-start

```

Run this command at any time and the AI will guide you step-by-step through the mini project. It will:

- Walk you through the README.md
- Explain core concepts
- Guide you through exercises
- Confirm you understand before moving on

If you exit mid-session, resume with `` claude -r ``. Or just tell the AI where you left off:

```
/teach-start I got to Exercise 2, pick up from there
```

2. **/teach-code — Write code with guidance**

```
/teach-code Help me write a function that converts USD to CNY
```

This is your coding assistant. It doesn't just write code for you — it also generates a study note in the `` ./tmp/notes/ `` directory that explains:

- What code the AI wrote
- Why it made those choices
- What you should take away from it

**Best practice**: Be specific about which file to modify from the start — don't be vague!

```
/teach-code Write a function in src/converter.py that converts USD to CNY
```

Even better if you can narrow it down further:

```
/teach-code Fill in the convert() function inside the CurrencyConverter class in src/converter.py
```

**Pro tip**: Write a skeleton first (create the file, define the function, add parameters, jot down your approach in comments), then let the AI fill in the implementation. This gives the AI much better context for what you're trying to do.

3. **/teach-explain — Ask questions and get explanations**

```
/teach-explain What does this decorator do?
```

```
/teach-explain READ app.py Walk me through this file
```

This is your go-to for questions. The AI won't just hand you the answer — like a good teacher, it will:

- Ask you a few guiding questions first
- Explain patiently
- Confirm you actually understood

**Best practice**: Point the AI to the specific file, directory, or keyword you're asking about so it knows where to look:

```
/teach-explain What does the code in src/utils/ do?
/teach-explain Search for "authenticate" in the codebase and walk me through the auth flow
```

4. **/teach-debug — Troubleshoot errors**

```
/teach-debug I get an error when I run python app.py
```

Use this whenever something breaks. The AI will:

- Try to reproduce your error
- Analyze the stack trace
- Help you pinpoint the problem
- Write a debug report in `` ./tmp/notes/ `` explaining what went wrong and how to fix it

**Best practice**: Tell the AI exactly what command triggered the error! Don't just say "it's broken" — spell out what you ran:

```
/teach-debug I get an error when I run python -m pytest tests/test_converter.py
/teach-debug After I run streamlit run app.py, clicking the Convert button crashes the app
```

This is the best way to learn to read stack traces — through real bugs in real code.

5. **/teach-brainstorm — Think things through**

```
/teach-brainstorm I want to build a todo app but I don't know where to start
```

When you have an idea but aren't sure how to approach it, or you're stuck on a particular aspect, use this command. The AI will work through it with you:

- Clarify requirements
- Discuss possible approaches
- Help you make decisions

**Best practices:**

1. **Tackle one thing at a time.** Don't throw five questions at the AI at once — work through them one by one.
2. **Consider using a dedicated terminal.** Brainstorm sessions can get long; a separate session keeps the context clean.
3. **Always land on a conclusion.** Don't let the conversation drift — make sure you walk away with a clear decision.
4. **Write sample code as you go.** For example, if you're planning to process 1,000 rows of data, use `` /teach-code `` during the discussion to write a quick prototype that handles 3 rows, just to sanity-check your approach.
5. **Document your decisions.** Have the AI summarize the discussion into a document saved in `` ./tmp/notes/ ``, then hand that document to `` /teach-code `` for implementation. These notes capture not just the *how*, but also the *why*.
6. **/teach-check — Review and submit your work**

```
/teach-check
```

When you think you're done, run this command. The AI will:

- Check that the required files are in place
- Run tests (if any exist)
- Possibly ask you a few questions to confirm understanding
- Generate a RESULT.md submission file

All you need to do is send your instructor the GitHub link to RESULT.md.

**Best practice**: Run the check in a fresh session. If something doesn't pass, fix it, then **open yet another new session and check again**. Clear the context — otherwise the AI carries over memories from the previous check, which can lead to inaccurate results.

### The 3-Terminal Workflow

This is the key efficiency trick: **keep three terminals open at once.**

**Terminal 1 — Learn**

```
cd /path/to/repo
claude
/teach-start
```

![01-ai-native-learning-system.png](./img/14-AI-Native-Learning-System/14-AI-Native-Learning-System-1.png)
This session is dedicated to learning. Follow the README.md step by step and let the AI guide you through the concepts.

**Terminal 2 — Build**

```
cd /path/to/repo
claude
/teach-code ...
/teach-debug ...
/teach-brainstorm ...

```

![02-ai-native-learning-system.png](./img/14-AI-Native-Learning-System/14-AI-Native-Learning-System-2.png)
This session is for hands-on work. Writing code, debugging, and brainstorming all happen here.

**Why keep them separate?** Remember context management? When learning conversations and coding conversations get tangled together, the context turns into a mess. Separating them keeps each session focused.

**Terminal 3 — Run**

```
cd /path/to/repo
python app.py
streamlit run app.py
pytest

```

![02-ai-native-learning-system.png](./img/14-AI-Native-Learning-System/14-AI-Native-Learning-System-2.png)
This terminal is just for running commands. You can watch your code execute in one window while talking to the AI in another.

**Tip**: This is exactly why developers love ultrawide monitors — you can tile all three windows side by side.

### Choosing the Right Model

To save tokens, use the **haiku** model for everyday learning:

```
/model haiku

```

Haiku is fast and cheap, and it handles typical learning tasks with ease. Switch to sonnet or opus when you run into something really complex.

### Building Your Knowledge Base

The `` ./tmp/notes/ `` directory will accumulate study notes automatically. These notes are a goldmine:

- **Turn them into blog posts** — Document your learning journey
- **Use them as interview prep** — Showcase your problem-solving process
- **Build a personal knowledge base** — Reference them when you hit similar problems later
- **Share them with your instructor** — Help them understand how you think, so they can give better guidance

**Why move notes to** `` ./notes/ ``**?**

The `` ./tmp/ `` directory is excluded from version control (it's in `` .gitignore ``). If you want to keep your notes as permanent assets, move them to `` ./notes/ `` and commit them to git.

**You decide which notes are worth keeping.** Not everything needs to be saved — pick out the notes that are valuable, reusable, and worth revisiting, clean them up, and move them over. These are your assets; you're in charge.

---

## Exercises

### Exercise 1: Walk Through the Full Workflow

**Goal:** Complete the entire flow from TICKET.md to submission.

**What to do:**

1. Switch to the branch for a new mini project and open its TICKET.md
2. Set up your workspace following the steps above (Fork/Import, switch branch, Codespaces)
3. Open 3 terminals — one each for learning, building, and running
4. In Terminal 1, run `` /teach-start `` and follow the AI's guidance
5. In Terminal 2, use `` /teach-code `` to write code and `` /teach-debug `` to fix bugs
6. In Terminal 3, run your code and check the output
7. When you're done, run `` /teach-check `` to generate RESULT.md

**What you'll notice:**

Working across three windows is significantly more efficient than a single-terminal setup. Separating learning from doing keeps your thinking sharp.

> **Key insight:** Using the right tools the right way completely transforms the learning experience.

---

### Exercise 2: Turn a Conversation into Knowledge

**Goal:** Transform a brainstorm session into a lasting study note.

**What to do:**

1. Use `` /teach-brainstorm `` to discuss a technical topic you're curious about
2. When you're done, ask the AI to organize the conversation into a document
3. Move the document from `` ./tmp/notes/ `` to `` ./notes/ ``
4. Read through it and add your own insights and annotations

**What you'll notice:**

Your AI conversation has become a genuinely useful study note. It's more valuable than typical class notes because it captures your actual thought process.

> **Key insight:** AI conversations aren't disposable — they can become lasting knowledge assets.

---

## Reflection: What Did We Learn?

Let's recap the core elements of this system:

**The Learning Flow**

- TICKET.md → README.md → Exercises → RESULT.md

**The Six Commands**

- `` /teach-start `` — Guided learning
- `` /teach-code `` — Code with auto-generated study notes
- `` /teach-explain `` — Questions and explanations
- `` /teach-debug `` — Debugging with auto-generated reports
- `` /teach-brainstorm `` — Collaborative thinking
- `` /teach-check `` — Review and submit

**The Workflow**

- 3 Terminals: Learn, Build, Run
- Knowledge pipeline: `` ./tmp/notes/ `` → `` ./notes/ ``

**The Philosophy**

- Projects first, learn as you go
- AI-assisted from start to finish
- Instant feedback, rapid iteration

---

## A Note from Your Instructor

**Why this system is worth taking seriously**

I've watched too many people try to learn tech skills the same way: watch videos, take notes, and then... nothing. The knowledge stalls at the "I think I get it" stage, and when it's time to actually write code, they're lost.

This system takes a fundamentally different approach.

1. **A paradigm shift in how you learn**

Traditional learning is "study first, do later" — finish all the videos, then start coding. This system flips that: you build first, and learn when you hit something you don't know.

This isn't cutting corners. It's how the brain actually works. Research shows that **learning in the context of a real problem produces deeper understanding and stronger retention**. You're not studying "knowledge that might be useful someday" — you're learning "knowledge I need right now."

2. **The power of instant feedback**

Why are games so addictive? Because every action has an immediate response. Defeat an enemy, earn XP, level up — the dopamine hits keep coming.

Traditional education has the opposite problem: feedback cycles are painfully long. You sit through a whole semester of lectures and don't find out whether you learned anything until the exam. This system breaks learning into small tasks, each with its own payoff. **Every hour, you can feel yourself getting stronger.**

3. **Your study notes are an asset, not a byproduct**

The documents in `` ./tmp/notes/ `` aren't throwaway side effects — they're a record of your thinking.

They're more valuable than lecture notes. Lecture notes capture what the teacher said. These notes capture **what problems you ran into, how you reasoned through them, and how you solved them**. That's a real problem-solving record — a learning trajectory that's uniquely yours.

Clean them up, and they become blog posts, interview material, or a personal reference library.

4. **The meta-skill of the AI era**

This system doesn't just teach you a specific technology — it teaches you **how to learn with AI**.

Once you've internalized this method, you can teach yourself anything. Python, Go, Kubernetes, machine learning — the process is always the same: switch to the project branch, open 3 terminals, separate learning from doing, and capture your notes.

Knowing how to leverage AI for learning and work is becoming a baseline skill. It's not cheating — it's the new literacy.

5. **99% of people don't learn this way**

Here's the truth: even engineers with 10 years of experience rarely have a learning process this systematic, well-documented, and feedback-driven.

Most people learn new tech by Googling, skimming Stack Overflow, copying and pasting some code, and calling it done if it runs. What they learn is scattered everywhere — no consolidation, no review. The next time they hit the same problem, they're searching all over again.

You, on the other hand, are building a knowledge system from day one. Every learning session is documented. Every problem gets a post-mortem. **This is how you keep getting better, permanently.**

**One last thing**

If you have suggestions or feedback, feel free to open an issue or reach out to your instructor.

This system is a work in progress, and your feedback helps make it better.

---

## Quick Reference

**Getting started:**

```
cd /path/to/repo
claude
/teach-start

```

The six commands:

- `` /teach-start `` — Guided learning
- `` /teach-code `` — Code + study notes
- `` /teach-explain `` — Questions and explanations
- `` /teach-debug `` — Debugging + debug reports
- `` /teach-brainstorm `` — Collaborative thinking
- `` /teach-check `` — Review and submit

**Chinese-language variants:**

- `` /teach-start-cn ``
- `` /teach-code-cn ``
- `` /teach-explain-cn ``
- `` /teach-debug-cn ``
- `` /teach-brainstorm-cn ``
- `` /teach-check-cn ``

**Resuming a session:**

```
claude -c    # Continue the last session
claude -r    # Pick a session from history

```

Switching models:

```
/model haiku    # For everyday learning — saves tokens
/model sonnet   # For complex problems

```

**Key files:**

- `` TICKET.md `` — Task entry point with the GitHub link
- `` README.md `` — Detailed tutorial
- `` RESULT.md `` — Submission file (generated by /teach-check)
- `` ./tmp/notes/ `` — Auto-generated study notes
- `` ./notes/ `` — Your curated, permanent notes