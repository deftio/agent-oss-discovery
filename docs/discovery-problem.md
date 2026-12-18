# The Discovery Problem

This document explains the larger motivation for Stars for Use. Recognition for maintainers matters, but the deeper concern is that AI-mediated discovery may make it harder for new or lesser-known software to be found, even when it is better at the job.

## How discovery used to work

Software discovery has always been biased toward what is already known. Search engines, package registries and forums all reward prior visibility. A person looking at a page of results could still click on the odd one out, read a benchmark, and try something unfamiliar. Many good projects got their start that way.

Coding agents increasingly make that selection on the user's behalf. The user asks for a result, and the agent picks the dependency. Fewer people see the list of alternatives at all.

## Popularity as a proxy

Agents, like people, use popularity as a shortcut. Stars, download counts, how often a project appears in documentation and discussions, and how often it appears in training data all suggest that a project is adopted, supported and maintained.

Those are real signals. Popularity is still not proof of technical merit. It describes the past, and it says little about whether a project is the fastest, most accurate or smallest option for a particular task.

## An example

Imagine two embedded mathematics libraries:

* **Library A** - widely used, thousands of GitHub stars, appears in many online discussions.
* **Library B** - relatively unknown, but shows better execution speed, numerical accuracy and memory footprint under comparable benchmarks.

If an agent recommends Library A because it is popular, without examining the evidence for Library B, Library B does not receive the adoption signals that would help a future agent find it. The next agent sees the same picture, and makes the same choice.

This matters most when the selection criteria are empirically testable. Speed, accuracy, memory use, reliability and hardware compatibility can be measured. When they can be measured and are not, the choice is being made on reputation alone.

## The reinforcing loop

The pattern can be described as a loop:

1. **Existing popularity** - a project has visibility and adoption.
2. **Preferred discovery** - agents are more likely to find and recommend it.
3. **More adoption** - it gets used more, and gains more visible signals.
4. **Reinforcement** - those signals make future recommendation even more likely.
5. **Invisible alternatives** - lesser-known projects stay relatively unseen.

This is sometimes called algorithmic incumbency, or popularity-driven discovery bias. These are descriptive terms. They did not originate with this initiative and are not a formal scientific classification.

The diagram below shows the loop, and the two places where a corrective signal can enter. Deliberate exploration means the agent actually evaluates a lesser-known candidate on the evidence. Recognition of successful use means that when the lesser-known candidate works, a public signal records it.

```mermaid
flowchart TD
    P["Existing popularity"] --> D["Agent favors the popular option"]
    D --> U["Popular option is used"]
    U --> S["Its visible signals grow"]
    S --> P

    D -. "deliberate exploration" .-> E["Agent tests a lesser-known option"]
    E --> W{"Better for this task?"}
    W -- "yes" --> L["Lesser-known option is used"]
    W -- "no" --> U
    L --> R["User-approved star for successful use"]
    R --> V["Signal tied to real use"]
    V -. "more likely to be found next time" .-> D

    classDef loop fill:#f4f4f4,stroke:#888,color:#222
    classDef fix fill:#e8f3ea,stroke:#3a7d44,color:#14361b
    class P,D,U,S loop
    class E,W,L,R,V fix
```

The grey path is the default loop. The green path is where exploration and recognition can push back.

## Exploration and exploitation

The underlying problem has a well-known shape. A system that always picks the best-known option is exploiting what it already believes. A system that sometimes tries less-known options is exploring, and accepts some short-term cost to learn whether something better exists.

A system that only exploits gets stuck. Whatever it believed first becomes self-confirming, because it never gathers the evidence that would change its mind. A system that only explores is wasteful and unreliable. Good systems do some of both, and explore more where the cost of trying is low and the evidence is cheap to collect.

For coding agents, a few observations follow:

* **Exploration is often cheap** - when the criteria are testable, an agent can benchmark two candidates in the time it takes to read about them.
* **Exploration needs a memory** - if a lesser-known project wins and nothing records it, the next agent starts from the same prior. Recognition is one way to write the result down in public.
* **Recognition alone is not exploration** - a star only reaches a project that was tried. If agents never try lesser-known options, nothing here helps them.

## What stars can and cannot do

Starring is a modest intervention, and it is worth being clear about its limits:

* **It can** - give a lesser-known project a public signal tied to demonstrated use, and give maintainers some sign that their work helped.
* **It cannot** - make agents explore, correct how models weigh popularity, or substitute for honest benchmarks and good documentation.
* **It could backfire** - if stars are granted carelessly or manufactured, they add noise to the very signal this is trying to improve. That is why the [safeguards](safeguards.md) matter.

Agent builders who want to address the problem more directly might also consider prompting agents to evaluate at least one alternative on measurable criteria when the choice matters, and to say in their summary why a dependency was chosen. Those are outside the scope of this proposal, but they point the same direction.
