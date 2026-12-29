# Yieldkit for Claude Code

A Claude Code plugin that teaches your agent to build a [Yieldkit](https://yieldkit.dev) integration: paid surveys inside your app, with every balance, hold and cash-out handled by Yieldkit.

## Install

In Claude Code:

```
/plugin marketplace add localist-app/yieldkit-claude-plugin
/plugin install yieldkit@yieldkit
```

To get updates automatically, open `/plugin`, go to **Marketplaces**, select **yieldkit** and turn on auto-update.

Then ask Claude Code to add Yieldkit to your app. The skill loads on its own whenever the work touches Yieldkit.

## What's inside

One skill, `yieldkit`: the build order (server first, then app), the rules that matter (secret keys stay on your server, offers load from the phone, webhooks are verified before parsing), the test-mode loop, and going live.

Full docs: https://yieldkit.dev/docs
