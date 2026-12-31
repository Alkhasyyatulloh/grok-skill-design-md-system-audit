# Design.Md System Audit Skill for Grok

![Animated demo](demo.gif)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A DESIGN.md system audit skill for Grok that audits a DESIGN.md design-system file for completeness an agent can actually build from.

This DESIGN.md system audit is for creators and builders who use Grok and need a repeatable workflow instead of a one-off prompt. It solves this problem: You need a repeatable DESIGN.md system audit workflow instead of improvising each time.

**Platform:** for Grok  
**Tier:** Intermediate (Sedang)

> Independent project for Grok. Not official and not endorsed by Grok.

## What it produces

A complete DESIGN.md system audit deliverable: token coverage: color, type, spacing, radius; component states documented or missing; do/don't examples concrete enough to test; accessibility minimums explicit; fix list ordered by build impact.

## Install

To install this DESIGN.md system audit: paste `SYSTEM-PROMPT.md` as a system / custom instruction for Grok, then give your request in the chat. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (design.md or brand rules; product/screens; token sources; accessibility targets), then ask it to run the DESIGN.md system audit workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Startup DESIGN.md audit.

Output (shortened):

> Gaps, fix list.

See `examples.md` for three worked examples.

## Guardrails

- Learn from public systems; do not copy a brand's distinctive identity.
- Accessibility overrides brand taste.

## FAQ

**Is this DESIGN.md system audit official?** No. It is an independent, MIT-licensed skill for Grok, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [MCP Browser Automation Spec Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-mcp-browser-automation-spec)
- [Agent Worktree Merge Gate Spec Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-agent-worktree-merge-gate-spec)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
