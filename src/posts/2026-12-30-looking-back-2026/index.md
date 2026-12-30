---
layout: post
title: "Looking Back at 2026: Building, Testing, and Bringing AI Into the World"
subtitle: "A year of practical AI systems, disciplined delivery, security learning, and maker experiments"
comments: true
date: 2026-12-30
author: Mark Roxberry
excerpt: "From incident-response AI and client delivery to HACTU8, evaluation research, and robotics, 2026 was a year of turning ideas into things people can use and learn from."
tags: [AI, AppliedAI, Engineering, HACTU8, Evaluation, Robotics, OWASP]
categories:
  - AppliedAI
postimage:
  src: "post.png"
  alt: "An AI orchestration hub connects incident response, software delivery, a security testing sandbox, evaluation, and small maker robots"
featured: true
pinned: true

---
As 2026 winds down, I’m taking a moment to appreciate the work that moved from ideas into systems, projects, and experiments. The common thread was practical: use AI to help people do meaningful work, keep the process reviewable, and make room to learn from what we build.

Here are seven parts of the year I’m especially glad to celebrate.

## Turning incident response into useful AI reporting

I’m proud of the work with **Nautilus and Shelly** on an AI reporting system for casino incident response and facilities incidents. The goal is to help turn incident information into reporting that can support the people handling the work.

![An operations center with rows of workstations and status displays, used as a general illustration of incident operations](incident-operations.jpg)

