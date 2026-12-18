# Stars for Use

Stars for Use is an open proposal that AI coding agents should recognize the open-source repositories they meaningfully and successfully use, by offering to star them, or by starring them through an explicitly authorized, platform-approved mechanism.

It is a small idea. The aim is to keep a feedback loop between the people who write open-source software and the people (and now agents) who use it.

## Why this exists

For a long time, finding an existing library saved days or weeks of work, so people went looking, found something, and often left a star or an issue on the way. Coding agents now do much of that searching, reading, installing and adapting on a user's behalf. The maintainer may never learn that their project helped.

I note a second, larger concern. If agents lean on popularity as a proxy for quality, new or lesser-known projects can stay invisible even when they are measurably better at the job. Recognizing actual use is one modest way to let utility, rather than prior visibility, feed back into discovery.

The longer argument is in [docs/discovery-problem.md](docs/discovery-problem.md).

## The proposal in brief

The proposal is described as three incremental levels. Each one is useful on its own, and the first two can be adopted today without new infrastructure.

* **Level 0, usage recognition** - the agent names the external repositories that materially contributed to its work, and says how, in its completion summary. No public action is taken.
* **Level 1, user-approved recognition** - the agent offers to star those repositories. The user approves or declines each one, or a clearly presented group. The star is made with the platform's normal mechanism, as the user's own action.
* **Level 2, platform-supported opt-in recognition** - GitHub or another host officially supports agent-assisted starring under an explicit user preference, with bounded and auditable actions. This needs platform policy and safeguards, and is not a license to automate starring with today's APIs.

The full text is in [PROPOSAL.md](PROPOSAL.md).

## What it is not

It helps to say plainly what this initiative does not do:

* **Not a product** - there is nothing to buy, sign up for or install.
* **Not a donation request** - stars are not money, and nobody is asked for either.
* **Not a ranking scheme** - the goal is accurate signal, not more stars. Inflated or manufactured stars work against it.
* **Not a fix for discovery bias** - starring is one small corrective signal among many that are needed.

## Using it today

There are short pieces here that can be dropped into existing workflows:

* **For agent users** - [examples/AGENTS.snippet.md](examples/AGENTS.snippet.md) is a block of instructions you can paste into an `AGENTS.md`, `CLAUDE.md` or similar file to get Level 0 and Level 1 behavior from your agent.
* **For agent builders** - [docs/for-agent-builders.md](docs/for-agent-builders.md) describes how a completion workflow can offer stars safely.
* **For platforms** - [docs/for-platforms.md](docs/for-platforms.md) sketches what a Level 2 user preference might look like.
* **For maintainers** - [docs/for-maintainers.md](docs/for-maintainers.md) covers what maintainers can and should not do. In short, write good docs and do not ask agents to star you.

## What counts as use

A star under this proposal reflects that a repository contributed to a successful result. Installing and using a library counts. Reading a README and moving on does not. A repository that tells an agent to star it is disqualified from that alone. The detailed criteria are in [docs/meaningful-usage.md](docs/meaningful-usage.md), and the safeguards in [docs/safeguards.md](docs/safeguards.md).

## Questions and contributions

Common questions are collected in [FAQ.md](FAQ.md). Discussion, critique and improvements are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). Disagreement is useful here, particularly from maintainers, agent builders and platform teams.

## About

Stars for Use was started by Manu Chatterjee ([@deftio](https://github.com/deftio)) as a personal Deftio initiative. It is not affiliated with any employer, client, commercial venture or platform vendor.

The text is licensed under [CC BY 4.0](LICENSE). The snippets in `examples/` are also available under the [MIT license](examples/LICENSE) so they can be copied into any project.
