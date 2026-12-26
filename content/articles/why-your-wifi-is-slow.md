---
title: "Why Your Wi-Fi Is Slow: Five Suspects and One Test for Each"
date: 2026-12-27T14:00:00+00:00
draft: false
description: "Fast next to the router, slow two rooms away. Five causes of slow Wi-Fi, from the provider to one slow device, and a home test that clears or convicts each one."
tags: ["wifi", "slow-wifi", "home-network", "troubleshooting", "airtime-fairness"]
categories: ["Networking"]
slug: "why-your-wifi-is-slow"
image: "/images/v2-e004/thumb-A.jpg"
---

You run a speed test next to the router, and it flies. You walk two rooms away and run it again, in the same minute, and it crawls.

Nothing changed on the line into the house. So the speed went missing somewhere between those two rooms.

![A house with a 500 Mbps plan as an example: 480 Mbps next to the router, 22 Mbps two rooms away](/images/v2-e004/still-01.png)

This article treats that as a case with five suspects. You test them in order, the way you'd troubleshoot any network, with one rule: **change one thing at a time.** Change two and you won't know which one did it.

The fifth suspect is the strangest, because it can slow down every other device in the house.

{{< youtube id="123OwvR-d_M" title="Why Your Wi-Fi Is Slow (It's Probably Not Your Internet) (video)" loading="lazy" >}}

## Suspect 1: is it the provider?

The provider is the one who usually gets the angry phone call. But your connection has two halves. The provider's line reaches your router, and then your Wi-Fi carries it to your phone. A speed test over Wi-Fi measures both halves at once, so it can't tell you which one is slow.

**The test:** take the Wi-Fi out. Plug a computer into the router with a cable, run the test at the time of day when things feel slow, and compare the result with your plan. The cable and the computer's port have to be at least as fast as the plan, or you're measuring them instead.

- **Slow on the cable too?** Try another cable or another computer, because they're part of the test. Still slow? Call your provider. You'll have a number to give them.
- **Fast on the cable?** The provider is cleared. A more expensive plan won't fix this. The problem is inside the house.

## Suspect 2: distance, and what's in the way

Apple publishes a list of building materials and how much they can disturb a Wi-Fi signal. Wood and glass are low. Brick is medium. Plaster and concrete are high. Metal is the worst.

![How much a wall stops the signal: wood and glass low, brick medium, plaster and concrete high, metal very high](/images/v2-e004/still-02.png)

The part that matters later in this case: when the signal gets weak, your phone doesn't just drop off. It shifts down a gear. It sends the same data more slowly, so it still gets through. You stay connected, just slower. Keep that gear change in mind for suspect five.

**The test:** the one from the start. Same phone, next to the router, then one room at a time. If the speed collapses behind one wall, you've found your wall. Before you buy anything, move the router. The FCC, the American regulator, suggests a central spot in the home.

## Suspect 3: the band

Modern routers often talk on two bands or more, and they behave differently:

| Band | Reach | Speed | Crowding |
|---|---|---|---|
| 2.4 GHz | Further | Slower | Many household gadgets use it |
| 5 GHz | Shorter | Faster | Often less crowded |

![Two roads: 2.4 GHz reaches further but is crowded; 5 GHz is faster with a shorter reach](/images/v2-e004/still-03.png)

So you can sit right next to the router and still be slow, because your phone is on the crowded road.

**The test:** find out which band you're on. Your phone's network details may show it, or the router's own settings page. Then stay in one spot and measure on both, if your router lets you choose. Close to the router, 5 GHz is usually the faster one. Far away, 2.4 GHz may win, because it reaches further.

## Suspect 4: the neighbours, and everything else in the air

On 2.4 GHz there's very little room. In most of the world, only three channels don't overlap: 1, 6 and 11. In an apartment building, a lot of routers have to share those three.

