---
id: ADR-020
type: artifact
kind: adr
title: Hold slots in the order service, not a cache
status: proposed
product: delivery
epic: EP-031
created_at: 2026-12-05T19:22:19.006Z
created_by: rafa
updated_at: 2026-12-05T19:22:19.006Z
updated_by: rafa
revision: 1
---

## Context

A slot hold must survive a restart of the checkout.

## Decision

Proposed: the order service holds slots in its own table.
