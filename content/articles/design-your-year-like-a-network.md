---
title: "Design Your Year Like a Network, Not a Resolution"
date: 2026-12-16T14:00:00+00:00
draft: true
description: "A network engineer's design review of a New Year's resolution: find the single point of failure, add a failover with an if-then plan, check it weekly, and degrade instead of dying. With what the research says."
tags: ["redundancy", "vrrp", "goals", "if-then-plans", "learning-in-public"]
categories: ["Learning in Public"]
slug: "design-your-year-like-a-network"
image: "/images/e003/still-01.png"
---

*Scenario, not a real event:* picture an engineer on January the first. One resolution: run every morning at six.

Week three, the schedule changes. Night shifts. The 6 a.m. slot is gone, and because that slot was the whole plan, the whole plan goes down with it.

Nothing was wrong with the goal. The design had one path. In networking, we have a name for that.

{{< youtube VIDEO_ID >}}

![One plan, one link, one router at 6:00 AM: a single point of failure](/images/e003/still-01.png)

This article designs a year the way engineers design a network that can't go down: find the single point of failure, add a failover, monitor it, and when something breaks, degrade instead of dying. Keep one question in mind: backup plans have been studied a lot, and there's one condition for when they help.

## What is a single point of failure?

Every computer on a small network sends its internet traffic through one router: the default gateway. It's simple. It works. Until that router stops.

The standard for this exact setup, RFC 9568 (section 1.3), says it plainly: a fixed default gateway "creates a single point of failure." One box breaks, and everything behind it is cut off, even though every computer is fine.

*Opinion, as an engineer:* most resolutions are built the same way. One goal. One method. One time slot. Nothing wrong with any of them, but nothing behind them either.

So before asking whether you're disciplined enough, ask a design question: **if this one thing breaks, what still works?**

## What does the research actually say?

Resolutions don't simply fail. The research is more interesting than that.

![Resolvers 46% vs non-resolvers 4% at six months](/images/e003/still-02.png)

- **Norcross, Mrykalo & Blagys (2002)** followed people who made a resolution and people who only wanted to change. At six months, 46% of the resolvers said they had kept going, against 4% of the others. It's self-reported, and the groups weren't randomized, so it doesn't prove the resolution caused the difference. But the people who made a clear resolution did far better.
- **Oscarsson et al. (2020, PLOS ONE)** followed 1,066 people through a year of resolutions. Goals worded as something to *start* did better than goals worded as something to *stop*: 58.9% of people with approach goals rated themselves successful, against 47.1% for avoidance goals. That's what researchers observed, not a controlled test, but it's a cheap change to make.
- In the same study, at one year, 55% of the people who answered still considered themselves successful.
- People were also split into three groups at random, with different amounts of support. The group with *some* support did better than both of the others.

So resolutions aren't hopeless. They're fragile. That's a design problem, and design problems have design answers.

## What's a failover for a goal?

Back to the network. Engineers remove the single point of failure by adding a second router and giving both routers one shared address. The computers keep using that one address; they don't need to know which router is behind it. The protocol is VRRP (RFC 9568).

![The active router fails; the backup with the highest priority takes over](/images/e003/still-03.png)

When the active router stops, the backup with the highest priority takes over and traffic keeps flowing. The key detail: the decision was made in advance. Nobody has to wake up and think.

People have a version of this. Psychologists call it an **if-then plan**: *if this happens, then I'll do that.* You decide the backup before you need it.

- A review of 94 studies with more than 8,000 people (**Gollwitzer & Sheeran, 2006**) found that if-then plans helped people reach their goals.
- **The condition:** research by the same team (Sheeran, Webb & Gollwitzer, 2005, as cited in Parks-Stamm & Gollwitzer, 2009) found the plans helped when the goal itself was strong. When people didn't really want the goal, the plan didn't help. A failover can't save a network nobody needs.

*My suggestion:* give every goal a backup in that form, and make the backup small. *If it's a night-shift week, then ten minutes after waking up.* A minimum version you can do on your worst week. A backup doesn't need to be as big as the main path, or perfect. It needs to keep traffic moving until the main path is back.

## Is your backup really a backup?

There's a trap in adding a backup, and engineers fall into it too.

![Two routers on one power strip: shared weakness](/images/e003/still-04.png)

*Scenario, not a real event:* two routers, an active one and a backup, plugged into the same power strip. On paper, that's redundancy. Then the power strip fails, and both go down at the same time. The backup shared the main router's weakness.

A real backup path doesn't share the thing most likely to break. Different power. Different cable route. Different failure.