![An apartment block full of routers, and the 2.4 GHz channels: only 1, 6 and 11 don't overlap](/images/v2-e004/still-04.png)

And Wi-Fi is polite. Before a device talks, it listens. If it hears somebody else on the channel, it waits. So when your neighbour's router is close and busy, your network waits for theirs, and theirs waits for yours.

Then there's everything else in the air. In December 2015 the British regulator, Ofcom, listed things that can interfere with Wi-Fi: microwave ovens, baby monitors and, yes, fairy lights.

*My opinion:* I'd check the microwave before I blamed the lights. It's on Apple's interference list as well, and fairy lights aren't.

**The test:** switch one thing off and measure again. For the neighbours, restart the router: Apple says most routers look for the quietest channel when they start. That's no guarantee, so measure again afterwards. Or move your important devices to 5 GHz, where there are many more channels.

## Suspect 5: the slow device

Wi-Fi looks like a pipe, but it behaves like a conversation. Put simply, on one channel one device talks at a time, and the others wait their turn. Newer Wi-Fi can serve several devices at once, but the waiting hasn't gone away.

The turns are shared out fairly. The time isn't.

![Turns are fair; time is not](/images/v2-e004/still-05.png)

Here's a simplified example. Two devices each have the same parcel of data to send.

- The fast one runs at 11 megabits per second. Its parcel takes 1 second.
- The slow one runs at 1 megabit per second. The same parcel takes 11 seconds.

In 12 seconds, each device has sent one parcel. The fast device did nothing wrong, but it spent 11 of those 12 seconds waiting. Its real speed is now 11 megabits in 12 seconds: about 0.9 Mb/s, slower than the slow device's own rate.

![Airtime with one parcel each: 1 second for the fast device, 11 seconds for the slow one](/images/v2-e004/still-06.png)

That isn't a trick of my example. Researchers published it in 2003 on the Wi-Fi of the time: one device at 1 Mb/s dragged all the others, capable of 11, below 1. They called it a *performance anomaly*.

It didn't disappear with old Wi-Fi. In 2017 another team tested three computers on a newer generation, 802.11n, in a lab. Two were fast. One was further away and held at its slowest speed. That one computer took around 80% of the airtime.

Then they changed the rule: they shared out the **time**, instead of the turns. The total for all three computers went from 18.7 to 76.4 Mbps, about four times as much. Their fix was accepted into Linux, which runs inside many home routers.

![Sharing time instead of turns: total throughput from 18.7 to 76.4 Mbps in the 2017 lab test](/images/v2-e004/still-07.png)

So a newer router may handle this better, and your numbers will be different. But when Cisco's engineers list the advantages of the newer 6 GHz band, one of them is still this: no slow, old devices.

Now remember the gear change from suspect two. The slow device doesn't have to be old. Take a brand-new phone to the far end of the house, and it shifts down. Its turns get longer. The slow device might be the one in your hand.

**The test:** turn Wi-Fi off on everything else and measure.

- **No change?** Suspect five is cleared, for now.
- **The speed jumps?** Bring the devices back one at a time, busy ones first, until it drops again. Then repeat it, because one result can be luck.

When you find the device, move it closer to the router, give it a cable, or put it on the other band.

## The whole case on one page

![All five suspects and the checklist: cable against your plan, room by room, both bands in the same spot, switch off and restart, all off then one by one](/images/v2-e004/still-08.png)

1. **Provider:** a cable test against your plan.
2. **Distance:** the same phone, room by room.
3. **Band:** both bands, from the same spot.
4. **Neighbours and the air:** switch one thing off; restart the router.
5. **Slow device:** everything off, then one device at a time.

There may be more than one culprit.

It might still be your provider. But in my opinion, you should be able to prove it first. **Measure before you blame.**

Once your Wi-Fi reaches the router, the real journey starts. The next step is [what happens when you type google.com](/articles/what-happens-when-you-type-google-com/).

Which suspect was it in your house?

## Sources

Research
- Heusse, Rousseau, Berger-Sabbatel, Duda, "Performance Anomaly of 802.11b", IEEE INFOCOM 2003: <https://hal.science/hal-01199120>
- Høiland-Jørgensen, Kazior, Täht, Hurtig, Brunstrom, "Ending the Anomaly: Achieving Low Latency and Airtime Fairness in WiFi", USENIX ATC 2017: <https://arxiv.org/html/1703.00064v2>

Regulators
- FCC, Home Network Tips: <https://docs.fcc.gov/public/attachments/DOC-363362A1.pdf>
- Ofcom Wi-Fi checker announcement, 1 December 2015 (via TelecomTV): <https://www.telecomtv.com/content/industry-announcements/ofcom-launches-wi-fi-checker-to-improve-broadband-19549/>

Vendors
- Apple Support, "Resolve Wi-Fi and Bluetooth issues caused by wireless interference": <https://support.apple.com/en-us/102319>
- Cisco Meraki, Channel Planning Best Practices: <https://documentation.meraki.com/MR/WiFi_Basics_and_Best_Practices/Channel_Planning_Best_Practices>
- Fortinet, Channels and channel planning: <https://docs.fortinet.com/document/fortiap/7.0.0/secure-wireless-concept-guide/15862/channels-and-channel-planning>
- Cisco Live BRKEWN-2024, Wi-Fi 6E session slides

The 500 Mbps plan and the speeds in the first image are an example. The 11 and 1 Mb/s parcel example is simplified and ignores overhead; the 18.7 and 76.4 Mbps totals are measured values from the 2017 paper. Not affiliated with any company named here. The narration in the video uses an AI voice (Google Gemini text-to-speech); the diagrams are original animations.
