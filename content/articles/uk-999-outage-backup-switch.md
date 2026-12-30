---
title: "The UK's 999 Outage: How Switching to the Backup Made It Worse"
date: 2026-12-30T14:00:00+00:00
draft: false
type: "INCIDENT"
description: "On 25 June 2023 the UK's 999 service was disrupted for about 10.5 hours. The worst hour came during the recovery. What happened, from the reports by BT, the UK government and Ofcom, and why a backup is a procedure, not a box."
tags: ["999", "outage", "failover", "disaster-recovery", "incident-response"]
categories: ["Networking"]
slug: "uk-999-outage-backup-switch"
image: "/images/v2-e005/thumb-A.jpg"
---

Sunday 25 June 2023, 07:25 in the morning. For an hour, the UK's 999 emergency call service had been dropping calls. So the team running it decided to switch to the backup.

Seven minutes later, at 07:32, the switch went wrong. The main platform and the backup both showed the same two words: service unavailable.

![07:32: the main platform and the backup both show service unavailable](/images/v2-e005/still-01.png)

The disruption that day lasted about ten and a half hours, from 06:24 to 16:56. But the worst hour didn't come when the fault first hit. Ofcom, the regulator, describes "a total outage of approximately one hour", and that hour came during the recovery.

Three official reports explain how, almost minute by minute: BT's own review (June 2023), the UK government's post-incident review (March 2024) and Ofcom's decision (July 2024).

{{< youtube id="HVr0AZKYmBE" title="The UK's 999 Outage: How Switching to the Backup Made It Worse (video)" loading="lazy" >}}

![The day on one line: 06:24 to 16:56 disrupted, and the one hour of total outage just after the 07:25 decision](/images/v2-e005/still-02.png)

## How does a 999 call find help?

Whatever your phone company, a 999 call in the UK goes to BT. BT is the only provider that handles emergency calls. A BT call handler answers, finds out which emergency service you need, takes your location and your number, and passes the call to that service's control room. Calls to 112 go the same way.

Behind the handlers sits a platform with three main clusters, which Ofcom calls nodes. Each node can carry all the country's emergency calls on its own. Beside them is a separate backup system.

![Three nodes, each able to carry all 999 traffic, and a separate backup](/images/v2-e005/still-03.png)

Three nodes plus a backup. On paper, that looks very safe.

## What broke at 06:24?

At 06:24, call handlers started seeing calls cut off as they were being connected. BT first called it a complex software issue. Ofcom later traced it to one file.

The file sat on a media server and set the audio messages played during a call. By mistake, it included an invalid server. So the moment the system tried to play a message, the call was pointed at a server that wasn't valid, and it dropped.

![The messages file names an invalid server; the call reaches the play-message step and drops](/images/v2-e005/still-04.png)

All three nodes had the same file with the same error. It failed on one of them, but Ofcom says it "could have arisen on any one of the nodes".

One failing node was enough to spread the damage. Failed calls were tried again on every node, handlers' systems restarted, and handlers were logged out in every call centre. In that first phase, about 64% of call attempts failed: Ofcom counts 1,624.

## Which node was broken?

To fix it, the team needed to know which node was broken, and nothing told them. No alarm or monitoring showed which node was faulty, or how many calls were failing. BT learned about the problem from its own call handlers' reports.

With no way to see the faulty node, BT assumed all three were faulty. If all three are broken, there's only one way out: the backup. That assumption shaped everything that happened next.

![With no alarm, all three nodes assumed faulty, and the only way out is the backup](/images/v2-e005/still-05.png)

## Why did the switch fail?

At 07:25, BT decided to switch to the backup. At 07:32, the switch was carried out incorrectly and both platforms showed service unavailable. At 07:46, it was confirmed that the switch hadn't worked.

Ofcom's decision explains why. There wasn't one way to switch to the backup; there were three options. The documents for them were unclear, down to the steps themselves. The process people had practised most had never been written down, and the team on duty that morning did not usually carry it out.

![Three failover options with unclear instructions; the most practised one never written down](/images/v2-e005/still-06.png)

The government's review called it "a procedural failure by BT in activating their backup system". The backup was a system. Switching to it was a procedure, and the procedure wasn't ready.

