---
title: From JVM engineer to engineering manager
description: How to keep technical judgment useful as a manager without steering a team toward your own answer.
hide:
  - navigation
  - toc
---

# From JVM engineer to engineering manager { .jiva-essay }

*Leadership · Azeem Jiva*

There’s a trap in managing a team that works on something you know well. You spot a familiar problem, offer a solution and discover that everyone else has stopped looking.

I worked on the HotSpot compiler before moving into engineering management. I still enjoy the technical argument. The harder question is when to join it.

## A release review

Consider a hypothetical compiler change. A long-running service handles 6% more requests per second with the change enabled. A command-line tool takes 80 milliseconds longer to start. The release branch closes on Friday.

I can make a plausible case for shipping it. I can also make a plausible case for reverting it. If I open the meeting with either case, the discussion can quickly turn into a test of whether people are prepared to disagree with their manager.

Here’s how I’d run the review.

## Ask for two recommendations before offering one

I’d ask the engineer who made the change to write down the strongest reason to hold it. Then I’d ask the engineer who found the regression to describe the workload that stands to gain the most.

That gives both people permission to challenge their original position. It also exposes what the benchmark summary leaves out. A team running an always-on service may care deeply about saving a few percent of CPU. A developer launching a tool hundreds of times a day has a different problem.

With a team spread across time zones, I’d leave the note open long enough for someone who missed the meeting to contribute evidence. That only works if the decision is genuinely still open.

## Put the cost of being wrong in writing

Before Friday, I’d want a short decision record that answers four questions.

- Which users get the benefit, and which users pay for it?
- Does the startup regression breach a commitment we’ve already made?
- Can we turn the change off without waiting for another release?
- Who makes the call, and what evidence would cause us to revisit it?

If the team owns a general-purpose runtime, the startup cost breaches an agreed budget and there’s no safe way to disable the change, I’d hold it. If we control the service, can stage the rollout and can revert it quickly, I’d try it on a small slice of traffic.

The same measurements support both decisions. The difference is who carries the risk.

## Leave room to change your mind

Sometimes the most useful thing I can say as a manager is, “I have a preference, but I want to hear what would make it a bad idea.”

Then I have to do something with the answer. If someone shows that my preferred option would hurt a group of users I hadn’t considered, I should say what I missed and change the decision. That’s the part of psychological safety a team can actually see.

[All writing](index.md){ .jiva-return }
