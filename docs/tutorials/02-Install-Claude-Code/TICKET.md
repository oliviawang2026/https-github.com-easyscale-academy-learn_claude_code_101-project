# Exercise: Install Claude Code

## Objective

Read the tutorial *Installing Claude Code: Manage Your AI Dev Tools with mise*, then use mise to install Claude Code in a GitHub Codespace.

**Estimated time: 15–20 minutes**

## Steps

1. **Read the tutorial first** — Read the full tutorial: *[Installing Claude Code: Manage Your Claude Code with mise](https://github.com/easyscale-academy/learn_claude_code_101-project/tree/02-Install-Claude-Code/)*
2. Fork the teaching repository.
3. Switch to the `02-Install-Claude-Codee` branch
4. Create a Codespace on that branch
5. Follow the tutorial to run mise trust, mise activate, and mise install
6. Verify that `which claude` outputs a path

> **Tip:** The key to this exercise is the configuration inside the mise.toml file. The other files in the repository are just teaching examples and don't affect the installation process.

## Checklist

- [ ] **Fork the repo** — Fork learn_claude_code_basic-project to your own GitHub account
- [ ] **Switch branches** — In your forked repo, switch to the `02-Install-Claude-Codee` branch
- [ ] **Create a Codespace** — Spin up a new Codespace on the correct branch
- [ ] **Confirm the branch** — Once inside the Codespace, double-check that you're on the right branch (switch if needed)
- [ ] **Trust the config** — Run `mise trust` to trust the mise.toml in the current directory
- [ ] **Activate mise** — Run `mise activate` to enable mise monitoring
- [ ] **Install the tools** — Run `mise install` to install Claude Code
- [ ] **Verify the installation** — Run `which claude` and confirm it outputs a path (e.g., `/home/codespace/.local/share/mise/installs/claude/latest/bin/claude`)