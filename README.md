# Yieldkit for Claude Code

A Claude Code plugin that teaches your agent to build a [Yieldkit](https://yieldkit.dev) integration: paid surveys inside your app, with every balance, hold and cash-out handled by Yieldkit.

## Install

In any terminal (works with the VS Code and JetBrains extensions too):

```bash
claude plugin marketplace add yieldkit-dev/claude-plugin
claude plugin install yieldkit@yieldkit
```

Start a new Claude Code session after installing. To update later:

```bash
claude plugin marketplace update yieldkit
claude plugin update yieldkit@yieldkit
```

In the Claude Code terminal app, the same thing works as `/plugin marketplace add …` and `/plugin install …`.

Then ask Claude Code to add Yieldkit to your app. The skill loads on its own whenever the work touches Yieldkit.

## What's inside

One skill, `yieldkit`: the build order (server first, then app), the rules that matter (secret keys stay on your server, offers load from the phone, webhooks are verified before parsing), the test-mode loop, and going live.

Full docs: https://yieldkit.dev/docs