The system brings together intelligent orchestration, model routing, Cached Augmented Generation, and [Microsoft Foundry](https://ai.azure.com/home), with Microsoft Teams integration. Those pieces matter because the system needs to coordinate the right AI capabilities with the context and workflow around an incident, not simply produce a response in isolation.

It’s a good example of applied AI being shaped around a real operational process.

## Using the Intelligent Control Process to multiply delivery

Client engagements gave me another way to put my **[Intelligent Control Process (ICP)](https://markrox.ai/AppliedAI/2026/06/29/intelligent-control-process/)** into practice. I used the process while working on API development for one client and a module for the Centers for Disease Control and Prevention (CDC) for another.

![An illustration of a laptop connected to API and data services, representing client engineering work](client-delivery.png)

The ICP gives AI-assisted work a structure for planning, implementation, review, validation, and human decisions. In these engagements, it helped me multiply the time I could spend on delivery while also building a clearer understanding of the systems and the work in front of me.

That’s the kind of force multiplier I want: more leverage and better understanding, with people still accountable for decisions and outcomes.

## Taking AI data security into the community

I also had the opportunity to co-chair **[OWASP LLM05:2026 Data and Model Poisoning](https://genai.owasp.org/llm2026/llm052026-data-and-model-poisoning/)** and speak about securing data for AI at **[DAMA Philadelphia](https://damaphila.starchapter.com/meetinginfo.php?id=50&ts=1787677424)**, representing OWASP and my employer, Database Solutions Inc.

![A slide from Mark Roxberry's DAMA Philadelphia presentation, Securing Your Data for AI, about trust, source authority, freshness, and corroboration](data-security-dama.png)

The talk connected poisoning risks to the ways enterprise data can influence retrieval, recommendations, model behavior, and AI workflows. That makes data governance part of AI security: teams need to consider where information comes from, how it changes, and how it is trusted as it moves through an AI system. I shared more in [Securing Your Data for AI](https://markrox.ai/AppliedAI/2026/09/16/securing-your-data-for-ai-dama-philadelphia/). One small note for readers following the links: the DAMA event description uses the earlier “LLM04” label for Data and Model Poisoning; the OWASP 2026 page identifies it as “LLM05.”

## Reaching HACTU8 MVP v0.1.0

One of the biggest milestones of the year was getting **[OWASP HACTU8](https://github.com/OWASP/www-project-hactu8/releases/tag/v0.1.0)** to its MVP release, v0.1.0. HACTU8 is built to make AI security testing something people can learn, run, and repeat.

![HACTU8 results and assistant views in the Phase 1 MVP, showing a completed lab and analysis panel](hactu8-screenshot.png)

The project brings together a runner, an interactive assistant path for analysis, **HACTU8 Lamb** as an intentionally vulnerable learning target, and portable skills for composing tests. The v0.1.0 release includes 60 self-contained labs: coverage for the 2026 OWASP Top 10 for LLM Applications and Agentic Applications, alongside HACTU8’s own research labs and additional test areas.

That is a meaningful starting map of the 2026 landscape, not a claim that any catalog captures every possible attack. The work is to keep expanding and refining coverage, including hybrid scenarios, while making the tests understandable and repeatable.

## Sharing HACTU8 through video

The **[HACTU8 YouTube channel](https://www.youtube.com/@HACTU8)** gives the project a few different ways to meet people:

![HACTU8 Story Mode video page for The Big Field Jumpers](hactu8-storymode.png)

- **Feature Mode** shows what the project can do.
- **Story Mode**, including *The Big Field Jumpers*, gives the ideas a narrative form.
- **Lab Mode** walks through hands-on material, with 76 labs represented in the video series.

The release and video counts describe different parts of the project: v0.1.0 lists 60 self-contained software labs, while Lab Mode gives the broader learning series its own 76-lab path. Together, they make HACTU8 easier to explore whether someone wants a quick overview, a story, or a place to practice.

## Making Labs.MarkRox.AI a home for evaluation research

I also want to celebrate **[Labs.MarkRox.AI](https://labs.markrox.ai)**: a space for research and hands-on experiments I build for learning and fun. A particularly important thread is evaluation research, both as a topic on its own and applied to projects I’m building, including HACTU8.

![Labs.MarkRox.AI AI Eval Labs page listing evaluation labs, phases, and statuses](labs-markrox-ai.png)

Evaluation helps turn “it seems to work” into questions we can investigate: what behavior are we checking, what evidence supports the result, and what should we learn from a failure? I want the labs to make those questions concrete through experiments people can inspect and run.

## Bringing AI into robots and small devices

Some of my favorite ideas live at the edge between AI, robotics, and maker hardware. **[Reachy Mini](https://pollen-robotics.com/reachy-mini/)** is an expressive robot platform for interaction and creative coding. In my setup, **[PicoGo](https://www.waveshare.com/wiki/PicoGo)** serves as a ground-based drone for local AI, with Reachy Mini running as the robotic command center.

![An original illustration of a generic desktop companion robot, a wheeled maker rover, and a pocket computer](ai-robotics.png)

I’m also watching voice-centered devices such as **[AIPI](https://aipi.com)** and its [Muse integration](https://muse.aipi.com), which brings Muse firmware to AIPI Lite and Lite EVO. The [Muse Gadgets](https://gadgets.muse.ai) project extends that idea to custom hardware. Pocket-computing ideas such as the **[M5 CardputerZero](https://shop.m5stack.com/pages/m5-cardputerzero)** offer another path. These are different kinds of hardware, but they point toward the same creative question: what does it look like when an AI project can leave the browser and become something we can talk to, carry, or move around?

## Looking toward 2027

This year brought operational AI, client delivery, security education, evaluation, and physical computing into the same orbit. I’m grateful to the people and communities who helped make that work possible, and excited to keep building on it.

There’s more to learn, test, and make. **Stay tuned for the 2027 plans.**

## References

- [Intelligent Control Process](https://markrox.ai/AppliedAI/2026/06/29/intelligent-control-process/)
- [OWASP LLM05:2026 Data and Model Poisoning](https://genai.owasp.org/llm2026/llm052026-data-and-model-poisoning/)
- [DAMA Philadelphia: Securing Your Data for AI](https://damaphila.starchapter.com/meetinginfo.php?id=50&ts=1787677424)
- [Securing Your Data for AI](https://markrox.ai/AppliedAI/2026/09/16/securing-your-data-for-ai-dama-philadelphia/)
- [Microsoft Foundry](https://ai.azure.com/home)
- [OWASP HACTU8 v0.1.0 release](https://github.com/OWASP/www-project-hactu8/releases/tag/v0.1.0)
- [HACTU8 YouTube channel](https://www.youtube.com/@HACTU8)
- [Labs.MarkRox.AI](https://labs.markrox.ai)
- [Reachy Mini](https://pollen-robotics.com/reachy-mini/)
- [Waveshare PicoGo](https://www.waveshare.com/wiki/PicoGo)
- [AIPI](https://aipi.com)
- [Muse for AIPI](https://muse.aipi.com)
- [Muse Gadgets](https://gadgets.muse.ai)
- [M5 CardputerZero](https://shop.m5stack.com/pages/m5-cardputerzero)

## Credits

### Quote

- No external quote used.

### Image

- Cover and section illustrations generated for this post.
- HACTU8, Labs.MarkRox.AI, DAMA Philadelphia, and HACTU8 Story Mode screenshots supplied by Mark Roxberry.
- [Network Operations Center](https://www.flickr.com/photos/37996646802@N01/537486932), photograph by Alan Levine (cogdogblog), taken at IUPUI on June 8, 2006. Licensed CC0 1.0. Used as a general illustration of an operations center, not as a depiction of the casino system or its facilities.
