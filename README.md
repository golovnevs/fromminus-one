# −1 0 1 Product Companion

A Claude plugin based on Polina Popova’s **−1 0 1** product-creation methodology. It guides you from
“I want to create something of my own” to your **first paying customer**: a product of your own, for
other people, and paid for — purpose and profit together, in contact with reality.

Website: **https://fromminus.one**

## What it does

Claude becomes a warm, non-judgmental companion that walks you through 8 steps in two stages:

- **Stage −1 → 0, goal: a clear IDEA:** find a direction, set your profit goal, formulate the idea,
  find who pays and why
- **Stage 0 → 1, goal: a first paying customer whose transformation happened:** explore shapes,
  choose the shape, test with people, make an offer and get paid

On the way you build the key parts of your product, in your own words: PROFIT GOAL, IDEA
(THEIR TRANSFORMATION and who pays and why), SHAPE (FORMAT, CHANNEL, BUSINESS MODEL), TEST HYPOTHESIS
and OFFER. The methodology also stays with you when you move on to research, design, code, marketing
and sales.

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
- “We formulated my IDEA last time. Let’s continue with step 5 and explore shapes.”
- “Help me design the smallest test of my product with real people.”
- “My first test results are in. Help me analyze them and decide what’s next.”

## Tools

All tools are read-only.

| Tool | What it returns |
| --- | --- |
| `start_companion` | The companion: how it guides you through the −1 0 1 journey (the methodology itself stays private to the session) |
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
