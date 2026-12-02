---
name: project-handoff
description: Capture a project handoff or resume one in a fresh AI session. Use when switching agents, recovering context after a long gap, or replacing a stale session summary with a short, evidence-backed record of decisions, unfinished work, and the next action.
license: MIT
---

# Project Handoff

Use the project's existing sources to make one task resumable. A handoff points to those sources and captures the work in flight.

## Start with the right project

Confirm the project root and the task from the user's request and local project instructions. In Git, inspect the current worktree and branch if they affect the handoff. In a monorepo, resolve the relevant package before searching for details. If two projects fit and the choice affects what happens next, ask which one.

Locate the current status and decision records named by the project. Follow only evidence links relevant to the task. Treat archived plans, prior assistant summaries, and task exports as leads. A newer timestamp does not override a decision unless the source has authority to change it.

## Capture a handoff

1. State the goal and a checkable finish condition. Record the current branch or revision and any uncommitted paths needed for the next step.
2. Separate decisions, verified results, and open questions. For each result, include a file or command and the material outcome. If a test was added without being run, say so. If a result applies only to a particular revision, environment, or narrow test, keep that limit.
3. Give the next agent one concrete first action and say what result would change its decision. Name any blocker or approval that matters. A note about past approval does not extend it to a new target, environment, or action.
4. Use the repository's existing handoff location when it has one. Otherwise, return the handoff in chat unless the user requests a file. Use [the template](references/handoff-template.md) as a guide. Link to evidence without copying credentials, raw logs, personal data, or unrelated notes into the handoff.

## Resume a handoff

1. Compare the handoff with the current branch, changed files, active status, and relevant decisions. Check dated claims before relying on them. Keep existing working changes intact.
2. If an authoritative decision explicitly supersedes the handoff, resume from that decision. If sources of equal authority conflict, state the conflict and identify what would resolve it. Continue any work that does not depend on that answer. If a project is archived, report its status and archive pointer. Resume implementation only with a current instruction that reopens it.
3. Give a brief status with sources and the first safe action. Continue that action when the user asked you to resume work and it is in scope. For a status-only request, end with the action and leave the project files as they are.

## Before handing back

Check that each completed item has evidence, each unresolved item remains visible, and the first action fits the current decision and scope. Confirm that links resolve from the handoff's intended location.
