---
layout: post
title: "Saving a ThinkPad X1 Fold with Claude"
date: 2026-12-30
---

The ThinkPad X1 Fold is a folding-screen laptop that Lenovo released in 2020. Folded up, it's approximately the size of a hardcover book, though significantly heavier at about 1kg. Opening up the clamshell gives you the impression that it's a 9.6" laptop, but it has a party trick -- the keyboard undocks from the lower half of the device and you can unfold the screen flat, turning it into a 13.3" tablet with Bluetooth keyboard. The tablet screen integrates a stand as well, allowing you to prop up the screen on a desk to give you somewhat of a desktop experience.

![]({{ "/assets/posts/saving-a-thinkpad-x1-fold-with-claude/img-6978.jpeg" | relative_url }})

Reviews of the device at the time [praised the hardware and vision](https://youtu.be/xRqWYqGQgsc?t=734), but [bemoaned the software experience](https://youtu.be/Ew06gLKou8s?t=284). The X1 Fold was designed around the dual-screen capabilities of [Windows 10X](https://en.wikipedia.org/wiki/Windows_10X), but when that got delayed (and eventually [cancelled](https://en.wikipedia.org/wiki/Windows_10X#Cancellation)), Lenovo decided to push forward with the release of the device anyway, improvising Windows 10 support. Unfortunately, as is typically the case with third-party, last-minute rush jobs, the utilities and tools they wrote were... not great.

![]({{ "/assets/posts/saving-a-thinkpad-x1-fold-with-claude/img-6980.jpeg" | relative_url }})

The software story didn't get better over time either; the Intel CPU powering the device was only produced for a year before Intel dropped it completely, and the device never sold in large enough numbers for there to be significant open-source support. Windows 11 saw slightly better support than Windows 10, but the X1 Fold, with its unique capabilities, was still never a first-class citizen in that ecosystem.

In the present day, it's somewhat of an expensive curiosity, but because of the lack of software support, resigned to just that.

Enter myself: I was already sold on the hardware and form factor, but given the system-debugging and problem-solving capabilities of LLMs now, I wanted to see if the X1 Fold could also finally be given the software it should've had from the beginning. So I picked one up to experiment on.
## The Work

A full write up of the [roadblocks encountered and solutions implemented](https://github.com/horaceko/omarchy-x1fold/blob/main/ROADBLOCKS.md) in bringing this device up is in the [`omarchy-x1fold` GitHub repository](https://github.com/horaceko/omarchy-x1fold/tree/main).

> **Info**
> {: .markdown-alert-title}
>
> The actual debugging and implementation work was entirely done by Claude, using Opus as the orchestrator and Sonnet to do the actual code-writing, with occasional calls out to Fable to advise. I was responsible for high-level decision-making, steering, and meat space testing.
>
> This post was wholly written by myself.
{: .markdown-alert .markdown-alert-note}

The development work started with me making a list of broken things that I wanted fixed on the system. The biggest things were graphics, Bluetooth, sound, the keyboard undocking party trick, and touch and pen input.

For each issue, I would start by prompting Claude, and Claude would come up with a hypothesis, and then set off and write a bunch of debug scripts and run them, or ask me to run them if the script required elevated privileges. After I ran them, Claude would inspect the log output and then decide on a course of action. This would take various forms -- further debugging, patching drivers, writing services, etc. I guess you could call it vibe-coding, since Claude was writing code well beyond my ability to review or understand it, but I stayed in the loop for high-level architectural decisions, and I intervened when I felt that the sprawl was getting out of hand and needed refactoring. After a number of iterations, we ended up with something I was very happy with.

Something in meat-space that Claude couldn't solve: the device I received had a bad battery, so I ordered a new-old stock battery and spent a few hours one night disassembling the device and swapping the old battery out. ThinkPads are known for their repairability, but getting at the internals of the X1 Fold required removing a lot of single-use adhesive, though thankfully it was all stretch-remove. Lenovo sells a [replacement adhesive kit](https://lenovopartsstore.com/products/5m21b35871?srsltid=AYCX9vLlN8ea6zn61vkHSZ_J3bmJxYN-JZ3_DoomQGHCaT2iAnYP0ye2) for US$70 (ouch), which I reluctantly but dutifully paid for.
## The Result
I now have a fully-functional Gen 1 X1 Fold.

The X1 Fold has quickly become my go-to travel laptop. It's so versatile! Small enough for quick tasks on the go, but big when I need it. It's also _so_ cool to transition the Fold between its two form factors; it really feels like sci-fi technology.

In terms of how the software turned out, I feel that I can pay it the highest compliment; it behaves just as I expect, and it gets out of the way and lets me focus on actually doing work. It takes the device from kind of a wonky curiosity to a tool that I can actually depend on.

There are things I wish it did better. The super-compact keyboard means that I have to tweak my muscle memory slightly to accommodate the relocated keys and new key chords. No TrackPoint on a ThinkPad's keyboard is an absolute sin. A keyboard backlight would be really, really nice. The OLED screen, while poppy, could be rather brighter. Its middling 50 Wh battery is only good for three or four hours of use -- a bit disappointing in a world accustomed to all-day battery life.

But these are all small things -- compromises made to allow for something more important -- so I think that's OK. Well, maybe other than the missing TrackPoint.
## The Bigger Picture
Omarchy, my choice of Linux distro for this project, pitches itself as a "[malleable OS](https://x.com/dhh/status/2088520032858861606)", meaning that most system management, administration, and customization tasks can/should be done by LLM prompting. Prior to the X1 Fold, I had been using Omarchy on fairly current and well-supported systems like the Framework Desktop and late-model ThinkPads, where basically everything worked out of the box, so my experience with the "malleable OS" was limited to having LLMs write useful small apps and make OS tweaks. In other words, pretty straightforward stuff; certainly within the realm of my software programming experience and ability, given a solid block of time.

I thought about what it would take to tackle this project, pre-LLM. There are very few people in this world who possess the required breadth and depth of systems knowledge and implementation ability; I certainly do not, nor do I know anyone, despite being fairly well-rooted in the software space. And even if I knew any, there's no way I could convince them to work on this tiny (bespoke, one-off) pet project for this obscure device. And _even if I could_, I'm pretty sure there's no way they'd do it for $100 -- the cost of a month of a Claude Max subscription. That sort of democratization of software knowledge and ability by LLMs is eye-opening.

It's quite a wonderful thing to be able to take an orphaned piece of hardware and give it a second life; I suspect this device would have been relegated to the electronics dump had I not stepped in to save it. There's a long, long tail of devices such as these that could be great with a bit of software love and attention, and the fact that we now have the ability to (quite easily) give it to them is pretty exciting.
