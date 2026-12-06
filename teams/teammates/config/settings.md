---
owner:
  id: stevie
  name: Stevie
  title: Team owner
budgets:
  week: 2100
  month: 9000
  quarter: 26000
costCentres:
  - Support
  - Growth
  - Sales
  - Sales ops
  - Web
  - Platform
  - Operations
  - Delivery squad
  - Checkout squad
  - Platform team
billing:
  currency: USD
  tokensPerHour: 300000
  billingIncrementHours: 0.1
  estimateHoursPerMonth: 80
  estimateOutputTokens: 4000
  invoiceDueDay: 15
alerts:
  warnAtPct: 80
---

# Settings

Global settings for the Teammates workspace.

- **budgets** are the spend limits per billing period, in USD.
- **billing.tokensPerHour** converts the tokens a teammate processes into billable hours. Hours are rounded up to **billing.billingIncrementHours**, then multiplied by the teammate's hourly rate.
- **billing.estimateOutputTokens** is the typical output used to estimate a task's cost before it runs, for approval thresholds.
- **alerts.warnAtPct** raises a warning when a teammate's monthly cap or a budget passes this share. **alerts.webhookUrl** (optional) receives the alerts as JSON.

Edit these on the Settings screen.
