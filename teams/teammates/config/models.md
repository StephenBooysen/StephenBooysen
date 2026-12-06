---
reflection: haiku
models:
  haiku:
    name: Claude Haiku
    tier: LIGHT
    symbol: $
    description: Fast and cheap. Routine, high-volume work.
    provider: anthropic
    modelId: claude-haiku-4-5
    baseRate: 4
    computePerHour: 2.5
    toolsPerHour: 0.5
    color: '#F2A27E'
    maxTokens: 16000
    pricing:
      input: 1
      output: 5
      cacheRead: 0.1
      cacheWrite: 1.25
    pricingReviewedAt: 2026-09-25
  sonnet:
    name: Claude Sonnet
    tier: BALANCED
    symbol: $$
    description: The everyday choice for most roles.
    provider: anthropic
    modelId: claude-sonnet-5-5
    baseRate: 16
    computePerHour: 10
    toolsPerHour: 2
    color: '#C2471F'
    effort: medium
    fallbacks: true
    maxTokens: 32000
    pricing:
      input: 2
      output: 10
      cacheRead: 0.2
      cacheWrite: 2.5
    pricingReviewedAt: 2026-09-25
  opus:
    name: Claude Opus
    tier: PREMIUM
    symbol: $$$
    description: Deep reasoning and long, complex tasks.
    provider: anthropic
    modelId: claude-opus-5-5
    baseRate: 50
    computePerHour: 31
    toolsPerHour: 5
    color: '#241C1A'
    effort: high
    fallbacks: true
    maxTokens: 64000
    pricing:
      input: 4
      output: 20
      cacheRead: 0.2
      cacheWrite: 5
    pricingReviewedAt: 2026-09-25
---

# Models

The model catalogue offered when hiring a teammate.

- **baseRate** is the suggested hourly billing rate for a new hire on this model.
- **computePerHour** and **toolsPerHour** make up the cost breakdown on a teammate's profile. Margin is the hourly rate minus both.
- **pricing** is the provider's list price in USD per million tokens. It is used to record the actual API cost of each task. These values are Anthropic's first-party list prices as of 2026-09-25; check them against current pricing before relying on them.
- **pricingReviewedAt** is when the prices were last checked. Edit prices on Settings → Models & pricing.
- **reflection** is the model a teammate uses to write memory after a task.
