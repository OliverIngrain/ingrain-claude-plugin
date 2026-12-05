---
status: draft
owner: Engineering and releases
threads: []
feeds: AI channel route B (Project files/product/ai-channel-strategy-v1.md, section 0 step 3); Oliver "ok get it built", 5 Dec 2026
next: Security and Legal review; Oliver's yes before any public repo or directory submission, due 2026-12-12
updated: 2026-12-05
---

# Ingrain items: Claude plugin (local only)

A Claude plugin with one Skill, "Ingrain items", and a reference to Ingrain's connector (`https://app.ingrainlearning.uk/mcp`). The Skill teaches the assistant Ingrain's method: plan the topics with `plan_items`, find sources in a set order, write one-fact items to the published standard, check them with `check_items`, and send them with `add_items` as drafts the learner approves.

**Not published.** No public GitHub repo has been made and nothing has been submitted to any directory: both need Oliver's typed yes (the plugin directory requires a public repo).

**Licence and repo (Oliver, 5 Dec 2026: "keep it proprietary ill make it a private repo until its ready and secure").** The plugin stays proprietary. Oliver makes a PRIVATE GitHub repo for it himself; it goes public, and to the plugin directory, only when he says it is ready and secure.

## Files

- `.claude-plugin/plugin.json`: the plugin's name, version and description.
- `.mcp.json`: the Ingrain connector (remote HTTP, OAuth sign-in in the browser).
- `skills/ingrain-items/SKILL.md`: the Skill.

## Depends on the connector-v1-min release

The Skill calls `plan_items`, `check_items` and `get_study_summary`, which are built on branch `connector-v1-min` and not yet live. Until that release, `check_items` and `plan_items` don't exist on the live server. Test the plugin against a local server (below) until then.

## Try it locally

1. Start the app from the `connector-v1-min` worktree with the fake AI (see that repo's CLAUDE.md, "Run and test").
2. In Claude Code: `claude --plugin-dir <this folder>`, after changing the URL in `.mcp.json` to the local server's `/mcp` for the test (change it back afterwards).
3. Ask: "Make me 5 Ingrain items on the parts of a plant cell." Approve the drafts in the local app.

## What's public and what isn't

Everything here is meant to be public once Oliver says yes (the item standard is published by design). Nothing here contains Ingrain's scheduling, scoring thresholds, drafting prompts or knowledge-map structure (ai-channel-strategy-v1.md, section 2.4).
