# −1 0 1 Product Companion

A Claude plugin based on Polina Popova’s **−1 0 1** product-creation methodology. It guides you from
“I want to create something of my own” to your **first paying customer**: from who you are, for other
people, and in contact with reality.

Website: **https://fromminus.one**

## What it does

Claude becomes a warm, non-judgmental companion that walks you through 10 steps:

- **Session 1 (about 60 min), −1 → 0:** VALUES, MISSION & direction, MY WHY, THEIR TRANSFORMATION, PRODUCT IDEA
- **Session 2 (about 60 min):** resources & FORM options, choosing a FORM, TEST HYPOTHESIS
- **In real life (days to weeks):** running the test, then an honest OFFER and your first payment

On the way you build the BUILDING BLOCKS of your product, in your own words: VALUES, MISSION,
PRODUCT IDEA (MY WHY + THEIR TRANSFORMATION), FORM, TEST HYPOTHESIS and OFFER. The methodology also
stays with you when you move on to research, design, code, marketing and sales.

## Subscription required

The plugin connects Claude to the −1 0 1 server at `https://fromminus.one/mcp`, which serves the
methodology to subscribers. Access costs **€50 per month** (VAT included), billed through Stripe
with Link as merchant of record. Cancel any time. Subscribe at https://fromminus.one.

The first time Claude uses the plugin, you sign in with the email you subscribed with and a
one-time code. Without an active subscription the tools return a link to subscribe.

## Install

**Claude apps (claude.ai, desktop, Cowork):** add this repository as a plugin marketplace, install
**−1 0 1 Product Companion**, then open the plugin’s Connectors and connect.

**Claude Code:**

```
/plugin marketplace add golovnevs/fromminus-one
/plugin install minus-one-zero-one@minus-one-zero-one
```

Then run `/mcp`, choose `minus-one-zero-one` and authenticate.

## Example prompts

- “I want to build my own product, but I don’t have an idea yet.”
- “I have an idea for an app that helps parents plan meals. Help me understand whether it’s really mine and who it’s for.”
- “We formulated my PRODUCT IDEA last time. Let’s continue with step 6: resources and FORM options.”
- “Help me design the smallest test of my product with real people.”
- “My first test results are in. Help me analyze them and decide what’s next.”

## Tools

All tools are read-only.

| Tool | What it returns |
| --- | --- |
| `start_companion` | How the companion behaves and how to start the journey (the skill instructions) |
| `get_methodology` | The −1 0 1 methodology: definitions, BUILDING BLOCKS, the 10-step map and decision rules |
| `get_plan_template` | The structure of the product working file (`product-plan.md`) |
| `account_status` | Whether your access is active, until when, and where to manage it |

## Privacy

Your conversations stay in Claude; the server only sees your email address and your subscription
status, plus which part of the methodology Claude requests. Details:
[privacy policy](https://fromminus.one/privacy) · [terms](https://fromminus.one/terms) ·
[refunds](https://fromminus.one/refunds) · [legal notice](https://fromminus.one/imprint).

## Support

Questions and access problems: see the contact details at https://fromminus.one/imprint.

## License

The files in this repository are released under the [MIT License](LICENSE). The −1 0 1 methodology
served by the server is © Polina Popova, all rights reserved.
