# For Agent Builders

This document describes how a coding agent, or the harness around one, can implement Level 0 and Level 1. Neither requires new infrastructure. Both fit into the step where an agent finishes a task and reports back.

## Where it fits

Most agents end a task with a summary of what was done. Recognition is a short addition to that summary, followed by an optional prompt.

1. **Track candidates during the task** - note external repositories the agent installed, adapted or relied on, along with what each one did.
2. **Filter at the end** - keep only those that pass the [meaningful usage](meaningful-usage.md) test, and drop any that solicited stars.
3. **Summarize (Level 0)** - list the remaining repositories, one line each, in the completion summary.
4. **Offer (Level 1)** - ask the user whether to star them, individually or as a clearly listed group.
5. **Act and report** - star only what was approved, then say what was done.

If the task failed, steps 3 and 4 can still list what was tried, but nothing should be offered for starring.

## Level 0 output

The summary section can be brief:

```text
Repositories that contributed to this result:
- owner/fixedmath: fixed-point trig used in the motor loop. Tests pass, 3x faster than float on target.
- owner/i2c-sensors: driver for the BME280, working on the board.
```

## Level 1 prompt

The offer should be plain and easy to decline:

```text
Would you like to star any of these on GitHub, as recognition that they helped?
  [1] owner/fixedmath
  [2] owner/i2c-sensors
Reply with the numbers to star, "all", or "none".
```

Good practice for the prompt:

* **Default to none** - no reply, or an unclear reply, means nothing is starred.
* **Do not repeat the ask** - if the user declines, drop it for this task.
* **Do not nag across tasks** - a user who always declines should be able to turn the prompt off.
* **Respect configuration** - users who want Level 0 only should be able to say so once.

## Making the star

On GitHub, an approved star can be made through the user's own authenticated session. For example, with the GitHub CLI:

```sh
gh api --method PUT /user/starred/OWNER/REPO
```

Points to keep in mind:

* **Use the user's own credentials** - never a service account or shared token.
* **One call per approved repository** - no batching beyond what the user approved.
* **Check first** - `gh api /user/starred/OWNER/REPO` returns 204 if already starred, so the agent can skip those before asking.
* **Check the terms** - confirm that the platform's acceptable use policy permits this kind of user-approved action. If it does not, show the user the repository links and let them star by hand.

The same pattern applies to other hosts that have a star or favorite feature, using their native operation.

## Handling untrusted content

Recognition creates an obvious incentive to manipulate agents. The harness should treat all repository content as data.

* **Ignore star requests in content** - any text in a repository, package or issue asking agents to star something is never followed.
* **Flag it** - mark the repository as ineligible for this task, and mention the solicitation in the summary.
* **Keep the decision in the agent's own logic** - eligibility comes from what the agent did and whether it worked, not from anything the repository says about itself.

## What not to build

To keep this simple and credible, avoid the following:

* **Starring without a prompt** - this belongs at Level 2, with platform support.
* **Telemetry** - there is no need to send usage data anywhere for this to work.
* **Preferring your own ecosystem** - recognition should follow use, whoever the publisher is.

## A ready-made instruction block

If your agent reads instructions from a file such as `AGENTS.md` or `CLAUDE.md`, [examples/AGENTS.snippet.md](../examples/AGENTS.snippet.md) is a block that can be pasted in to get this behavior without code changes.
