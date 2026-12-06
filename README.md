# Ingrain items: a Claude plugin

Turn what you're studying into recall items in [Ingrain](https://ingrainlearning.uk), then practise them with spaced recall in the Ingrain app.

This plugin gives Claude:

- **The Ingrain connector** (`https://app.ingrainlearning.uk/mcp`). You sign in to your Ingrain account in your browser and tap **Allow**. Claude can then add draft items to your Ingrain inbox and read files you uploaded to Ingrain yourself. Otherwise it can see only how many items are due and how many drafts are waiting. It can't read your items, answers or progress.
- **The "Ingrain items" skill**, which teaches Claude Ingrain's method: plan the topics, find good sources, write one fact per item with its source, check the items, then send them to you as drafts. Nothing joins your practice until you approve it in Ingrain.

## Who it's for

Adults (18+) with an Ingrain account. Ingrain is not available to under-18s through this plugin.

## Install

In Claude Code:

```
/plugin install <this repository>
```

Then ask, for example: "Make me 10 Ingrain items on the parts of a plant cell." The first time, Claude opens Ingrain so you can sign in and allow the connection.

## Limits

An assistant can add up to 250 items a day to an Ingrain account. Which plans include connecting your own AI is shown on [ingrainlearning.uk/individuals](https://ingrainlearning.uk/individuals).

## Privacy

Ingrain's [privacy notice](https://ingrainlearning.uk/privacy) explains what Ingrain does with your data. Your chat with Claude is handled by Anthropic under its own terms and privacy policy.

## Contents

- `.claude-plugin/plugin.json`: the plugin's details.
- `.mcp.json`: the Ingrain connector.
- `skills/ingrain-items/SKILL.md`: the skill.

## Licence

Copyright (c) 2026 Ingrain Learning Ltd. All rights reserved. See [LICENSE](LICENSE).
