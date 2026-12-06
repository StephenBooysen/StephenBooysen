---
id: apr_adr013
type: adr
itemId: PRD-031
subject: ADR-013
title: Release expired holds through events, not polling
from: null
to: null
requestedBy:
  id: rhea-voss
  name: Rhea Voss
  kind: agent
requestedAt: 2026-12-03T13:06:11.599Z
reviewers:
  - id: stevie
    role: Engineering
    status: approved
    at: 2026-12-03T18:36:11.599Z
status: approved
decidedAt: 2026-12-03T18:36:11.599Z
decidedBy: stevie
sampleData: true
dueAt: 2026-12-04T23:59:59.000Z
---

The Slot API publishes slot.released on the existing event bus when a hold expires.
