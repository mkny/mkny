---
name: Agent task
about: Card for the roadmap board (idea or refined plan)
title: ""
labels: []
assignees: []
---

<!--
Copy to .github/ISSUE_TEMPLATE/agent-task.md in a repository the dispatcher
serves. Plans must keep every "## " heading below, in this order.
Candidate: fill Goal and Problem; leave the rest for Refinement.
Ready: every section filled, or explicitly "None", and approved by the owner.
-->

## Goal

One or two sentences: the outcome, not the steps.

## Problem

What is wrong or missing, and why it matters.

## Scope

- In: files and docs to change.
- Out: what this card deliberately does not do.

## Plan

1. Ordered implementation steps.

## Acceptance criteria

- [ ] Observable result
- [ ] Checks that must pass (name the repository's check commands)

## Constraints

- Files or areas that must not change
- No deploys, no live operations
- Conventions to follow (link the nearest example)

## Decide yourself / ask me

- Decide yourself: naming, internal structure, test layout
- Ask me: anything touching data, public interfaces, or credentials

## Owner-only steps

Live operations, secrets, hardware, or restore tests the agent must not do.
Write "None" if there are none.

## Deployment impact

What changes on merge to the default branch, data risk, rollback.

## Context

Links, related issues, prior decisions, error output.
