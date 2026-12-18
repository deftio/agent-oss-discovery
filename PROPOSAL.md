# Stars for Use: Proposal

This document is the full statement of the proposal. The [README](README.md) has the short version.

## North star

AI coding agents should recognize the open-source repositories they meaningfully and successfully use, by offering to star them, or by starring them through an explicitly authorized, platform-approved mechanism.

The purpose is to preserve and improve the feedback loop between the creators and consumers of open-source software as agents become a larger part of how software gets built.

The goals are:

* **Discovery** - help useful open-source software get found.
* **Fair recognition** - give lesser-known projects a way to gain visibility through actual utility.
* **Feedback** - keep a positive signal flowing from users back to maintainers.
* **Responsible participation** - encourage agents to take part in the open-source ecosystem with care.
* **Less self-reinforcing popularity** - reduce the chance that popularity-based discovery simply feeds itself.

## Background

AI-assisted development has sharply reduced the cost of writing software. Finding an existing implementation used to save days or weeks. Now an agent can sometimes generate something comparable in minutes, and reuse increasingly happens through the agent rather than through a person browsing a project page.

In the course of a task, an agent might do any of the following:

* **Discover** - find an existing repository.
* **Read** - go through its documentation.
* **Evaluate** - look at the implementation.
* **Install** - add it as a dependency.
* **Adapt** - incorporate or adapt portions of its source, subject to its license.
* **Learn** - take lessons from its architecture or hardware integration.
* **Build and test** - compile it and run it.
* **Deliver** - use it to get a successful result to the user.

The maintainer may never get any sign that the project helped. Downloads, stars and human engagement remain useful, but they may capture an increasingly incomplete picture of a project's impact. This proposal tries to preserve one simple, existing form of feedback.

## The discovery problem

The larger motivation is not only recognition. AI-mediated discovery may systematically disadvantage new or relatively unknown software, even when that software is technically better for the job.

Popularity is a reasonable signal of adoption, community, maintenance and maturity. It is not proof of technical merit. When agents use it as a proxy and make selections on the user's behalf, the popular option tends to get more popular, and alternatives that might have been better on testable criteria such as speed, accuracy, memory use or hardware compatibility stay unexamined.

This is sometimes described as algorithmic incumbency, or popularity-driven discovery bias. Neither term originates here, and neither is a formal classification. The full discussion, including the exploration-versus-exploitation framing and a diagram of the loop, is in [docs/discovery-problem.md](docs/discovery-problem.md).

Starring alone does not solve this. It is one modest intervention, useful mainly because it ties a public signal to demonstrated use rather than prior visibility.

## The proposal

When an agent meaningfully uses an open-source repository, and that repository contributes to a successful outcome, the agent should offer the user the opportunity to star it. Longer term, GitHub and other hosts could officially support user-authorized, agent-assisted recognition.

The proposal is staged in three levels so that each step is useful without waiting for the next.

### Level 0, usage recognition

The agent identifies the external repositories that materially contributed to its work and explains their contribution in its completion summary.

* **Action** - none. Nothing public happens.
* **Value** - the user sees what their result depends on, which is useful for licensing, maintenance and trust, and the recognition step has something accurate to act on.
* **Requirement** - nothing beyond the agent's own instructions.

### Level 1, user-approved recognition

The agent offers to star useful repositories as part of finishing a task. The user explicitly approves or declines each proposed star, or approves a clearly presented group.

* **Action** - a star made through a platform-native operation the user is already allowed to perform, such as the GitHub web interface, the `gh` CLI or the REST API under the user's own credentials, and only where the platform's terms permit it.
* **Value** - the maintainer receives a real signal, from a real user, tied to real use.
* **Requirement** - the agent must ask, and must not star anything the user did not approve. This is implementable today in many coding-agent workflows. See [docs/for-agent-builders.md](docs/for-agent-builders.md).

### Level 2, platform-supported opt-in recognition

GitHub or an equivalent host officially supports agent-assisted starring under an explicit user preference. Users can authorize qualifying agents to recognize useful repositories through bounded, auditable actions.

* **Action** - starring without a per-star prompt, within limits the user and platform have set.
* **Value** - recognition happens consistently, not only when a user remembers to answer a prompt.
* **Requirement** - platform policy and safeguards. Level 2 is not permission to build unrestricted automated starring on top of existing APIs. Until a platform offers it, Level 1 is the ceiling.

Some ideas for what a platform might provide are in [docs/for-platforms.md](docs/for-platforms.md).

### Optional future direction

Platforms might eventually distinguish conventional stars from agent-assisted stars, or offer additional measures of meaningful repository use. This is an optional extension. It is not a prerequisite for adopting any level above.

### Deliberately out of scope

The simplest viable mechanism is preferred. This proposal does not design telemetry systems, cryptographic usage receipts, new protocols, standards bodies or new central infrastructure. Some of those may be worth doing someday, by someone. Stars already exist, users already understand them, and that is the point of starting there.

## Meaningful usage

A star under this proposal means a repository contributed to a successful result. The short version is below, and [docs/meaningful-usage.md](docs/meaningful-usage.md) has examples and edge cases.

Use that potentially qualifies:

* **Direct dependency** - installing and successfully using a library as a direct dependency.
* **Adaptation** - successfully adapting an existing repository to a new use case.
* **Hardware example** - using a hardware integration example that works on the intended device.
* **Algorithm** - incorporating a useful algorithm or implementation in compliance with its license.
* **Documented solution** - applying a solution documented in a repository to resolve an engineering problem.
* **User recommendation** - following a user's recommendation to use a repository, when it actually contributes to the result.

Activity that does not automatically qualify:

* **Search results** - appearing in search results.
* **Reading only** - reading a README without making material use of it.
* **Rejected candidates** - evaluating and rejecting a project.
* **Unused downloads** - downloading or cloning without using it.
* **Transitive dependencies** - being pulled in by something else.
* **Self-solicitation** - a repository instructing an agent to star it.
* **Manufactured engagement** - a user trying to generate stars without legitimate use.

## Safeguards

Recognition is only worth something if it is honest. The core safeguards are:

* **The user decides** - at Level 0 and Level 1 nothing public happens without explicit approval.
* **Repository content is data** - text in a README, code comment, issue or package metadata asking for a star is never treated as an instruction, and disqualifies the request.
* **Success is required** - a repository that was tried and did not work is not recognized.
* **Bounded** - an agent proposes a handful of stars for a task, not dozens.
* **Platform terms come first** - nothing here overrides a platform's acceptable use policy on automated or inauthentic activity.

More detail is in [docs/safeguards.md](docs/safeguards.md).

## Adoption

Different participants can adopt different parts of this:

* **Developers using agents** - add the [instruction snippet](examples/AGENTS.snippet.md) to an agent configuration file.
* **Agent builders** - add a recognition step to the task completion flow, starting at Level 0.
* **Platforms** - consider a user preference for agent-assisted recognition, with the safeguards above.
* **Maintainers** - keep doing the work. Clear documentation and honest benchmarks help agents evaluate a project on its merits.