*Opinion:* goals have the same trap. If plan A is running at six and plan B is the gym at six, you don't have two paths. You have two copies of the same path, and one schedule change takes out both.

So when you choose a backup, ask what broke the first one. Time? Place? Energy? Then pick a backup that doesn't depend on it.

## How do you know it's failing?

A backup only helps if you notice the failure.

![A link drifting toward broken, caught early](/images/e003/still-05.png)

Google's book on running reliable systems says monitoring is there to "tell us when it's broken, or perhaps to tell us what's about to break." The second part is the useful one: you want the warning before the outage.

For a goal, monitoring doesn't need an app. Five minutes, once a week:

1. Did it happen?
2. What broke it?
3. What changes next week?

You'll catch the slow drift, the week that becomes three weeks, while it's still small.

## What if you miss a day?

Reliable systems are built to degrade gracefully (Google SRE book, "Addressing Cascading Failures"). Under too much load, they do less work instead of no work. The page loads without the extras. It doesn't go blank.

*Opinion:* treat your goals the same way. A missed day is a degraded link, not an outage. The failure mode to avoid isn't the bad day. It's deciding that one bad day means the whole thing is down.

## What does the redesigned year look like?

*Back to the scenario.* The same engineer rebuilds the plan:

1. **The goal, reworded as something to do:** run three times a week. Not "stop being lazy".
2. **Two paths:** mornings when the schedule allows, a lunchtime run when it doesn't.
3. **A failover, decided now:** if it's a night-shift week, ten minutes after waking up. Small enough to survive the worst week.
4. **Monitoring and support:** a weekly check on Sunday, and some outside support, a friend or a group, because in that study the group with some support did best.

![Week three again: the morning path goes red, the backup takes over](/images/e003/still-06.png)

Week three. The night shifts come back. This time, the plan doesn't go down. It fails over.

## Three lessons

**1. Find the single point.** Before you commit to a goal, find its single point of failure: one time slot, one place, one tool. Ask what happens when it breaks.

**2. Decide the failover now.** Decide the backup in advance, as an if-then plan, and make it small. The router doesn't think during a failure. Neither should you.

**3. Monitor, then degrade.** Check weekly and catch the drift early. When something breaks anyway, do less, not nothing.

## What this teaches

When a plan breaks, we usually blame ourselves. Not enough discipline. Not enough motivation.

But engineers don't fix a fragile network by asking the router to try harder. They change the design. Your year deserves the same respect.

**Don't make a resolution. Design a network.**

What's the single point of failure in one of your plans for next year, and what would its backup be?

*Next week: a single point of failure at world scale. One file, one update, and 8.5 million Windows devices affected, by Microsoft's estimate.*

## Sources

Standard
- RFC 9568, Virtual Router Redundancy Protocol (VRRP) Version 3 (April 2024), section 1.3: <https://www.rfc-editor.org/rfc/rfc9568>

Research
- Norcross, Mrykalo & Blagys (2002), "Auld lang syne: success predictors, change processes, and self-reported outcomes of New Year's resolvers and nonresolvers", Journal of Clinical Psychology 58(4): <https://doi.org/10.1002/jclp.1151>
- Oscarsson, Carlbring, Andersson & Rozental (2020), "A large-scale experiment on New Year's resolutions", PLOS ONE: <https://pmc.ncbi.nlm.nih.gov/articles/PMC7725288>
- Gollwitzer & Sheeran (2006), "Implementation intentions and goal achievement: A meta-analysis of effects and processes", Advances in Experimental Social Psychology 38: <https://www.socmot.uni-konstanz.de/publications/implementation-intentions-and-goal-achievement-meta-analysis-effects-and-processes>
- Parks-Stamm & Gollwitzer (2009), "Goal Implementation: The benefits and costs of if-then planning" (cites Sheeran, Webb & Gollwitzer, 2005): <https://kops.uni-konstanz.de/server/api/core/bitstreams/eb48c8cf-7855-478e-90ec-1ea6d44f8252/content>

Engineering guidance
- Google, Site Reliability Engineering, "Monitoring Distributed Systems": <https://sre.google/sre-book/monitoring-distributed-systems/>
- Google, Site Reliability Engineering, "Addressing Cascading Failures": <https://sre.google/sre-book/addressing-cascading-failures/>

The engineer with the 6 a.m. run and the two routers on one power strip are illustrative scenarios, not real events. The network ideas applied to goals are opinion; the study results are the studies' own. This isn't medical or health advice. The narration in the video uses an AI voice (Google Gemini text-to-speech); the diagrams are original animations.
