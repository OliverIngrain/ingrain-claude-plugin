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
/plugin marketplace add OliverIngrain/ingrain-claude-plugin
/plugin install ingrain-items@ingrain-marketplace
```

Then run `/mcp`, choose **ingrain**, and sign in to Ingrain in your browser and tap **Allow**. Now ask, for example: "Make me 10 Ingrain items on the parts of a plant cell."

## What it sends and reads

- **To Ingrain** (app.ingrainlearning.uk, over HTTPS, only after you sign in and allow it): the items Claude writes for you (question, answer, source, subject and section), and requests to check items, plan a subject's topics, read files you uploaded to Ingrain yourself, and see how many items are due and how many drafts are waiting.
- **From Ingrain:** Ingrain's item-writing guide, check results, topic outlines, the text of your own uploaded files, and those two counts. Never your items, answers or progress.
- Nothing is sent anywhere else by the plugin. Claude may search the web for sources if you ask it to; that is Claude's own tool, not part of this plugin.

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
