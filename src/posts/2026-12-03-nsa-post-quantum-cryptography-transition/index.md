---
layout: post
title: "NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems"
subtitle: "Why the migration starts before a quantum computer can break today's cryptography"
comments: true
date: 2026-12-03
author: Mark Roxberry
excerpt: The quantum threat is not a reason to panic, but it is a reason to start now. Here is what post-quantum cryptography protects and the practical steps organizations can take.
tags: [cybersecurity, cryptography, post-quantum, risk-management, nist]
categories:
  - Cybersecurity
postimage:
  src: "post.png"
  alt: "A simple shield transitions from a traditional key to a resilient geometric lattice, representing the move to post-quantum cryptography"
featured: true
pinned: true
---

An attacker does not need a quantum computer today to make tomorrow's data vulnerable. If encrypted information is collected now and kept, it may become readable later if a sufficiently powerful quantum computer can break the public-key cryptography protecting it.

That is the practical reason behind the NSA's [call to immediately transition national security systems to post-quantum cryptography (PQC)](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/). The word *immediate* deserves context: it does not mean that a cryptographically relevant quantum computer exists today, or that every organization should replace every encryption algorithm overnight. It means the work of finding vulnerable systems, prioritizing risk, and migrating safely needs to start now.

NSA's [December 2 advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) also raises a procurement question. A device bought today could still be in service when its firmware-signature verification needs to change. If the hardware root of trust cannot support the new signature scheme, the device may need to be replaced. Before buying long-lived equipment, ask the vendor which parts of the firmware verification chain can be upgraded and which require new hardware.

For organizations that have treated PQC as a distant research topic, the latest guidance from NIST and CISA makes it a concrete planning issue. The transition touches applications, networks, devices, certificates, vendors, and data with long confidentiality requirements. It is a modernization program, not a software update with one universal install button.

## Government and industry are aligning

The urgency is not coming from government alone. In a [joint statement](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography), Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle support the U.S. government's guidance to accelerate migration to NIST's PQC standards. The companies say they are working to support organizations and governments implementing the change across the internet.

The [government statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) adds another dimension: it says AI companies have disclosed discoveries affecting some cryptography currently in use, but assesses that recent AI advances do **not** present an immediate and widespread threat to that cryptography. It calls for closer coordination to upgrade digital infrastructure as capabilities evolve.

These are related reasons to modernize, not evidence that AI has broken NIST's PQC standards or that a quantum computer can already break widely used public-key cryptography. The joint industry statement also does not specify which products are ready today. Organizations still need product-specific timelines and tested implementations.

## What is the problem?

Most of today's public-key cryptography relies on mathematical problems that are extremely difficult for conventional computers. RSA and elliptic-curve cryptography (ECC), for example, support key exchange and digital signatures across a broad range of systems. A sufficiently capable quantum computer running the right algorithms could undermine many of these techniques.

That would affect more than the secrecy of a web session. Public-key cryptography helps establish shared secrets, verify identities, sign software and documents, and maintain trust in certificates and other infrastructure. A break in these mechanisms could affect confidentiality and trust at the same time.

The risk is not evenly distributed across all cryptography. PQC migration primarily concerns quantum-vulnerable public-key algorithms. Symmetric encryption, such as AES, has a different risk profile. Organizations should follow current standards and expert guidance rather than assume that every cryptographic component is equally exposed or needs the same replacement.

### The data may need protection for years

The "harvest now, decrypt later" risk is straightforward: someone can collect encrypted data today and retain it until future capabilities make it useful. Data that is sensitive for only a short time is different from intelligence, health records, identity information, or other material that must remain confidential for many years.

This makes the lifetime of the data a key part of prioritization. A system can be worth migrating early even if a quantum attack is not possible today, especially when its data has a long shelf life or the system will take years to replace.

There is a second challenge: cryptography is often buried in dependencies. An organization may know it uses TLS, VPNs, or certificates, but not which algorithms are negotiated, which libraries provide them, or whether an appliance or cloud service can be updated. Embedded systems and long-lived operational technology can be particularly difficult to change.

## What post-quantum cryptography changes

PQC uses mathematical approaches designed to resist attacks from both conventional and quantum computers. NIST finalized its [first three standards in 2024](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards):

- **ML-KEM (FIPS 203)** establishes shared cryptographic keys.
- **ML-DSA (FIPS 204)** provides digital signatures.
- **SLH-DSA (FIPS 205)** provides a hash-based digital-signature option.

These are standards organizations can begin evaluating and adopting now. The right algorithm and implementation depend on the protocol, use case, product support, and applicable requirements. Do not invent a home-grown "quantum-safe" scheme or swap algorithms without checking interoperability and vendor guidance.

The broad federal migration target remains 2035 under [National Security Memorandum 10](https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography). For federal systems outside the National Security Systems (NSS) framework, [Executive Order 14412](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/) and [OMB Memorandum M-26-15](https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf) set an accelerated schedule for high-value assets, high-impact systems, and other priority systems. The milestones are December 31, 2030, for key establishment and December 31, 2031, for digital signatures. NIST's October 2026 [transition report](https://csrc.nist.gov/pubs/ir/8547/final) explains the standards transition that supports those milestones.

