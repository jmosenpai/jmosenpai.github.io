---
title: "What Happens When You Type google.com? (The Journey Explained)"
date: 2026-12-09T14:00:00+00:00
draft: false
description: "Follow a google.com request hop by hop: DNS, ARP and NAT in your router, your provider, Google's edge network and the QUIC handshake, with three lessons for troubleshooting."
tags: ["dns", "arp", "nat", "quic", "how-it-works"]
categories: ["How It Actually Works"]
slug: "what-happens-when-you-type-google-com"
image: "/images/e002/thumb-A.jpg"
---

You type ten characters and press Enter. A moment later, Google is on your screen.

In that moment, your request asked several machines for directions, went through your router and your provider, and crossed into Google's own network. This article follows the network half of that trip, hop by hop.

{{< youtube id="EDWjWOZUOwo" title="What Happens When You Type google.com? (The Journey Explained) (video)" loading="lazy" >}}

![The route: your PC, your router, your provider, Google's edge](/images/e002/still-01.png)

Keep one puzzle in mind as you read. To reach Google, the first machine your computer asks about isn't Google at all.

## What happens before the network?

Step one happens before a single packet leaves.

Your browser first decides what you typed: a web address or a search? `google.com` looks like an address, so it goes there. You didn't type `https://`, but since 2021 Chrome tries the secure version first anyway, for most addresses like this one.

Next, it needs a number. Networks don't route names, they route IP addresses. So the browser checks its own memory first, and often the operating system's. If you visited Google a minute ago, the answer may already be there, and the next step never happens.

For this walk-through, say every cache is empty.

## How does a name become an address?

This is where the internet's phone book, DNS, comes in.

Your computer doesn't search the internet itself. It asks one server, called a **resolver**. Which one depends on your settings: your provider's, or a public one such as Google's 8.8.8.8. Your computer just says: *find this name for me*.

The resolver does the legwork:

1. It asks a **root server**: who handles `.com`?
2. The root points to the **`.com` servers**.
3. They point to **Google's own name servers**.
4. Google's name servers give the final answer: the IP address.

![The resolver walks the chain: root, .com, Google's name servers, the address](/images/e002/still-02.png)

You may have heard there are only thirteen root servers. There are thirteen *names*, A to M, but they answer from thousands of sites around the world.

You can see Google's part yourself. Example from a home connection (December 2026), cropped to the answer:

```text
$ dig google.com NS +noall +answer
google.com. NS ns1.google.com.
google.com. NS ns2.google.com.
google.com. NS ns3.google.com.
google.com. NS ns4.google.com.
```

Google answers for its own name.

Every answer comes with a **time to live** (TTL). Resolvers can keep it for up to that long. That's why lookups often stop early: someone using the same resolver already asked.

### The answer isn't the same everywhere

This part often gets skipped. In 2013, researchers found that Google's own name servers handed back the address of a front end that Google believed was near you. Your resolver can even pass along part of your address to help name servers choose (EDNS Client Subnet).

Google's public resolver, 8.8.8.8, is a different service. That single address lives in many places at once. That's called **anycast**: your question simply reaches the closest copy.

## How does the packet leave your house?

Now you have an address. Time for the puzzle.

On a classic IPv4 home network, your computer looks at Google's address and notices one thing: it's not on your network. So it can't deliver the packet itself. It hands it to the one device whose job is to send things out: your **default gateway**, your home router.

It already knows the router's IP address. What it needs is the router's hardware address, its MAC. So it asks the whole local network: *whoever has 192.168.1.1, what's your MAC?* The router replies directly. That's **ARP**.

![ARP: a broadcast question, a direct reply from the router](/images/e002/still-03.png)

And that's the answer to the puzzle. **The first machine your computer asks about is your own router.** Your computer never learns Google's hardware address. It only ever needs the next hop.

Then the router changes the packet. Your computer has a private address that means nothing on the internet. The router swaps it for its own public address and a port number it picks, and writes the swap in a table. That's **NAT**. It's how a whole house shares one public address.

![NAT: private address and port on the left, public address and port on the right](/images/e002/still-04.png)

*(The addresses in these pictures come from the private and documentation ranges, not a real network.)*

## Where does the request really go?

Picture the usual diagram: your packet crosses an ocean to a giant data center in California. For Google, that picture is wrong.

Your provider looks at the destination and picks a path. The protocol networks use to share those paths is **BGP**. It deserves its own series. Today, one idea is enough: networks tell each other which addresses they can reach.

Google connects to providers in many cities. In 2017, its engineers wrote that Google met internet providers in over seventy metro areas. Those meeting points are the edge of Google's network.

Usually, your connection doesn't go to a data center. It ends at the edge, at a **Google Front End**, near you. That front end handles the encryption and helps protect against attacks. Then it carries your request across Google's own network to the service behind it.

![Short hop to a nearby front end, long haul on Google's own network](/images/e002/still-05.png)

So the long part of the trip happens on Google's network, not on the public internet. You only travel as far as a nearby front door.

## How does the connection start?

Here's the handshake everyone learns. The classic picture has two steps:

1. **TCP**, a three-way handshake to open a reliable connection.
2. **TLS** on top, to agree on encryption keys.

Only then does the browser ask for the page.

With Google, Chrome often skips that first step. It can use **QUIC**, which runs over UDP. QUIC does the connection setup and the encryption setup together, in one combined handshake. On top of it runs **HTTP/3**.

![QUIC: the connection and the encryption set up together, in one handshake](/images/e002/still-06.png)

### How does the browser know it can use QUIC?

One way: Google tells it. Example from a home connection (December 2026), shortened:

```text
$ curl -sI https://www.google.com
alt-svc: h3=":443"; ma=2592000 …
```

In plain words: *I also speak HTTP/3 on port 443. Remember that for thirty days.*

Without a hint like that, the browser starts the classic way, over TCP. It reads that line, remembers it, and next time it tries QUIC. And if UDP is blocked, say on a strict office network, the browser falls back to TCP. Usually, you won't notice.

With QUIC, the encryption is TLS 1.3. Over TCP, from a home connection, Google also chose 1.3:

```text
$ curl -sv https://www.google.com -o /dev/null 2>&1 | grep -i "SSL connection"
* SSL connection using TLSv1.3 / …
```

Its standard was updated in July 2026 under a new number (RFC 9846, replacing RFC 8446). It's still TLS 1.3.

### The first answer isn't the page

Connection open, the browser finally asks for google.com, and the first answer is a redirect:

```text
$ curl -sI https://google.com
HTTP/2 301
location: https://www.google.com/
```

301 means *moved permanently*: go to www.google.com. Your browser follows it, and can remember it for up to thirty days.

Then the page arrives. Cache, resolver, root, .com, Google's name servers, ARP, NAT, provider, Google's edge, handshake, redirect, page: all of that, before you saw a search box.

## Three lessons

**1. Walk the path.** A rule of thumb: when someone says Google is down, it's rarely Google. Something on this path broke. Walk it hop by hop: gateway, name, route, connection.

**2. Know who answered.** Caches are everywhere: the browser, the operating system, the resolver, even the redirect. When something looks wrong, ask which layer gave you that answer, and how old it is.

**3. Check the wire.** The textbook picture ages. The three-way handshake is still real. It's just not always what happens first. When it matters, don't trust the diagram. Look at the traffic.

## What this teaches

*This is an illustrative scenario, not a real event.*

Picture a help-desk ticket on a Monday morning. Subject: *Google is down!!* A junior engineer could pass it up the chain. Instead, she walks the path.

Can the laptop reach its router? Yes. Can it turn google.com into an address? No. The laptop still points at an old DNS server that was switched off last week. Google was fine the whole time. She fixes that one setting, and the ticket closes in five minutes.

The scary message usually names the biggest thing you can see. The fault is often smaller, and closer.

**Follow the path, not the panic.**

Next time someone tells you "Google is down", which hop would you check first?

*Want to see what happens when one company's piece of this path disappears? Read [how Facebook took itself off the internet in 2021](/articles/facebook-outage-2021-explained/).*

## Sources

Standards
- RFC 1034, DNS concepts: <https://rfc-editor.org/rfc/rfc1034.html>
- RFC 826, ARP: <https://rfc-editor.org/rfc/rfc826.html>
- RFC 3022, NAT: <https://www.rfc-editor.org/rfc/rfc3022.html>
- RFC 4271, BGP-4: <https://datatracker.ietf.org/doc/html/rfc4271>
- RFC 9000, QUIC: <https://rfc-editor.org/rfc/rfc9000.html>
- RFC 9001, TLS for QUIC: <https://rfc-editor.org/rfc/rfc9001.html>
- RFC 9114, HTTP/3: <https://rfc-editor.org/rfc/rfc9114.html>
- RFC 7838, Alt-Svc: <https://datatracker.ietf.org/doc/html/rfc7838>
- RFC 8446, TLS 1.3: <https://www.rfc-editor.org/rfc/rfc8446>
- RFC 9846, TLS 1.3 (July 2026): <https://www.rfc-editor.org/rfc/rfc9846.txt>
- RFC 9110, HTTP semantics (301): <https://www.rfc-editor.org/rfc/rfc9110>
- RFC 1918 and RFC 5737, private and documentation addresses: <https://rfc-editor.org/rfc/rfc1918.html> · <https://www.rfc-editor.org/rfc/rfc5737>

Operators, Google and Chromium
- Root server FAQ: <https://root-servers.org/faq/>
- Chromium Blog, "A safer default for navigation: HTTPS" (2021): <https://blog.chromium.org/2021/03/a-safer-default-for-navigation-https.html>
- Google Public DNS FAQ (anycast, EDNS Client Subnet): <https://developers.google.com/speed/public-dns/faq>
- Google, Espresso (SIGCOMM 2017): <https://research.google/pubs/taking-the-edge-off-with-espresso-scale-reliability-and-programmability-for-global-internet-peering/>
- Google Cloud, Encryption in transit (Google Front End): <https://docs.cloud.google.com/docs/security/encryption-in-transit>

Research
- Calder et al., "Mapping the Expansion of Google's Serving Infrastructure", IMC 2013: <https://ant.isi.edu/~johnh/PAPERS/Calder13a.pdf>

The terminal lines are examples from a home connection (December 2026) and can change. The narration in the video uses an AI voice (Google Gemini text-to-speech); the diagrams are original animations.
