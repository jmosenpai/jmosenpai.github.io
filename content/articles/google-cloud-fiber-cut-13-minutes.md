---
title: "13 Minutes: How One Maintenance Job Took Down Part of Google Cloud"
date: 2026-12-23T14:00:00+00:00
draft: false
description: "Google's routers were redundant, in separate rooms. On 1 September 2026, one maintenance job still unplugged every fiber path across the affected ones in 13 minutes. What happened, from Google's own report, and what it teaches about redundancy."
tags: ["google-cloud", "outage", "redundancy", "change-management", "data-center"]
categories: ["Networking"]
slug: "google-cloud-fiber-cut-13-minutes"
image: "/images/v2-e003/thumb-A.jpg"
---

On Tuesday 1 September 2026, at 07:41 Pacific time, traffic started to disappear in part of a Google Cloud region in Iowa, us-central1. Virtual machines couldn't reach anything outside their zone. At the worst point, the drop rate in the affected area hit 100%.

The cause, according to Google, was a scheduled maintenance job. In 13 minutes, it unplugged every fiber path across the affected routers.

Google builds redundancy everywhere: spare routers, in separate rooms. So how does one job take them all down? Everything below comes from Google's own incident report and its later addendum.

{{< youtube id="-7-C8eAYg9c" title="13 Minutes: How One Maintenance Job Took Down Part of Google Cloud (video)" loading="lazy" >}}

## The design was a good one

Inside a data centre, servers connect to a network fabric. Google's report says the routers in that fabric are redundant, and they sit in separate rooms in the same building.

The idea is simple. If one router fails, the other carries the traffic. One broken device or one broken cable, and the customers notice nothing.

![One router fails in room 1; the router in room 2 keeps the servers connected](/images/v2-e003/still-01.png)

Notice the word *one*. Redundancy is built for one failure at a time. That word is the whole story.

## What was the job?

A capacity upgrade on the data centre routers. The work was to swap the optical transceivers: the small modules where a fiber plugs in, turning light into electrical signals and back. The new modules support higher-density connections, so more capacity in the same space. A routine upgrade.

