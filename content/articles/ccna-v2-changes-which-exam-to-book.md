---
title: "The New CCNA Starts 3 February: Book v1.1 or Wait for v2.0?"
date: 2026-12-20T14:00:00+00:00
draft: false
description: "CCNA v2.0 replaces v1.1 on 3 February 2027, under the same exam code. What changed, read from Cisco's own outlines, and how to decide which exam to book."
tags: ["ccna", "ccna-v2", "troubleshooting", "network-automation", "ai"]
categories: ["Networking"]
slug: "ccna-v2-changes-which-exam-to-book"
image: "/images/v2-e002/thumb-A.jpg"
---

On 2 February 2027, the current CCNA exam stops. On 3 February, a new one starts. Both have the same exam code: 200-301.

If you're preparing for the CCNA, that leaves you a decision: book the current exam before the deadline, or study for the new one.

The short answer:

- **Already studying, and you can be ready before 2 February?** Cisco's advice is to take the current exam, v1.1.
- **Just starting?** My opinion: study for v2.0.
- **Somewhere in between?** Take a practice test under real conditions, and let the score decide.

{{< youtube id="9MlfjWra_w0" title="The New CCNA Starts 3 February: Book v1.1 or Wait for v2.0? (video)" loading="lazy" >}}

![2 February 2027 is the last day for v1.1; 3 February is the first day for v2.0, with the same exam code](/images/v2-e002/still-01.png)

The rest of this article is the reasoning: what changed between Cisco's outlines, and what that says about the job.

*One note on the comparison:* Cisco's full v1.1 outline isn't public. Every "before" line here comes from the exam's original outline, v1.0. The current exam keeps the same six domains and weights.

## What stays the same?

A lot. The exam code stays, and so do the 120 minutes. Cisco calls v2.0 "the first major CCNA blueprint change since 2019", but also says it "isn't a complete and total overhaul".

Subnetting, VLANs, trunks, EtherChannel, spanning tree, OSPF, NAT, access lists and wireless are all still there.

The shape is different. The original outline had six domains and 53 numbered objectives. The new one has five domains and 29.

![The five CCNA v2.0 domains and their weights](/images/v2-e002/still-02.png)

| CCNA v2.0 domain | Weight |
|---|---|
| Infrastructure and connectivity | 25% |
| Switching and network access | 25% |
| IP routing | 20% |
| Services and security | 20% |
| AI, and network operations and management | 10% |

Does a shorter outline mean an easier exam? *My opinion:* you can't read difficulty from a count. What you can read is the verbs.

## Why does "troubleshoot" matter now?

In the original outline, no objective started with "Troubleshoot" or "Diagnose". In v2.0, eight do.

![Objectives before and after: configure, explain and identify become troubleshoot and diagnose](/images/v2-e002/still-03.png)

| Topic | Original outline | v2.0 |
|---|---|---|
| Static routing | Configure and verify | Troubleshoot |
| DHCP | Explain the role | Troubleshoot |
| DNS | Explain the role | Diagnose issues with records |
| Interfaces and cables | Identify issues | Diagnose issues |

One objective even lists the toolkit: show commands, logs, ping, extended ping, traceroute and packet captures.

Setting something up is one skill. Finding out why it stopped working is another, and the new outline asks for the second one far more often.

*My opinion:* that's closer to the real job. Most days, nobody asks you to build a network from scratch. They ask why something that worked yesterday doesn't work today.

## Do you have to use automation now?

The original outline asked you to *recognize* the capabilities of Puppet, Chef and Ansible. The new one asks you to *use* a tool such as Ansible to execute commands.

![Recognize becomes use: the configuration management objective before and after](/images/v2-e002/still-04.png)

You can recognize a tool from its description. To use it, you need to have sent a command to a group of devices and read what came back.

The outline also asks you to describe five ways of managing a network, from logging into one device at a time to infrastructure as code.

*My opinion:* automation is no longer an advanced topic. It moved into the entry-level exam because the job moved first.

## What does the exam ask about AI?

The new AI and operations domain is 10% of the exam. Among other things, it asks you to:

- describe the role of agentic AI in network operations;
- choose the right prompt for a generative AI system, considering how sensitive the data is, the output format, the persona and the instructions.

The line I'd underline is in the exam description. You may be required to "evaluate output and recommendations from agentic AI and digital network assistants".

![The exam description, with "evaluate output and recommendations" highlighted](/images/v2-e002/still-05.png)

The word is *evaluate*. The AI makes a recommendation, and the engineer decides whether it's right.

That's also why the troubleshooting change matters. *My opinion:* you can only judge an answer if you could have found it yourself.

## Which exam should you book?

![Decision tree: ready before 2 February, just starting, or in between](/images/v2-e002/still-06.png)

**You're deep into your preparation.** If you can be ready before 2 February, book the current exam. That's Cisco's own advice, and Cisco says the skills you build carry straight into v2.0.

**You're just starting.** *My opinion:* study for v2.0 from the start. Rushing to beat a deadline is a bad reason to sit an exam.

**You're in between.** Take a practice test under real conditions. Decide on that score, not on the deadline.

Whichever one you book, spend more of your lab time breaking things and fixing them. Each time you read an output, ask three questions:

1. What do I see?
2. What does it prove?
3. What do I check next?

Try it on a ping that returns `Success rate is 0 percent (0/5)`. You see five probes and no replies. That proves no reply came back; it doesn't prove the other device is down. So next you check your own interface, then the route, then the path back.

## What does the outline say about the job?

An exam outline works like a change log: it tells you what the people who wrote it think matters now. This one says a junior network engineer is expected to:

- find what's broken;
- automate the work that repeats;
- check what the machine suggests before trusting it.

*My opinion:* none of that replaces the fundamentals. You still need to know what a subnet is to see that the AI's subnet is wrong.

**Cisco didn't add AI to the CCNA to replace the engineer. It added it so you can check it.** That's my reading of the outline, not Cisco's wording.

To practise now, start with [what happens when you type google.com](/articles/what-happens-when-you-type-google-com/). DNS and NAT are both in it, and both are on the new outline.

Which one are you booking, and what's deciding it for you?

## Sources

Cisco
- Cisco Learning blog, "Stay on Track: Get Certified Before the CCNA Refresh" (1 July 2026): <https://blogs.cisco.com/learning/stay-on-track-get-certified-before-the-ccna-refresh>
- Cisco Learning blog, CCNA and CCIE updates (20 May 2026): <https://blogs.cisco.com/learning/ai-updates-ccna-ccie-automation>
- 200-301 CCNA v2.0 exam topics: <https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf>
- 200-301 CCNA v1.0 exam topics: <https://learningcontent.cisco.com/documents/200-301-CCNA-v1.0.pdf>
- Cisco Learning Network, current exam topics: <https://learningnetwork.cisco.com/s/ccna-exam-topics>

Not affiliated with or sponsored by Cisco. Cisco and CCNA are trademarks of Cisco; short excerpts of the exam topics are shown for commentary. The narration in the video uses an AI voice (Google Gemini text-to-speech); the diagrams are original animations.
