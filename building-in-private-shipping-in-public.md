---
layout: page
title: "Building in private, shipping in public: open source workflows in the age of AI"
permalink: /building-in-private-shipping-in-public/
excerpt: "Some thoughts on how AI-driven security and supply chain risks will force open source and blockchain projects like Rootstock to rethink how they build and ship software."
sitemap: false
---

I have been thinking a lot about the future of open source workflows, and especially what will be necessary for blockchain projects like [Rootstock](https://rootstock.io/) as AI changes the security math.

A lot of the habits open source communities have relied on for decades assume that obscurity, friction, and slow human review buy you time. I do not think those assumptions hold anymore.

## Public changes are immediate disclosure

AI-assisted reverse engineering means that having any source change in public (even an unmerged pull request) or any binary in public (even without matching source code) is now equivalent to publishing a fully commented commit. Anything that touches a vulnerability cannot be allowed out into the world early, because it immediately hands the entire issue to potential attackers.

## Secret rollouts and the reversal of trust minimization

If a vulnerability requires more than 51% of miners to run new binaries to keep the network safe, that deployment has to happen completely secretly before any source or binaries are released publicly. That probably looks a lot like "run these binaries and trust me bro", although if handing out binaries is already equivalent to handing over fully documented source commits, giving trusted operators source may not be any worse. Either way, this is a complete reversal of trust minimization. You end up relying on personal, high-trust relationships.

The same problem shows up for vulnerabilities that affect wallets and other hosted infrastructure providers. You need the same secret rollout flow, except 51% is not enough. Potentially every affected provider has to apply the fix quietly before anything goes public.

Worst of all are vulnerabilities that affect every node runner. There is no way to coordinate that secretly. The only option is to publish source and binaries together and push an urgent "fix this right now" release.

## Constant releases, like mobile apps

At least in the short term, attackers have a huge advantage because of years of unresolved human slop sitting in production codebases. Across all of these categories, projects will likely need to ship rafts of releases very frequently. The workflow starts to look much more like mobile apps and operating systems, with constant updates, some of which are effectively "update now or you cannot run the app." Again, that is a major shift away from traditional trust minimization.

## Turning off public PRs and issue trackers

Supply chain attack risk is now severe enough that pull requests may need to be turned off entirely. External bug reports are still useful and can include example code, but we should never merge external code directly. We cannot be sure it meets the standards we hold ourselves to. Automated review flows can help, sure, but it is safer to rewrite the fix ourselves from the description and example code.

For similar reasons, it may be best not to run a public issue tracker either. You cannot control when someone drops details of a live vulnerability into a public ticket. Better to let people submit reports privately and de-duplicate internally.

## Shrinking external dependencies

We also need to drastically minimize external dependencies to cut down supply chain exposure. Only the largest and most complex projects should remain as packages we consume, and those must all be open source. No more [npm](https://www.npmjs.com/) sprawl. For smaller pieces of functionality, agents can write most of the code directly, or we can slurp just the narrow subset of a package we actually need into our own monorepo. It is similar in spirit to unikernels, only finer grained, down to specific codepaths.

## Working privately and shipping on an Android release model

Another security requirement is that we only do releases after extensive security, performance, and correctness testing. That probably means not making day-to-day commits available publicly, because we cannot know ahead of time whether a given change exposes a vulnerability. Until we know, we do not want any of it out in the open, and we may want to squash history before publishing.

In practice, that points toward an [Android](https://source.android.com/)-style release model: develop privately, test thoroughly, and publish commits with comments (sanitized if needed) at release points rather than working in public. We might not even use private [GitHub](https://github.com/) repos or forks for active development, instead working on our own self-hosted [Gitea](https://about.gitea.com/) instance (or similar), cutting private releases directly from there when required, and only flushing to [GitHub](https://github.com/) at public release points.

## Where this leaves us

None of this is the open source world I grew up with, and a lot of it feels uncomfortable if you care about decentralization and trust minimization. Developing in public was how open source projects built trust in the first place. Still, workflows have to match the threat model we actually face. For high-stakes projects like [Rootstock](https://rootstock.io/), staying open source in the age of AI probably means keeping the published code open while doing far more of the development, dependency management, and security response behind closed doors.