## How did the fix make it worse?

Now the main platform was down and the backup wasn't taking calls. At about 07:45, BT brought the main platform back, on one node only.

They still didn't know which node was broken, so they picked node 1, because it was node 1. It was the faulty one, and this wasn't a documented procedure.

From 07:46 to 08:37, every call through that node failed: 3,682 calls. Most callers heard about five seconds of ringing, then silence. Others got an engaged tone.

In this second phase, Ofcom counts 92% of call attempts failing, 5,663 of them. This is the hour Ofcom calls a total outage. The recovery had become the outage.

## A backup that works isn't a backup that's ready

At 08:37, landline calls moved to the backup, and at 08:50, mobile calls. This time the switch worked, nearly ninety minutes after the decision.

On the backup, service was slower and partly manual. It couldn't pass on the caller's number automatically. Location and other details were handled by hand, and control rooms asked callers questions to work out where they were.

Ofcom found the backup didn't have the capacity or the functions for the demand that could reasonably be expected. It struggled once the traffic arrived, and 13% of call attempts still failed on it: 6,656.

![Failed call attempts by phase: 64%, 92%, then 13% on the backup](/images/v2-e005/still-07.png)

The backup also had no provision at all for Relay calls, the service deaf and speech-impaired people use to make phone calls. A limited number of Relay users were affected that day.

At 14:52, calls started moving back to the main platform. By 16:56, they were all back, about ten and a half hours after the first dropped call. The service went back onto the repaired node at 21:29.

## What did it cost, and what changed?

Across the day, Ofcom counts 13,943 failed attempts, about 23% of all attempts that day, from 12,392 different callers. The government's review counts it another way: 9,641 unique callers who couldn't get through, whom BT identified and called back. The two count different things, so they're never added together.

![Two counts from two sources: Ofcom's failed attempts and the review's unique callers, never added](/images/v2-e005/still-08.png)

There were no confirmed reports of serious harm to the public.

The fix for the root cause was rolled out across the nodes and finished on 29 August 2023. The government's review said the backup procedure failed largely because of the complexity of the process, and that it has now been simplified. It made six recommendations; the first was about BT's platform and how it activates the backup.

In July 2024, Ofcom fined BT £17.5 million. That includes a 30% reduction, because BT admitted liability and settled.

## The lesson

In my opinion, the faulty file isn't the real lesson. Files go wrong. The lesson is 07:25 that morning. The backup was there. The path to it was unclear, the most practised route wasn't written down, and the team on duty didn't usually take it.

So write the route down. Keep it simple. Practise it with the people who'll be on shift. And test it with real traffic and every service it has to carry, Relay included.

![The backup was there; the path to it becomes solid once it is written, simple, practised and tested](/images/v2-e005/still-09.png)

**A backup is a procedure, not a box.**

When did your team last practise its failover, with the people who'd actually be on shift that day?

## Sources

- Ofcom, Confirmation Decision CW/01274/06/23, issued 22 July 2024 (non-confidential version): <https://www.ofcom.org.uk/siteassets/resources/documents/about-ofcom/bulletins/enforcement-bulletin/all-cases/cw_01274/non-confidential-decision-investigation-into-bt-following-999-emergency-call-service-outage-on-25-june-2023.pdf>
- DSIT and Cabinet Office, Public Emergency Call Service disruption, Sunday 25 June 2023: post-incident review, 21 March 2024: <https://www.gov.uk/government/publications/public-emergency-call-service-disruption-sunday-25-june-2023-post-incident-review>
- BT Group, review of the 999 emergency call services disruption on Sunday 25 June 2023, 29 June 2023: <https://newsroom.bt.com/bt-group-review-999-emergency-call-services-disruption-on-sunday-25-june-2023/>

Times are UK time, as the reports give them. Phase names and times come from the government review (06:24–07:31, 07:31–08:50, 08:50–16:56); failure rates and counts come from Ofcom, whose first phase ends at 07:33. The drawings are reconstructions, not plans of BT's systems, and the three doors are a simplified picture of Ofcom's three failover options. Not affiliated with BT, Ofcom or the UK government. The narration in the video uses an AI voice (Google Gemini text-to-speech); the diagrams are original animations.
