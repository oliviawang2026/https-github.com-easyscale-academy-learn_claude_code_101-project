# Learn Claude Code 101 — Syllabus

## 01-What-Is-Coding-Agent

Introduces Claude Code and the concept of AI Agents. Learners discover why Claude Code is commercially significant, how an Agent differs from a regular AI chatbot (autonomous exploration, planning, and debugging vs. passive Q&A), and what capabilities Claude Code unlocks — from running code to extending via MCP. After this lesson, learners understand what Claude Code is, why it matters, and are ready to install and use it.

## 02-Install-Claude-Code

Building on the conceptual foundation from Lesson 01, learners now install Claude Code using mise instead of the official global install. The hands-on task walks through forking a repo, launching a Codespace, and running `mise trust`, `mise activate`, and `mise install`. After completion, learners have a working Claude Code installation and understand mise's version management advantages.

## 03-Login-Claude-Code

With Claude Code installed, learners now authenticate and connect to their Claude account. Covers two login paths: automatic browser redirect (local) and manual OAuth code paste (Codespaces/remote). The hands-on task walks through theme selection, choosing a login method, completing authorization, and verifying the AI responds. After completion, learners have a working, authenticated Claude Code session and understand OAuth basics.

## 04-Read-Files

Now that Claude Code is installed and authenticated, learners tackle their first real interaction: getting the AI to read a specific file. Teaches absolute vs. relative paths and why absolute paths are essential for AI communication. The hands-on exercise has learners copy a file's absolute path in Codespace (right-click → Copy Path) and ask Claude Code to read and summarize it.

## 05-Fetch-Urls

Expanding from local files (Lesson 04) to the web, learners discover that Claude Code can fetch and read public web pages directly from a URL. The hands-on exercise has learners paste the Claude Code docs URL and ask for a 3-sentence summary. After completion, learners can feed online documentation, articles, and references to the AI without manual copy-pasting.

## 06-Send-Screenshots

Completing the input trilogy (files, URLs, images), learners discover Claude Code's ability to read screenshots. The hands-on exercise walks through taking a screenshot, uploading it to Codespace, copying its absolute path, and asking the AI to interpret it. After completion, learners can show the AI error messages, UI elements, or diagrams instead of describing them in words.

## 07-Write-Files

Shifting from input to output, learners direct where the AI writes its results using absolute paths. Introduces the changelog habit — having AI document what it changed, why, and the principles involved. The hands-on exercise creates a Python script and an accompanying notes file. After completion, learners command the full Input → Process → Output AI collaboration workflow.

## 08-Choosing-Models

With basic skills covered, learners now optimize their workflow by choosing the right AI model. Explains the three models (Opus, Sonnet, Haiku) as colleagues of different seniority, their capability-vs-quota tradeoffs, and why Haiku suffices for most learning tasks. The hands-on exercise uses `/model` to switch to Haiku and verifies the change in `.claude/settings.json`.

## 09-Editing-Messages

Addresses the pain of composing long, detailed prompts in a tiny chat input box. Teaches the "message file" approach — drafting prompts in `.claude/claude-code-messages.md` with full editor power (syntax highlighting, undo, navigation) before pasting into Claude Code. The hands-on exercise uses a sample message file to ask Claude Code a question. Also covers Ctrl+C to clear input.

## 10-Using-Slash-Commands

Introduces slash commands as reusable prompt template shortcuts. Learners examine a real skill file (`convert-currency/SKILL.md`) to understand system prompts and the `$ARGUMENTS` placeholder. Two hands-on exercises contrast the manual approach (pasting a full prompt) with the slash command shortcut (`/convert-currency`). After completion, learners can discover and use slash commands via autocomplete for common workflows.

## 11-Manage-Sessions

Teaches how Claude Code sessions work — each conversation is isolated and starts fresh by default. Three hands-on exercises demonstrate session isolation (context lost between sessions), resuming the last session with `claude -c`, and browsing past sessions with `claude -r`. After completion, learners can maintain conversation continuity across work sessions and navigate their session history.

## 12-Understanding-Context

Deepening the session concepts from Lesson 11, learners understand Claude's context window (~200K tokens), how every exchange consumes context, and the risks of context pressure and compression. Introduces the documentation strategy: extracting key conversation points into reusable markdown files. The hands-on exercise has learners conduct a discussion, then ask Claude to summarize it into a saved document.

## 13-Currency-Converter-App

The first "vibe coding" project — learners build a real currency converter web app without writing code themselves. Three exercises contrast vague prompts (unpredictable results), clear specs (precise results via `app-spec.md`), and the interview technique (AI-guided requirement discovery). After completion, learners understand why clear communication determines AI output quality and can apply all three approaches.

## 14-AI-Native-Learning-System

Synthesizes all prior skills into a complete AI-native learning methodology. Introduces the six `/teach-*` slash commands (start, code, explain, debug, brainstorm, check) and the 3-Terminal workflow (Learn, Build, Run). The hands-on exercise walks the full cycle from TICKET.md through exercises to RESULT.md submission. After completion, learners have a repeatable system for tackling any future mini project.

## 15-Expense-Analyzer

Applies the AI-native learning system to a real data analysis project using unfamiliar technology (Python, Polars, SQL). Learners practice divide-and-conquer thinking by implementing four functions: load data, preview, filter Q3 2025, and find max per category. Test-driven iteration guides progress. After completion, learners can collaborate with AI on any unfamiliar tech stack using clear descriptions and iterative testing.