![A router's front panel with transceiver slots, and the new higher-density module](/images/v2-e003/still-02.png)

But Google's report says the new transceiver wasn't compatible with the ones still in place in the fabric. So every time one was swapped, that fiber lost its connection.

On its own, that's survivable. One link goes down, and the redundancy takes over, exactly as designed.

## Thirteen minutes

The upgrade was organised by hand. Because of what Google calls a procedural error, the full list of replacements, across all the routers, was handed to the technician without instructions to do the work one router at a time. The report adds that the workflow didn't include the human and software checks that were expected.

So the work went through the list. Each swap cut a fiber. Within 13 minutes, every fiber path across the affected devices was unplugged.

![Thirteen minutes later: every router in both rooms cut off, redundancy none](/images/v2-e003/still-03.png)

Two more safeguards didn't catch it:

- **A safety rule.** If you unplug a fiber and there's still light on it, that link was live: stop. Google says that rule wasn't followed.
- **The alarms.** In Google's words, "The speed and nature of the error prevented warnings of incorrect action from reaching the engineer before connectivity was lost."

The design could survive one router failing. The procedure touched all of them. The redundancy was in the hardware, not in the plan.

*My opinion:* this isn't a story about one careless person. Look at what was missing: an order of steps, two checks, and an alarm fast enough. Google's own report points at the process, not the person. So do I.

## How do you get a zone back?

Google says the problem was detected almost immediately, by automatic loss monitoring and probes, which pulled in the network engineers and the incident teams.

![Timeline: start 07:41, traffic diverted 07:45 and 08:00, most connections back 08:50, diversions removed 09:19, full recovery 11:52](/images/v2-e003/still-04.png)

| Time (Pacific) | What happened |
|---|---|
| 07:41 | Traffic starts to disappear |
| 07:45 and 08:00 | Traffic diverted around the affected area |
| 08:50 | Technicians on site have put the original transceivers back; most connections restored |
| 09:19 | Traffic diversions removed |
| 11:52 | Full recovery |

The cables were back by 08:50, and the incident still had three hours to run. When services like Cloud Run and App Engine restarted, they all came back at the same time and overloaded what they depended on. Engineers call that a *thundering herd*. It kept some symptoms going until extra capacity was added.

Full recovery took 4 hours and 11 minutes from the start, about three hours after most of the cables were back in.

## Why some customers barely noticed

Google's report and its addendum list a long line of affected products: virtual machines, Kubernetes, databases, analytics, networking.

But the report also says deployments that used redundancy across other zones in the region were largely able to bypass the failure.

![Your provider's redundancy broke a zone; your own redundancy rode it out](/images/v2-e003/still-05.png)

That's the other half of the lesson. Google's procedure broke a zone. Customers with their own redundancy, in other zones, mostly rode it out. Your provider's redundancy and your own are two different things.

## Not the first maintenance incident

- **July 2025, us-east1:** a planned hardware replacement went wrong. Google says the active network switch was disconnected instead of the redundant unit that was scheduled for removal.
- **August 2026, us-west1:** scheduled fiber maintenance cut network capacity between data centres, and the automated rerouting failed to move the traffic.
- **1 September 2026, us-central1:** twelve days later, the upgrade in Iowa.

Three different mistakes, not the same error three times. But all three started with planned maintenance, within fourteen months.

*My opinion:* maintenance is one of the riskiest things you do to a redundant system. During the work, you're deliberately running on less redundancy than normal. That's when one more mistake hurts most.

## What Google is changing

Four things, from the report:

![Google's four fixes: training, automatic sequencing, a work-stop alert, automatic zone drain](/images/v2-e003/still-06.png)

1. **Training**, in the region and globally, including the mandatory check for light on every unplugged fiber.
2. **Automatic sequencing.** These upgrades move to a system that sequences the work, so one router at a time is enforced by software, not left to a list.
3. **A work-stop alert** when a live fiber is disconnected.
4. **Automatic zone drain:** regional traffic moved away from a faulty zone automatically. This time that took about 19 minutes; Google's target is about 5.

The report doesn't give completion dates for these.

## Three lessons

1. **Redundant hardware is not a redundant procedure.** Don't only ask whether you have two copies. Ask what your change plan does to both of them. If one plan can touch every copy, you have a single point of failure. It's just made of paper.
2. **Put the safety rule in the system, not only in a document.** One at a time, checks, alarms: Google's fixes all move in that direction.
3. **If you run on someone else's cloud, have your own redundancy.** The customers who spread across zones mostly rode this one out.

Google's routers were built to survive the loss of any one of them. That morning, the network didn't lose one. A single procedure reached all of them, in 13 minutes.

**Redundancy has to include the plan.**

What's the one procedure that could touch every copy of something you rely on?

## Sources

- Google Cloud incident report, us-central1, 1 September 2026 (report 10 September, addendum 29 September): <https://status.cloud.google.com/incidents/J5ia5t9p3g9Q5Wi7r8Ev>
- Google Cloud incident report, us-west1, 20 August 2026: <https://status.cloud.google.com/incidents/utF3FMFdQfwBzJcGG6vf>
- Google Cloud incident report, us-east1, 18 July 2025: <https://status.cloud.google.com/incidents/8cY8jdUpEGGbsSMSQk7J>
- Google Cloud, regions and zones: <https://docs.cloud.google.com/compute/docs/regions-zones>

Times are US Pacific, as Google reports them. Drawings of the data centre are reconstructions, not photos or plans of the real site. Not affiliated with Google; Google Cloud is a trademark of Google LLC. The narration in the video uses an AI voice (Google Gemini text-to-speech); the diagrams are original animations.
