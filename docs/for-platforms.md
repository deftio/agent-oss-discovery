# For Platforms

This document is for teams at GitHub and other source-code hosts. It sketches what Level 2, platform-supported opt-in recognition, might look like. It is a starting point for discussion, not a specification.

## Why a platform role

Level 1 works today, but it depends on the user answering a prompt at the end of every task, and on each agent getting the details right. A platform can make recognition consistent and safe in ways individual agents cannot, and it is the only party that can set and enforce limits across all agents.

It is also the only party that can say clearly whether agent-assisted starring is welcome. Until a platform does, Level 1 with explicit per-star approval is the appropriate ceiling.

## A possible shape

A minimal Level 2 might involve the following:

* **A user preference** - an explicit setting, off by default, that allows authorized agents to star repositories on the user's behalf when they contributed to a successful task.
* **A scoped permission** - a token scope or app permission covering only starring, separate from broader write access.
* **Limits** - a cap per task and per day, set by the platform with room for the user to lower it.
* **An audit view** - a list of agent-assisted stars, with the agent and time, where the user can review and undo them.
* **Easy revocation** - turning the preference off stops it immediately.

## Optional extensions

These are possible later steps, and none of them is required to adopt the basic idea:

* **Distinguishing agent-assisted stars** - recording that a star was agent-assisted, so maintainers and researchers can tell them apart if they want to.
* **Usage measures** - other ways to show that a repository was meaningfully used, beyond stars.
* **Abuse signals** - using the agent-assisted marker as an input to existing fake-star detection.

## Risks to plan for

Platform teams will know these well, but they are worth listing:

* **Star inflation** - more stars overall can reduce what each one means.
* **Prompt injection** - repositories trying to manipulate agents into starring them.
* **Account abuse** - fake accounts with agents attached, used to farm stars.
* **Incumbent advantage** - if agents only ever use popular projects, recognition reinforces the loop described in [the discovery problem](discovery-problem.md) rather than correcting it.

## What this proposal is not asking for

To be clear about scope, this proposal does not ask platforms to:

* **Change how stars rank anything** - ranking and trending are the platform's own decisions.
* **Build new infrastructure** - the preference, scope and audit view are the whole of it.
* **Endorse any agent or vendor** - the mechanism should be open to any agent that respects the limits.
