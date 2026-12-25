---
layout: post
title: "Building in private, shipping in public: open source workflows in the age of AI"
date: 2026-12-24 23:00:00 +0000
author: Bob Summerwill
featured_image: /assets/building-in-private-shipping-in-public/containers-barcelona.jpg
excerpt: "Some observations, based on my experience, on how I think AI-driven security and supply chain risks may force open source and blockchain projects to rethink how they build and ship software."
---

<style>
.post .featured-image { display: none; }
.post-figure { margin: 0 0 2em; }
.post-figure img { width: 100%; height: auto; border: 1px solid #eee; border-radius: 4px; display: block; }
.post-figure figcaption { font-size: 1.3rem; line-height: 1.5; color: #666; margin-top: 0.5em; }
</style>

<figure class="post-figure">
  <a href="/assets/building-in-private-shipping-in-public/containers-barcelona.jpg" target="_blank" rel="noopener"><img src="/assets/building-in-private-shipping-in-public/containers-barcelona.jpg" alt="Stacks of shipping containers at the Port of Barcelona"></a>
  <figcaption>Stacks of shipping containers at the Port of Barcelona. Photo via <a href="https://www.rawpixel.com/image/3305642/free-photo-image-shipping-cargo-transportation-containers" target="_blank" rel="noopener">Rawpixel</a> (<a href="https://creativecommons.org/publicdomain/zero/1.0/" target="_blank" rel="noopener">CC0 1.0</a>).</figcaption>
</figure>

I have been thinking a lot about the future of open source workflows, and especially what I think may become necessary for blockchain projects as AI changes the security math. These are not intended as absolute truths, just observations about what I think is happening based on my experience.

A lot of the habits open source communities have relied on for decades assume that obscurity, friction, and slow human review buy you time. I do not think those assumptions hold anymore.

## Public changes are immediate disclosure

With AI-assisted reverse engineering, I think having any source change in public (even an unmerged pull request) or any binary in public (even without matching source code) is now effectively equivalent to publishing a fully commented commit. In my view, anything that touches a vulnerability can no longer be allowed out into the world early, because it hands the entire issue to potential attackers.

## Secret rollouts and the reversal of trust minimization

If a vulnerability requires sufficient block producers to run new binaries to keep the network safe, I think that deployment has to happen completely secretly before any source or binaries are released publicly. That probably looks a lot like "run these binaries and trust me bro", although if handing out binaries is already equivalent to handing over fully documented source commits, giving trusted operators source may not be any worse. Either way, to me this looks like a complete reversal of trust minimization. You end up relying on personal, high-trust relationships.

<figure class="post-figure">
  <a href="/assets/building-in-private-shipping-in-public/padlocks-door.jpg" target="_blank" rel="noopener"><img src="/assets/building-in-private-shipping-in-public/padlocks-door.jpg" alt="Metallic padlocks on an old wooden door frame" loading="lazy"></a>
  <figcaption>Padlocks on an old door frame. Photo by <a href="https://www.flickr.com/photos/10361931@N06/4268291295" target="_blank" rel="noopener">Horia Varlan</a> (<a href="https://creativecommons.org/licenses/by/2.0/" target="_blank" rel="noopener">CC BY 2.0</a>).</figcaption>
</figure>

The same problem shows up for vulnerabilities that affect wallets and other hosted infrastructure providers. I think you end up needing the same secret rollout flow, except reaching sufficient block producers is not enough. Potentially every affected provider has to apply the fix quietly before anything goes public.

Worst of all are vulnerabilities that affect every node runner. I do not see a way to coordinate that secretly. The only option I can see is to publish source and binaries together and push an urgent "fix this right now" release.

## Constant releases, like mobile apps

At least in the short term, I think attackers have a huge advantage because of years of unresolved human slop sitting in production codebases. Across all of these categories, projects will likely need to ship rafts of releases very frequently. The workflow starts to look much more like mobile apps and operating systems, with constant updates, some of which are effectively "update now or you cannot run the app." Again, that feels like a major shift away from traditional trust minimization.

## Turning off public PRs and issue trackers

I think supply chain attack risk is getting severe enough that pull requests may need to be turned off entirely. External bug reports are still useful and can include example code, but I suspect many teams will stop merging external code directly. You cannot be sure it meets the standards you hold yourself to. Automated review flows can help, sure, but I think it is safer to rewrite the fix internally from the description and example code.

For similar reasons, it may be best not to run a public issue tracker either. You cannot control when someone drops details of a live vulnerability into a public ticket. Better, I think, to let people submit reports privately and de-duplicate internally.

## Shrinking external dependencies

I also think we need to drastically minimize external dependencies to cut down supply chain exposure. In my view, only the largest and most complex projects should remain as packages we consume, and those must all be open source. I think the days of [npm](https://www.npmjs.com/) sprawl are numbered. For smaller pieces of functionality, agents can write most of the code directly, or teams can slurp just the narrow subset of a package they actually need into their own monorepo. It is similar in spirit to unikernels, only finer grained, down to specific codepaths.

<figure class="post-figure">
  <a href="/assets/building-in-private-shipping-in-public/cargo-ship-hamburg.jpg" target="_blank" rel="noopener"><img src="/assets/building-in-private-shipping-in-public/cargo-ship-hamburg.jpg" alt="Container ship moored at Eurogate Container Terminal in Hamburg" loading="lazy"></a>
  <figcaption>Container ship at Eurogate Container Terminal, Hamburg. Photo by <a href="https://commons.wikimedia.org/wiki/File:Cargo_ship_Primero_-_ENI_02327462_-_moored_at_Eurogate_Container_Terminal_Hamburg-9463.jpg" target="_blank" rel="noopener">Raimond Spekking</a> (<a href="https://creativecommons.org/licenses/by-sa/4.0/" target="_blank" rel="noopener">CC BY-SA 4.0</a>).</figcaption>
</figure>

## Working privately and shipping on an Android Open Source Project (AOSP) release model

Another security practice I think we are heading toward is only doing releases after extensive security, performance, and correctness testing. That probably means not making day-to-day commits available publicly, because you cannot know ahead of time whether a given change exposes a vulnerability. Until you know, you do not want any of it out in the open, and you may want to squash history before publishing.

In practice, I think that points toward an [Android Open Source Project (AOSP)](https://source.android.com/)-style release model: develop privately, test thoroughly, and publish commits with comments (sanitized if needed) at release points rather than working in public. Teams might not even use private [GitHub](https://github.com/) repos or forks for active development, instead working on a self-hosted [Gitea](https://about.gitea.com/) instance (or similar), cutting private releases directly from there when required, and only flushing to [GitHub](https://github.com/) at public release points.

## Where this leaves us

None of this is the open source world I grew up with, and a lot of it feels uncomfortable if you care about decentralization and trust minimization. Developing in public was how open source projects built trust in the first place. Still, I think our workflows will have to match the threat model we actually face. For high-stakes projects, staying open source in the age of AI may mean keeping the published code open while doing far more of the development, dependency management, and security response behind closed doors.

Merry Christmas, and best wishes for the year ahead.
