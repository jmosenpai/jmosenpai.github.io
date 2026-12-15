---
title: "Facebook Outage 2021 Explained: How One Command Took It Off the Internet"
date: 2026-12-02T14:00:00+00:00
draft: false
description: "How a maintenance command, a bug in a safety tool and a DNS health rule took Facebook, Instagram and WhatsApp offline for about six hours on October 4, 2021."
tags: ["outages", "bgp", "dns", "incident-lessons"]
categories: ["Internet Disasters"]
slug: "facebook-outage-2021-explained"
image: "/images/e001/still-01.png"
---

On October 4, 2021, Facebook, Instagram and WhatsApp disappeared for about six hours. Nobody hacked them, and their servers didn't crash. Facebook's own network told the rest of the internet that it no longer existed.

Here's how that happened, step by step, and what anyone who runs systems can take from it.

{{< youtube id="E5Hhho8HRHg" title="Facebook Outage 2021 Explained: How One Command Took It Off the Internet (video)" loading="lazy" >}}

## What did the world actually see?

At about 15:39 UTC, companies that watch the internet's routing saw Facebook withdraw routes. A route is an announcement that says: *you can reach these addresses through me*. Most came back quickly. The ones that stayed gone pointed to Facebook's DNS servers.

Minutes later, Facebook's names stopped resolving. Cloudflare's public resolver started answering `SERVFAIL` for facebook.com. In plain words, the internet's phone book had no answer.

And the world kept asking. Apps and phones retried again and again. Cloudflare said its 1.1.1.1 resolver handled about 30 times more queries than usual.

That's the first clue. When a website is down, you can usually still reach it and get an error back. That day, the internet couldn't even find Facebook.

## How does Facebook's network work?

You need one picture to understand the failure.

