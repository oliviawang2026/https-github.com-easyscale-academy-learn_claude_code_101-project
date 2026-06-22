# Claude Code Login Guide: Connecting to Your AI Coding Assistant

## 📋 What You'll Learn

- The two ways to log into Claude Code (local vs. remote)
- How to authenticate in cloud environments like GitHub Codespaces
- A beginner-friendly introduction to how OAuth authorization works

## 🎯 Why Does This Matter?

Picture this: you've got an incredibly powerful coding assistant that can write code, squash bugs, and refactor entire projects for you. But here's the catch — how do you prove who you are so it knows you're allowed to use it?

That's the problem authentication solves.

Claude Code is one of the most capable AI coding tools available today, and its login system is designed to be remarkably flexible. Whether you're on your own laptop, a cloud server, or a bare-bones command-line environment with no graphical interface at all, you can still sign in and get to work.

Today, we're going to walk through how to get Claude Code up and running in any environment you might find yourself in.

## 📝 Before You Start

This tutorial assumes:

- You already have Claude Code installed (running `` claude `` in your Terminal doesn't throw an error)
- You have a paid Claude subscription (Pro, Max, Team, or Enterprise)
- You know how to open a Terminal (command line)

---

## 📖 The Login Process, Step by Step

### Step 1: Launch Claude Code and Pick a Theme

Type `` claude `` in your Terminal and press Enter. You'll be greeted by a fun welcome screen — a pixel-art Claude logo (an orange robot with grey cloud shapes) and a friendly "Let's get started." prompt.

First up, Claude Code asks you to choose an interface theme. You'll see a selection menu highlighted with a red border:

![01-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-1.png)

```
Choose the text style that looks best with your terminalTo change this later, run /theme

```

Your options:

1. Dark mode ✓ (selected by default)
2. Light mode
3. Dark mode (colorblind-friendly)
4. Light mode (colorblind-friendly)
5. Dark mode (ANSI colors only)
6. Light mode (ANSI colors only)

Use the arrow keys to pick the one you like, then press Enter to confirm. For most people, the default Dark mode works great.

### Step 2: Choose How to Log In

After selecting your theme, you'll see the login method screen:

```
Claude Code can be used with your Claude subscription or billed based on API usage through your Console account.

Select login method:
> 1. Claude account with subscription · Pro, Max, Team, or Enterprise
  2. Anthropic Console account · API usage billing

```

There are two options here:

![02-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-2.png)
**Option 1: Claude account with subscription** — This is for users who pay a monthly Claude Pro/Max/Team/Enterprise subscription. If you're paying a monthly fee for Claude, this is the one you want.

**Option 2: Anthropic Console account** — This is for developers who pay based on API usage. Choose this if you're billing through the Anthropic developer platform.

**The vast majority of learners should pick Option 1.** Select it with the arrow keys and press Enter.

---

### Step 3: Authorize Access (Two Possible Paths!)

What happens next depends on the environment you're working in.

#### Path A: On Your Local Machine (The Easy Way)

If you're running Claude Code on your own Mac or Windows computer, the system will usually **open your browser automatically** and take you to an authorization page.

The page will say:

```
Claude Code would like to connect to your Claude chat account

YOUR ACCOUNT WILL BE USED TO:
✓ Access your Anthropic profile information
✓ Contribute to your Claude subscription usage
✓ Access your Claude Code sessions

```

At the bottom of the page, you'll see the account you're currently signed into (something like [xxx@easyscalecloud.com](mailto:xxx@easyscalecloud.com)). Once you've confirmed it's the right account, click the white Authorize button.

![03-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-3.png)
After you click, the browser will redirect and Claude Code will finish logging in automatically back in your Terminal. Done!

#### Path B: In GitHub Codespaces or a Remote Server (Manual Steps Required)

This is actually the more common scenario for learners. Why? Because:

- You don't want to clutter up your own machine's environment
- Codespaces is a sandbox — if something breaks, no big deal
- Sooner or later, you'll need to work on servers that don't have a graphical interface

**Here's the wrinkle:** Codespaces does have a Terminal, but it doesn't have a real browser. When Claude Code tries to open the authorization page, it tells your local browser to open a `` localhost:xxxxx `` address — but that address points to your local machine, not Codespaces!

So you'll probably see an error page like this:

```
This site can't be reached
localhost refused to connect.
ERR_CONNECTION_REFUSED

```

![04-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-4.png)
**Don't panic**! The Claude Code team anticipated this exact problem.

When Claude Code detects that the browser might not work, it displays a fallback option in the Terminal. You'll see something like this:

```
Browser didn't open? Use the url below to sign in (c to copy)

https://claude.ai/oauth/authorize?code=true&client_id=...(a very long URL)

Paste code here if prompted >

```

![05-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-5.png)
Heads up: If you're using Codespaces inside VS Code, you might first see a dialog asking "Do you want Code to open the external website?" This popup shows the Local Auth URL, which is not what you need. Click Cancel to dismiss it.

The URL you actually want is the one displayed in the Terminal background, underneath the "Browser didn't open?" message.

### Step 4: Complete the Remote Authorization Manually

1. **Copy the URL:** In the Terminal, highlight the long `` https://claude.ai/oauth/authorize?... `` URL and copy it.
2. **Open it in any browser:** Chrome or Safari on your laptop, or even a browser on your phone — anything works.
3. **Click Authorize:** Just like in Path A, verify your account and click the authorize button.
4. **Grab the Authentication Code:** After authorization succeeds, the page will display:

```
Authentication Code
Paste this into Claude Code:

17R7uq...mpRdaE (a verification code)

Copy Code

```

![06-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-6.png)

5. Click Copy Code to copy the verification code.
6. **Paste it into Claude Code:** Switch back to the Terminal, paste the code after `` Paste code here if prompted > ``, and press Enter.

![07-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-7.png)

6. **Confirm the success message:** If the code is valid, you'll see:

```
Logged in as your-email@example.com
Login successful. Press Enter to continue...

```

![08-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-8.png)

### Step 5: The Claude Code Main Interface

Once you're logged in, you'll land on a brand-new screen:

- The top shows "Claude Code v2.1.12" (your version number may differ)
- A cute pixel-art Claude avatar sits on the left
- It says "Welcome back [your name]!"
- On the right, you'll find "Tips for getting started" and a "Recent activity" section
- At the bottom is an input field with a `` > `` prompt — this is where you talk to Claude Code

### Step 6: Make Sure the AI Is Working

Time to test whether your AI assistant is ready to go. Type the following into the input field:

```
who are you?

```

Press Enter, and Claude Code should reply with something like:

```
I'm Claude Code, Anthropic's official CLI tool for Claude. I help you with software engineering tasks like:

- Writing and debugging code
- Exploring and understanding codebases
- Adding new features and fixing bugs
- Running tests and builds
- Managing git operations
- And more

I'm integrated with your editor and can use tools to read files, run commands, search code, and execute specialized agents for complex tasks.

Is there something specific you'd like help with?

```

If you see that response, your AI coding assistant is officially online. Congratulations — you now have access to one of the most powerful coding agents available!

![09-claude-code-basic.png](img/03-Login-Claude-Code/03-Login-Claude-Code-9.png)

---

## 🔑 A Quick Explainer: What Is OAuth?

You might be wondering: why is the login process so involved? Why can't you just type in a username and password?

This is where a security mechanism called **OAuth** comes in. Here's a real-world analogy to make it click:

Imagine you live in a gated community (your Claude subscription account). A delivery driver (Claude Code) shows up with your food order.

- **The old-school way:** You give the driver a copy of your house key. Risky! What if they lose it?
- **The OAuth way:** The driver arrives at the gate, and the security guard (Claude's authorization system) calls you: "Someone named Claude Code wants to come in to make a delivery. Do you approve?" You say yes, the guard lets them in — but never hands over your key.

The benefits of OAuth:

- Claude Code never learns your password
- You can revoke access at any time
- Even if Claude Code has a security flaw, your account stays safe

You've been using this mechanism every time you tap "Sign in with Google" or "Log in with WeChat" in other apps. Today might be the first time you've walked through the flow manually, but this concept will be your companion throughout your entire tech career.

---

## 💡 Helpful Tips

**If you have multiple Claude accounts** or want to switch to a different one, type this inside Claude Code:

```
/login

```

This re-triggers the login flow so you can choose a different account.

**If you want to change your theme**, type:

```
/theme

```

---

## 👨‍🏫 A Note from Your Instructor: Why Claude Code's Login Design Is Worth Studying

You might think — login is just login, what's there to talk about?

Let me explain why there's real product design wisdom hiding behind this seemingly simple process.

### Designed to Work Without a Browser

Claude Code's login flow gracefully handles three different scenarios:

1. A local computer (opens the browser automatically)
2. A browser is available but can't redirect back (provides an authentication code)
3. No browser at all (copy a URL to any device and authorize from there)

This design pattern is called **graceful degradation**: deliver the smoothest possible experience under ideal conditions, but still get the job done when conditions are less than perfect.

This isn't just a technical detail — it's a product philosophy. Good tools don't give up just because the environment isn't ideal. They find a way to let users complete the task regardless.

### The Power of the Command Line

A lot of people see Claude Code for the first time and ask: "Why not just make it a nice app with a GUI?"

The answer: **the command line is the most universal interface there is.**

Your MacBook, your company's Linux servers, a Codespaces instance in the cloud, a Raspberry Pi running Ubuntu — if it has a Terminal, Claude Code can run on it. This "go anywhere" design means the most powerful AI coding tool can reach every corner of your workflow.

Down the road, when you need to debug on a production server, troubleshoot inside a Docker container, or automate tasks in a CI/CD pipeline, you'll appreciate that Claude Code chose the command line.

### Your First Hands-On Encounter with OAuth

Today, you walked through a complete OAuth authorization flow with your own hands. That experience is worth more than reading ten articles about it.

You've gone from "I've heard of OAuth" to "I've actually used OAuth." When you're building your own app someday and need to integrate third-party login, you'll think back to today: oh, so *that's* what's happening behind that "Sign in with Google" button.

**Congratulations on connecting to one of the most powerful AI coding assistants available!**

Now it's time to start creating with it.

---

## ✅ Completion Checklist

- [ ] Successfully ran `` claude `` in Terminal and saw the welcome screen
- [ ] Chose a theme that works for you (Dark mode / Light mode)
- [ ] Selected the correct login method (Subscription users pick Option 1)
- [ ] Completed authorization successfully (whether via auto-redirect or manual code paste)
- [ ] Saw the "Login successful" message and pressed Enter to reach the main interface
- [ ] Saw the "Welcome back [your name]!" greeting
- [ ] Typed `` who are you? `` in Claude Code and received a full self-introduction response

## 💡 Key Takeaways

1. **Two login methods:** Subscription (monthly plan) and API (pay-per-use) — most people should pick the first one.
2. **Local vs. remote:** On a local machine, the browser opens automatically. In environments like Codespaces, you'll need to manually copy a URL and paste a verification code.
3. **What OAuth really does:** It gives Claude Code permission to access your account without ever exposing your password.
4. **Switching accounts:** Use the `` /login `` command any time you need to re-authenticate.
5. **Why the command line wins:** Claude Code runs anywhere there's a Terminal — that's the whole point.