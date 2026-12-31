---
title: "YouTube's \"Not Interested\" Button: Two Studies, Two Answers"
date: 2026-12-31T18:00:00+00:00
draft: false
type: "EXPLAINED"
description: "One study found YouTube's \"Not interested\" button prevented about 11% of unwanted videos. Another found it cut a topic by 88%. Why both can be true, and a ten-minute clean-up for your feed."
tags: ["youtube", "recommendations", "not-interested", "watch-history", "feed"]
categories: ["How It Actually Works"]
slug: "youtube-not-interested-button-two-studies"
image: "/images/v2-e013/thumb-A.jpg"
---

This year, you want to learn to cook. You open YouTube for a recipe, and the homepage is full of game highlights, because that's what you watched last year. So you press "Not interested".

Does it do anything? Two studies tested that button. One found it prevented about 11% of unwanted recommendations. The other found it cut a topic's share of the homepage by 88%.

![One button, two results: 11% of unwanted videos prevented in one study, an 88% fall in the topic's share of the homepage in another](/images/v2-e013/still-01.png)

One says the button hardly helps. The other says it almost clears a topic off the homepage. You can believe both, and the reason tells you how to use it.

{{< youtube id="_72MSRuQp6c" title="YouTube's Not Interested Button: Two Studies, Two Answers (video)" loading="lazy" >}}

## Why doesn't your feed know your goal?

YouTube lists the signals behind its recommendations: what you watched, what you searched for, your subscriptions, your likes and dislikes, the feedback buttons, and surveys.

"Learn to cook" isn't on that list. You decided it in your head, and nothing sent it to YouTube.

![The feed is connected to what you do. What you intend never reaches it](/images/v2-e013/still-02.png)

For the homepage, YouTube says it relies primarily on your watch history. So on the first of January, it's still working from what you watched before. The Up Next list beside a playing video is different: there, the main signal is the video you're watching.

## Study one: real people, 11%

In 2022, Mozilla published a test with 22,722 volunteers. They installed a browser extension that added a "Stop Recommending" button to YouTube.

People were split into groups at random. In one group, pressing the button sent YouTube a "Not interested". In others it sent a "Dislike", or a different control. In one group it sent nothing. That last one is the control group, and it shows what happens without any signal.

Compared with that group, this is the share of unwanted recommendations each control prevented:

| Control | Unwanted recommendations prevented |
|---|---|
| Don't recommend channel | about 43% |
| Remove from watch history | about 29% |
| Dislike | about 12% |
| Not interested | about 11% |

![Mozilla's result for each control, compared with sending no signal](/images/v2-e013/still-03.png)

Eleven percent is about one in nine. For every nine videos like the one people rejected, about eight still came. If you pressed the button once and the game highlights kept coming, that fits what Mozilla found.

![Nine similar videos, one gone: about eight of nine still came](/images/v2-e013/still-04.png)

## Study two: automated accounts, 88%

The second study, by Liu, Wu and Resnick, was published in 2024. It used automated accounts: programs that watch and click by themselves, following a script.

Each account watched 40 videos on a single topic, and the topic spread across its homepage. Then it tried to clean that up with one method, for 40 rounds. This is how far the topic's share of the homepage fell, on average:

| Method | Average fall in the topic's share |
|---|---|
| Not interested | 88% |
| Delete from watch history | 77% |
| Don't recommend channel | 49% |
| Dislike | 45% |

![The second study's result for each method, measured as a fall in the topic's share of the homepage](/images/v2-e013/still-05.png)

The button that came last in the first study came first in this one. One caution on size: accounts that only watched neutral videos, with no button at all, still saw the topic's share fall by 38% on average. Changing what you watch does part of the work.

## So which one do you believe?

The two tables can't be compared line by line, because they don't measure the same thing. Mozilla counted how many similar videos came back after a real person rejected one. The second study measured how much of a topic was left on the homepage after a program did 40 rounds of cleaning.

![Two different measurements: one rejection in real life, and 40 rounds with nothing else going on](/images/v2-e013/still-06.png)

Why such a big gap? This is my opinion, not a finding: a button is one vote, and your habits keep voting. The programs cleaned and did nothing else. You can press the button at lunch and watch the highlights again that evening. The second study's authors raise the same possibility: real users may keep watching similar videos.

Both tests are also a few years old, and YouTube may have changed since then.

## What do both studies agree on?

**Editing your history works.** Removing videos from watch history came second in both studies, and history is what the homepage relies on most.

![Removing videos from history came second in both studies](/images/v2-e013/still-07.png)

**The list beside a video is harder to change.** In Mozilla's test, the controls did slightly less there than on the homepage. In the second study, no method made a significant difference there.

And some people never get as far as the button. In the second paper's survey of 300 American adults who use YouTube, 44% didn't know "Not interested" existed.

## A ten-minute clean-up

1. **Edit the history.** Open your watch history and remove videos on the topics you're done with. You can remove old searches too.
2. **Repeat the button.** On the homepage, use "Not interested" every time the old topic comes back, not just once. If it's always the same channel, use "Don't recommend channel".
3. **Search for the goal.** Search for cooking, or whatever your goal is, and watch what you find. Searches and watched videos are both on YouTube's list, so now it has something to go on.

![The clean-up: edit the history, repeat the button, search for the goal](/images/v2-e013/still-08.png)

Ten minutes is how long the clean-up takes you. The feed may need longer, and I found no official figure for how long.

Even when it works, a feed full of cooking videos isn't dinner. The cooking is still yours to do. If you want the goal itself to last past January, [design your year like a network](/articles/design-your-year-like-a-network/).

**Your feed can't read your goals. It reads your history, so edit the history.**

What's the one thing your feed still thinks you want?

## Sources

- Mozilla (Ricks, McCrosky), "Does This Button Work? Investigating YouTube's ineffective user controls", September 2022: <https://assets.mofoprod.net/network/documents/Mozilla-Report-YouTube-User-Controls.pdf>
- Liu, Wu, Resnick, "How to Train Your YouTube Recommender to Avoid Unwanted Videos", ICWSM 2024: <https://arxiv.org/abs/2307.14551>
- YouTube Help, "How YouTube recommendations work", read 29 December 2026: <https://support.google.com/youtube/answer/16089387>
- YouTube Help, "Manage your recommendations and search results", read 29 December 2026: <https://support.google.com/youtube/answer/6342839>

The cooking and game-highlights feed is an illustration, not a real account. "About eight of nine" is worked out from Mozilla's 11%. Not affiliated with YouTube, Google, Mozilla or the authors of the second study. The narration in the video uses an AI voice (Google Gemini text-to-speech); the diagrams are original animations.
