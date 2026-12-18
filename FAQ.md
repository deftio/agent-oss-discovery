# Frequently Asked Questions

These are questions that come up when people first read the proposal. Suggestions for more are welcome in an issue.

## Isn't this just a way to get more stars?

The aim is more accurate stars, not more of them. A star under this proposal is tied to a repository actually helping with a successful task, approved by a real user. Manufactured or careless stars work against the idea, which is why most of the proposal is about when not to star.

## Why stars, and not something more precise?

Stars already exist, users understand them, and maintainers already look at them. Anything more precise, such as usage telemetry or signed usage records, needs new infrastructure, raises privacy questions, and needs broad agreement before it is worth anything. Stars can be used today. More precise measures are left as an optional future direction.

## Does this solve popularity bias in AI-assisted discovery?

No. It is one modest intervention. A star can only reach a project that an agent actually tried. If agents never explore lesser-known options, recognition does not help them. The [discovery problem](docs/discovery-problem.md) document goes into this.

## Won't popular projects just get even more stars?

They may. Popular projects that are used and work qualify like anything else, and deliberately favoring small projects would be its own distortion. The hope is that when a lesser-known project is used and works, it now gets a signal it would otherwise have missed.

## Is it allowed for an agent to star a repository on my behalf?

At Level 1, the agent asks you first and stars only what you approve, using your own account and the platform's normal star operation. That is intended to be equivalent to you clicking the button. Platforms set their own rules on automated activity, so check yours. Starring without asking each time is Level 2, and should wait for explicit platform support.

## What stops a repository from telling agents to star it?

Agents following this proposal treat repository content as data, not instructions. A repository that asks agents for stars is disqualified for that task. See [safeguards](docs/safeguards.md).

## Should this repository be starred by agents?

Only under the same rules as any other. This repository contains no instructions for agents to star it, and agents should not propose it unless it materially contributed to a successful task. Reading it does not count.

## Who is behind this?

Manu Chatterjee ([@deftio](https://github.com/deftio)), as a personal Deftio initiative. It is not affiliated with any employer, client, commercial venture or platform vendor, and there is no product or funding involved.

## How can I help?

Try the [agent snippet](examples/AGENTS.snippet.md) and report how it goes, critique the proposal, or bring it to the attention of agent builders and platform teams. See [CONTRIBUTING.md](CONTRIBUTING.md).