![Facebook's backbone: edge sites on the outside, data centers inside](/images/e001/still-01.png)

Facebook runs its own private network, which it calls the backbone. Meta describes it as tens of thousands of miles of fiber-optic cable linking all of its data centers.

There are two kinds of sites:
- **Data centers:** huge buildings full of servers.
- **Edge sites:** smaller sites that connect Facebook to the rest of the internet.

When you open Instagram, your phone reaches an edge site first. The backbone carries your request to the data center that builds your feed.

On October 4, the backbone disappeared.

## What was the command?

A network this size is maintained all the time. Engineers take parts of it offline to repair a fiber, add capacity or update router software. That's normal work.

That day, during routine maintenance, someone ran a command to assess how much backbone capacity was available around the world. Its job was to measure. According to Meta, it unintentionally took down every connection in the backbone. Every data center was cut off from every other.

Facebook had a safety net for exactly this: an audit tool that checks commands before they run. Meta's post-mortem says a bug in that tool kept it from stopping this one. The safety net was there. It just had a hole in it.

That alone would have been a very bad day. What happened next is what the whole world noticed.

## Why did the internet forget Facebook?

Two systems explain the rest.

- **DNS** is the internet's phone book. It turns a name like facebook.com into the numeric address of a server.
- **BGP** (Border Gateway Protocol) is the road map. It's how networks tell each other: *these addresses are here, send traffic this way*.

Facebook's DNS servers live in the edge sites, and they follow a sensible safety rule: if a DNS server can't reach Facebook's data centers, it assumes its own connection is unhealthy. It stops announcing itself on BGP, so users get sent to a healthier site.

![Each edge site's DNS server withdraws its route when it loses the data centers](/images/e001/still-02.png)

On a normal day, that rule protects users from one broken location. On October 4, every location lost the backbone at the same moment. Every DNS server reached the same conclusion (*I'm unhealthy*) and withdrew its route.

![Every edge site withdraws at once](/images/e001/still-03.png)

Meta says those DNS servers were still running. The road map just no longer had a road to them. In effect, Facebook had removed itself from the internet.

### The same trap, in a smaller system

*This is an illustrative scenario, not a real event.*

Picture a web app with five servers behind a load balancer, which only sends visitors to healthy servers. Each server runs a health check and reports itself unhealthy if it can't reach the database. One night, the database pauses for a few seconds. All five fail their check at once, and the load balancer pulls every one of them. The servers were fine. The safety rule took them out.

![A load balancer pulls all five servers when the database pauses](/images/e001/still-04.png)

A health check that makes sense for one machine can be dangerous when every machine runs it at the same time.

## Why did fixing it take hours?

Engineers usually fix a network remotely. But the network they'd log in through was the one that was down. Meta says its out-of-band access, the emergency back door, was down too. And with DNS gone, many of the tools used to investigate were broken as well.

![Primary access and out-of-band access both down](/images/e001/still-05.png)

So engineers went to the data centers in person. Those buildings are designed to be hard to get into. Inside, the hardware is designed to be hard to change, even for staff. That's on purpose. Meta wrote that activating its secure access protocols took extra time, and that it considers the tradeoff worth it: the same security that slowed them down that day protects those buildings every other day.

Then came a problem most people never think about: power. As traffic disappeared, Meta says individual data centers saw power use drop by tens of megawatts. Switching everything back on at once could have put the electrical systems at risk, and hit the caches (the fast, short-term memory that keeps services quick) all at once.

So they brought services back gradually. They could, because they'd practiced. Facebook runs drills it calls "storms", which simulate major failures. They had never simulated the whole backbone going down, but the habits from those drills helped them bring the load back safely.

Routes started coming back around 21:00 UTC. Depending on whose measurements you use, the outage lasted anywhere from five and a half to seven hours. Call it six.

![Timeline: 15:39 outage starts, ~21:00 routes return, ~22:45 over for most users](/images/e001/still-06.png)

## Three lessons

1. **A command meant to measure can still change things.** Treat a check with the same care as a change.
2. **Safety tools are software, and software has bugs.** The audit tool was there; a bug let the command through. The tools that protect a network deserve their own testing.
3. **Design for everything failing at once.** Each DNS server made a sensible decision on its own. Together, those decisions took Facebook off the internet.

## What this teaches

*The two examples below are illustrative scenarios.*

Picture a team at any company, about to run a quick capacity check on every core router at once. Someone asks if it's read-only. Everyone says yes. Nobody asks the second question: *what happens to us if this check is wrong?* Always ask the second question, even for a check.

And test your way back in before you need it. If your only path to fix a system runs through that same system, you don't have a back door. You have a second front door.

It works beyond networks too. Which single thing, if it vanished tonight, would lock you out of everything else? For many people, it's their phone.

Facebook's engineers didn't avoid the outage. But because they'd practiced failure, they recovered without making it worse.

**Next:** the trip every website takes before anything goes wrong. What actually happens when you type google.com.

## Sources

**Primary (Meta)**
- Santosh Janardhan, ["More details about the Oct. 4 Facebook outage"](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/), Engineering at Meta, 5 Oct 2021
- Santosh Janardhan, ["Update about the October 4th outage"](https://engineering.fb.com/2021/10/04/networking-traffic/outage/), Engineering at Meta, 4 Oct 2021

**Independent measurement**
- Celso Martinho & Tom Strickx, ["Understanding how Facebook disappeared from the Internet"](https://blog.cloudflare.com/october-2021-facebook-outage), Cloudflare, 4 Oct 2021
- Angelique Medina, ["Facebook Outage Analysis"](https://www.thousandeyes.com/blog/facebook-outage-analysis), ThousandEyes
- Doug Madory, ["Facebook's historic outage, explained"](https://kentik.com/blog/facebooks-historic-outage-explained/), Kentik, 5 Oct 2021
- Alun Davies et al., ["Facebook, down and out in BGPlay"](https://labs.ripe.net/author/alun_davies/facebook-down-and-out-in-bgplay), RIPE Labs, 5 Oct 2021

**Standards**
- [RFC 4271](https://datatracker.ietf.org/doc/html/rfc4271), A Border Gateway Protocol 4 (BGP-4)
- [RFC 1034](https://datatracker.ietf.org/doc/html/rfc1034), Domain Names: Concepts and Facilities

---

The narration in the video uses an AI voice (Google Gemini text-to-speech); the diagrams are original animations, and the stock footage is from Mixkit.

*Every path is a lesson. — JMO Senpai*