NSS follow CNSS Policy 15 and the [NSA's Commercial National Security Algorithm Suite 2.0 (CNSA 2.0) guidance](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF). CNSA 2.0 requirements apply to new NSS acquisitions starting January 1, 2027. Equipment and services that cannot support CNSA 2.0 must be phased out by December 31, 2030, and use of the suite is required by December 31, 2031, subject to applicable exceptions. Federal suppliers should check which requirements apply to their products and contracts. Other organizations can use the milestones to inform their own risk-based planning.

## What organizations can start now

### 1. Build a cryptographic inventory

Find where public-key cryptography is used across applications, infrastructure, devices, and services. Include network protocols, VPNs, public-key infrastructure (PKI), certificates, code signing, identity systems, key-management services, hardware security modules, and third-party products.

Record the system owner, purpose, algorithms and protocols in use, data protected, sensitivity and retention period, dependencies, vendor, and upgrade or replacement path. Start with what you can discover; the first inventory will be incomplete. Assign owners to close the gaps and keep the inventory current.

### 2. Prioritize by risk and migration effort

Use the inventory to decide what moves first. Prioritize systems that protect long-lived sensitive data, expose critical services, establish trust for many other systems, or are difficult to update. Include replacement lead times and vendor support windows: a product that cannot be changed for years may need attention earlier than a service that can be upgraded centrally.

NIST's [migration project](https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc) emphasizes both cryptographic discovery and risk-based planning. The objective is not to label every system "urgent." It is to make the reasoning visible and direct limited engineering time to the systems where delay creates the greatest risk.

### 3. Ask vendors for specific, testable plans

Many organizations depend on software and devices whose cryptography they cannot change directly. [Joint CISA, NSA, and Australian guidance](https://www.cisa.gov/resources-tools/resources/post-quantum-questions-ask-your-vendors) offers vendor-neutral questions to help assess readiness. Ask vendors:

- Which products and services use public-key cryptography, and where?
- Which NIST PQC standards and protocols will they support?
- What are the planned release and support dates?
- How will they test interoperability, performance, and certificate or key-size changes?
- Which products cannot be upgraded, and what is the replacement path?
- How will they maintain security during any transition or hybrid deployment?

Ask for product-specific answers, not just a general statement that a vendor is "quantum-ready." The answers should help you identify unsupported products, upgrade commitments, and supply-chain dependencies.

### 4. Design for crypto agility

Crypto agility is the ability to replace cryptographic algorithms and parameters without redesigning every dependent system. Reduce hard-coded algorithm assumptions, centralize configuration where practical, and make sure certificate, key, and protocol handling can accommodate approved changes.

Agility is not a reason to enable every algorithm or negotiate weaker options. Keep approved choices controlled, test updates in a non-production environment, and verify that systems fail safely rather than silently falling back to vulnerable settings.

### 5. Pilot, test, then scale

Choose a representative service and test the complete path: client and server support, certificates, network appliances, identity systems, monitoring, performance, and vendor dependencies. Some PQC keys and signatures have different sizes and performance characteristics from older algorithms; check the impact on bandwidth, storage, handshakes, and constrained devices.

If a hybrid approach is supported by the relevant standard and vendor, evaluate it as a migration option rather than assuming it is automatically safer. Document what it protects, how it is configured, and how the organization will move to its target state. Keep cryptographic decisions with qualified security and engineering teams.

### 6. Turn the work into a funded roadmap

Give the program an accountable owner. Track inventory coverage, high-risk systems with migration plans, vendor commitments, completed pilots, and systems that need replacement. Revisit priorities as standards, products, and official timelines evolve.

The transition is easier to manage when it is included in normal procurement, architecture reviews, software lifecycles, and capital planning. Waiting for the perfect inventory or a universal vendor solution just pushes the work onto a shorter timeline.

```mermaid
flowchart TD
    A[Discover cryptography] --> B[Inventory systems and dependencies]
    B --> C[Prioritize by data lifetime and business risk]
    C --> D[Plan standards-based migration with vendors]
    D --> E[Pilot and test interoperability]
    E --> F[Deploy in phases and update the inventory]
```

## The practical takeaway

The NSA's call is a useful reminder that cryptographic migration has a long runway, but it should not be mistaken for proof that quantum computers can break today's systems right now. NIST's standards are available; the slow part is discovering where cryptography lives, deciding what to move first, coordinating vendors, and testing changes without disrupting essential services.

Start with three questions: **Where do we use quantum-vulnerable public-key cryptography? Which data must remain confidential the longest? Which systems or vendors will take the longest to change, including devices whose firmware verification may require a hardware replacement?** Those answers are enough to turn an abstract future threat into a prioritized plan that can start this quarter.

## References

- [NSA: Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [Joint industry statement on post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)
- [Sky News: "Do not ignore this": firms told to urgently upgrade encryption over threats](https://news.sky.com/story/ai-latest-do-not-ignore-this-firms-told-to-urgently-upgrade-encryption-over-threats-13619463)
- [CISA: Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
- [NIST: Report Provides Guidelines for Transition to Post-Quantum Cryptography Standards](https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography)
- [NIST IR 8547: Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final)
- [NIST: First Three Finalized Post-Quantum Cryptography Standards](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards)
- [NIST: Post-Quantum Cryptography Project](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [NIST NCCoE: Migration to Post-Quantum Cryptography](https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc)
- [CISA: Post-Quantum Questions to Ask Your Vendors](https://www.cisa.gov/resources-tools/resources/post-quantum-questions-ask-your-vendors)
- [CISA: Preparing for the Post-Quantum Era: A Call to Action](https://www.cisa.gov/resources-tools/resources/preparing-post-quantum-era-call-action)

## Credits

### Quote

- No external quote used.

### Image

- Original AI-generated illustration created for this post.
