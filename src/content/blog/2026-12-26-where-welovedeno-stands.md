---
title: 'Where welovedeno stands'
description: 'Node compatibility is frozen as a policy, we are watching Dodo, and we invite discussion on a community Deno successor.'
pubDate: 'Dec 26 2026'
---

Deno the company has joined Cloudflare. The runtime remains MIT-licensed, with bug-fix and 
security releases promised for a limited time. After that, continued development depends on
whoever is willing to maintain it.

welovedeno started as a place to evaluate that transition in public. After looking at the
early forks, we can now state a clearer position.

## What we want

We want a long-lived JavaScript and TypeScript runtime in Deno's original spirit:

- web standards first
- native TypeScript
- secure defaults and explicit permissions
- the single-binary tools people already use: `fmt`, `lint`, `test`, `compile`
- community maintenance, not a venture-backed product cycle

We do **not** want a successor whose main job is catching Node.

## Node compatibility is frozen

Deno 2 added Node and npm compatibility to win adoption. That work is large, ongoing, and aimed at an ecosystem Node already owns. We think a Deno successor that keeps chasing Node will spend its scarce volunteer time on the wrong problem.

For any runtime work welovedeno takes on, **Node and npm compatibility are frozen**:

- existing Node/npm behavior may remain for now, so current Deno programs are not broken on purpose
- we will not add Node features or spend effort on closer Node compatibility
- we will not treat the Node test suite as the measure of success
- we will consider Node-layer changes only for security issues, or when a Node bug breaks the rest of the runtime

Freezing is deliberate. Removing `npm:` and `node:*` is a later engineering decision. The policy comes first: Node is not the roadmap.

## Dodo

[Dodo](https://github.com/are-we-dodo-yet/dodo) is the main community fork we have been watching. It is open source, volunteer-run, and not VC-backed. That part matches what we want.

Its maintainers have also said the community agreed to **full continuity with Deno, including Node support**. They are open to making Node a feature that can be turned off, and they note that Node is deeply enmeshed in the tree.

We respect that choice. It is a coherent goal: keep Deno working as Deno. It is not our goal. We will keep watching Dodo, and we may still learn from its work. We will not treat "preserve Node" as the default future of this project.

Other efforts, including [Ende](https://ende.sh/), have already chosen a sharper break from Node. Governance and community matter as much as that technical choice. We are not asking anyone to pick a winner today.

## What we are not announcing

There is **no welovedeno runtime release** yet. There is no installer, and there is no promise of a drop-in Deno replacement.

What exists today is this site, a public discussion, and a policy. If a maintained community runtime follows, it will come after people have had a chance to argue with this position.

## What we invite

Please reply in [GitHub Discussions](https://github.com/welovedeno/welovedeno.github.io/discussions) if you care about any of these questions:

1. Should a Deno successor freeze Node, remove it, or keep full compatibility?
2. Would you use a runtime that stays close to Deno's core, but does not chase Node?
3. Would you help maintain such a project: code, tests, docs, releases, or triage?
4. What would you need before trusting a community fork with real programs?

If you already maintain or contribute to Dodo, Ende, or another fork, you are welcome here. The useful outcome is a runtime people can rely on, under governance that can outlive any one company.
