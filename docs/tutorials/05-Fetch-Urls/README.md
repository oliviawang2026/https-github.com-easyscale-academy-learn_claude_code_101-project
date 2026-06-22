# Claude Code Basics (Part 2): Getting AI to Read Web Pages for You

## Why This Matters

You find a great technical doc online and want AI to help you make sense of it. The old-school approach: copy the whole thing → paste it into the AI → realize it's way too long to paste → give up.

**There's a much better way: just hand the AI a link and let it read the page itself.**

Claude Code can fetch and read web pages directly. All you need to do is drop in a URL — it'll "open" the page, read through the content, and answer your questions. It's easily 10× faster than copy-pasting.

---

## How It Works (Spoiler: It's Dead Simple)

Just paste a URL into the Claude Code input field (for example, [https://code.claude.com/docs](https://code.claude.com/docs) ) and tell it what you want to know:

```
Read this page and tell me what the main features of Claude Code are:
https://code.claude.com/docs

```

That's it. The AI will:

1. Visit the web page
2. Read its contents
3. Answer your question based on what it finds

---

## Common Ways to Use This

**Have the AI summarize a page:**

```
Read https://code.claude.com/docs
and give me the key takeaways.

```

**Have the AI explain a concept:**

```
https://docs.github.com/en/codespaces/about-codespaces/what-are-codespaces
What exactly is a Codespace? Explain it in plain English.

```

**Have the AI dig up specific info:**

```
https://code.claude.com/docs
Does this page mention anything about installation? Walk me through the steps.

```

---

## Try It Yourself

**Goal:** Get Claude Code to read its own official docs for you.

**Steps:**

1. Open Claude Code
2. Type or paste the following:

```
Read this page: https://code.claude.com/docs and describe what Claude Code is in 3 sentences.

```

3. Hit Enter

**What to expect:** The AI will fetch the official docs page and come back with a quick 3-sentence summary of what Claude Code is and what it can do.

---

## A Few Things to Keep in Mind

**Pages that work:**

- Any publicly accessible page (no login required)
- Technical docs, blog posts, news articles, etc.

**Pages that won't work:**

- Anything behind a login wall (your Gmail inbox, for instance)
- Paywalled or members-only content
- Sites with access restrictions

If the AI tells you it can't reach a page, you've probably hit one of these limitations. In that case, you'll need to copy and paste the content manually.

---

## Quick Recap

- **Just paste a URL** and the AI will read the page for you
- You can ask it to summarize, explain, or find specific details on the page
- Way faster than copying and pasting the whole thing

Next up: how to get the AI to read screenshots.