---
header:
  overlay_color: "#00f"
  overlay_filter: "0.5"
  overlay_image: /images/blueprints.jpg
  og_image: /images/musings-card.jpg
  actions:
    - label: "See All Musings"
      url: /musings.html
tagline: "How Immunity Became Privilege"
title: "Musings of a Trust Architect: The Corruption of Permissionless"
author: "Christopher Allen"
excerpt_separator: "<!--more-->"
classes:
  - wide
categories:
  - Musings
tags:
  - Commons
  - Identity
image: https://raw.githubusercontent.com/BlockchainCommons/www.blockchaincommons.com/master/images/musings.png
---

I recently attended IETF 127 in San Francisco. It was the usual mix of larger talks and hallway discussions that makes the conference great. But what increasingly strikes me is the disconnect between those two. The hallway talks are often about the architectural topics such as decentralization that I feel are crucial to design, while the big talks ... are not.

I faced this problem personally a few years ago when Blockchain Commons submitted its first iteration of a problem statement on hashed elision architectures (updated in a largely rewritten version [just the other week](https://datatracker.ietf.org/doc/html/draft-appelcline-hashed-elision-01)). We were told there was no demand, that perhaps it would be appropriate for IRTF, the research arm of IETF, but not for IETF proper.

No demand for architecture? That's not just a problem but a major gap at IETF. And I think it doesn't match the actual desires of the membership. At one meeting this year, I saw people literally lining up at the microphone to talk about privacy, but despite all the interest they were denied a working group. It was another architectural concern that was ignored.

It's not that there's no demand, it's just that demand doesn't fit into the IETF's procedures. And that's going to become an increasing problem as AI is able to discover exploits more and more quickly. We're right now seeing the brittleness of our infrastructure with Microsoft, banks, and the whole US airspace all going down in recent weeks. The current consensus is that it's not due to exploits per se, but hasty patches to combat potential exploits. Unfortunately, that shows off how janky the structure we're trying to patch is. Because there wasn't enough architecture from the start.

When I write these "Musings of a Trust Architect", the topic of "Trust" is crucial. It's what's near and dear to my heart as an identity pundit. But the "Architecture" is as least as important because that's about doing the strategic work to lay a strong foundation before we get to the tactics of an individual protocol.

Unfortunately, that architecture is often neglected, which also results in it being  misunderstood. When there's no understanding (and no consensus), we end up missing a crucial first step in creating our blueprints of design.

Sadly, one of the architectures that has grown increasingly misunderstood over the years is that of "permissionless" designs, which is what I want to talk about specifically today.

## The Definition of Permissionless

The word "permissionless" has a clear meaning: you don't have to ask anyone for permission. Most modern definitions either talk about DeFi or blockchains, but Kelsie Nabben and Michael Zargham offered a more general definition for the Internet Policy Review:

> "A technosocial system is deemed permissionless if it is possible to participate in the use, development, and governance of that system or infrastructure **without requiring permission from an authority, by adhering to publicly stated procedures**."[^Nabben2022]

The condition of entry is compliance with a **published rule**, not the judgment of a **person**.

Unfortunately the ideal of permissionless systems has been attacked from two directions: permissionless systems are being converted to permissioned systems and the word itself is being redefined in an Orwellian way.

## The Word & Its Corruption

The idea of permissionless was baked into the design of the internet from the start. Erik Huizer defined the 'net in 1994 as "a loosely‐organized international collaboration of autonomous, interconnected networks that supports host-to-host communication through voluntary adherence to open protocols and procedures defined by Internet standards."[^RFC1603]

Almost every part of that description is important to the definition of permissionless: the organization is loose, and the adherence is voluntary. Most importantly, people get to interact by adhering to existing protocols (standards), not through an authority's agreement. That's the Nabben & Zargham definition of permissionless!

This is part-and-parcel of the "end-to-end design" of the internet, which separates out data transfer from application functionality[^Rethinking2001]. As Barbara van Schewick explains[^vanSchewick2007], it makes the internet application-blind: anyone can create a new application without permission as long as they follow the basic internet protocols.

Twenty years later, the newest buzz-phrase was "permissionless innovation" and that's where the word started to become corrupted. Huizer returned to discuss it in a 2015 essay called "Permissionless Innovation, Cornerstone of a Successful Internet"[^Huizer2015], and he of course got it right. He credited the phrase to Vint Cerf, the "'father' of the internet" and noted that "anyone with an idea and dedication can start providing a service". The innovation is permissionless because there are "no restrictions or impediments".

Unfortunately the corruption was already setting in, starting a year earlier in _Permissionless Innovation: The Continuing Case for Comprehensive Technological Freedom_ by Adam Thierer, who wrote:

> "experimentation with new technologies and business models should generally be permitted by default. Unless a compelling case can be made that a new invention will bring serious harm to society, innovation should be allowed to continue unabated and problems, if they develop at all, can be addressed later."[^Thierer2014]

Though it sounds positive, Thierer is actually talking to a regulator, claiming that they can block innovation, but saying that they _really shouldn't_. That's not permissionless; it's permissioned in a permissive way.

We can go to some even older vocabulary to better understand the distinction. In 1913, Wesley Hohfeld laid out an attractive set of eight legal relationships[^Hohfeld1913]: rights, privileges, powers, immunities, no-rights, duties, disabilities, and liabilities. He also noted that "the term 'rights' tends to be used indiscriminately to cover what in a given case may be a privilege, a power, or an immunity, rather than a right in the strictest sense" and backs that up with a number of other writings that highlight the same ambiguity.

One hundred years later, that ambiguity might explain Huizer and Thierer's disagreement over the term "permissionless innovation".

What Huizer describes is what Hohfeld calls an **immunity**: "one's freedom from the legal power or 'control' of another". It's what makes people genuine peers in peer-to-peer systems.

Thierer instead may be describing what Hohfeld calls a **privilege**. Hohfeld mainly defines it as a right that's the opposite of a duty (e.g., something you're not required to do), but more widely it tends to be defined as a right given to certain people or given to certain offices. In other words, it's a permission granted to a petitioner, and that means it can be given or taken away at an authority's whim.

> *A privilege that has never been withdrawn looks exactly like an immunity, right up until the day it doesn't.*

For a decade, we argued for permissionlessness and won real concessions from regulators. But we adopted the corrupted Thierer version of "permissionless innovation" as though it were the open Cerf version. A true permissionless system allows interaction through immunity, not by privilege. It makes you a _peer_, not a _petitioner_. 

That's what we need to get back to.

## How TLS Became a Privilege

I co-authored TLS 1.0. It incorporated a certificate authority (CA) system, which created trust lists of web sites. 

Before CAs, web sites were an immunity: as long as your web server followed the protocols, you were allowed on the World Wide Web.

Afterward, they became a privilege. If you needed transport encryption, you had to prove your right to exist to a CA, which often required arcane certification through companies such as Dun & Bradstreet.

The CAs solved a genuine problem. With what we knew in 1996, I would build it again. But what we didn't understand was that we'd changed the ability to be trusted online from something an individual could choose (by following protocols) to something that was granted.

That's why this argument about creating permissionless architectures is important to me, and how I'm very familiar with the problems it can cause.

## The Rise & Fall of the Internet

The early internet was all about immunity. But we've spent the last decades converting those immunities to privileges. 

**Domain Names.** IANA in 1988 was essentially Jon Postel keeping a list. Technically, he was an authority, but realistically he added everyone to the list. By 1999, it was ICANN, with an accreditation regime for registrars and a contractual relationship with everyone who wanted to be findable. De facto immunity became privilege, and a domain name became something that could be taken from you. But it made sense, because the Jon Postel algorithm didn't scale.

**Trust.** The CA system is all about trust changing from an immunity to a privilege. Anyone who followed the protocols was trusted in the early internet, but then the CAs became the arbiters. 

**Software Distribution.** The web let anyone publish their software. Smart phones replaced that with two app stores, each with a review process. Publishing became a petition, and the people it was a petitioning were reasonable most of the time ...  which is the whole difficulty.

In each case, a capacity that belonged to anyone who could meet a public standard became a permission held by an authority.

It doesn't have to be this way. Four years ago, I wrote about **Progressive Trust**, an idea I first proposed in 2004: trust built gradually through interaction rather than by consulting a registry "to determine who is a trusted issuer," which I argued "supports each party's autonomy and agency."[^Allen2022] I thought I was making a cryptographic argument, but I was actually making an argument about replacing privilege with immunity; I just didn't have the vocabulary at the time to say so.

We could do similar for any of the transitions that I've outlined here.

## The Privilege of Identity

As I wrote in 2016, "Digital identities are owned by CAs, domain registrars, and individual sites, and then rented to users or revoked at any time." [^Allen2016] Yes, modern, centralized identity is a privilege granted to us by Google or Facebook. Unfortunately, we're repeating that failure in the newest generation of decentralized digital identity.

The European Union is requiring every member state to offer a digital identity wallet to its citizens, residents, and businesses, and the eIDAS 2.0 architecture runs on trust lists: machine-readable registries of accredited wallet providers and relying parties. 

A trust list is an authority with a list. Off it, you cannot transact. The operator therefore holds an admission power with no appeal and, unlike a protocol, no fork. Most of us who pushed back on this architecture, myself included, pushed back on privacy: on the unlinkability its chosen primitives cannot deliver.[^EUDICrypto2024]

The internet has been a long road back from its peer-to-peer ideals toward centralized control, and we're continuing to walk that path today, even when we've learned of the dangers.

## The Core Question

Today we must ask a single core question of any  technology: _do the people using it hold their standing as an immunity or as a privilege? Are they peers or petitioners?_

If the answer is that the operator has committed not to revoke, or the registry publishes a fair admission policy, or the authority has agreed to act proportionately, use of the technology is a _privilege_. It may work for years. It may work beautifully. But it only lasts until the person holding the lever decides to act differently.

If the answer is that there is nobody positioned to revoke because participation is conditioned on a published rule anyone can meet and anyone can verify, that is an _immunity_. It is harder and slower to build, but it will survive someone deciding they would rather you didn't use the system.

This is the sort of decision that has to be architected from the beginning as a requirement. If we do so, we create a long-term system that's not dependent upon the whims of its current operator but instead the rules set out by its designers.

This ultimately creates a commons architecture that is potentially self-regenerative, which must be one of our goals in an era where the vulnerability of the designs of the last few decades is becoming painfully obvious. That's  one of the goals of self-sovereignty and our [independence and openness principles](https://developer.blockchaincommons.com/principles/) at Blockchain Commons. 

It can all start with one word, and the architectural design that that word demands. A word like "permissionless".

If we can understand it correctly.

## Citations

[^Thierer2014]: ***Permissionless Innovation: The Continuing Case for Comprehensive Technological Freedom*** (2014). [Book]. *Thierer, Adam.* Mercatus Center at George Mason University. See also "Why Permissionless Innovation Matters," Technology Liberation Front. Retrieved 2026-08-20 from: <https://medium.com/tech-liberation/why-permissionless-innovation-matters-257e3d605b63>

    > experimentation with new technologies and business models should generally be permitted by default. Unless a compelling case can be made that a new invention will bring serious harm to society, innovation should be allowed to continue unabated and problems, if they develop at all, can be addressed later.

[^Huizer2015]: ***Permissionless Innovation, Cornerstone of a Successful Internet*** (2015). [Paper]. *Huizer, Erik.* Internet Society, March 2015. Attributes the phrase to Vint Cerf; grounds it in RFC 1602 and 1603 (1994). Retrieved 2026-08-20 from: <https://www.internetsociety.org/wp-content/uploads/2017/08/huizer-permissionless-innovation-1.pdf>

    > a loosely-organized international collaboration of autonomous, interconnected networks … voluntary adherence to open protocols and procedures defined by Internet standards

[^Rethinking2001]: ***Rethinking the Design of the Internet: TheEnd-to-End Arguments vs. the Brave NewWorld*** (2001). [Paper]. *Blumenthal, Marjory S. & Clark, David C.* <https://dl.acm.org/doi/epdf/10.1145/383034.383037>

[^RFC1603]: ***RFC 1603: IETF Working Group Guidelines and Procedures*** (1994). [RFC]. *Huizer, E. & Crocker, D.* IETF. Outdated discussion of IETF procedures, including an early definition of the internet. <https://www.rfc-editor.org/info/rfc1603/>

[^vanSchewick2007]: ***Network Neutrality and the Economics of an Information Superhighway*** (2007). [Article]. *Frischmann, Brett M. & van Schewick, Barbara.* See Footnote 3, expanded upon in Architecture and Innovation: The Role of the End-to-End Arguments in the Original Internet, pages 87-129. <https://law.stanford.edu/wp-content/uploads/sites/default/files/publication/258720/doc/slspublic/Schewick.pdf>

[^Nabben2022]: ***Permissionlessness*** (2022). [Glossary entry]. *Nabben, Kelsie & Zargham, Michael.* Internet Policy Review 11(2), 11 April 2022. Retrieved 2026-08-20 from: <https://policyreview.info/glossary/permissionlessness>

    > A technosocial system is deemed permissionless if it is possible to participate in the use, development, and governance of that system or infrastructure without requiring permission from an authority, by adhering to publicly stated procedures.

[^Hohfeld1913]: ***Some Fundamental Legal Conceptions as Applied in Judicial Reasoning*** (1913). [Article]. *Hohfeld, Wesley Newcomb.* Yale Law Journal 23(1): 16–59; extended in 26 (1917). Retrieved 2026-08-20 from: <https://www.jstor.org/stable/785533>

    > a privilege is the opposite of a duty, and the correlative of a "no-right" … an immunity is one's freedom from the legal power or "control" of another.

[^Allen2016]: ***The Path to Self-Sovereign Identity*** (2016). [Article]. *Allen, Christopher.* Life With Alacrity, 26 April 2016. Retrieved 2026-08-20 from: <https://www.lifewithalacrity.com/article/the-path-to-self-soverereign-identity/>

    > owned by CAs, domain registrars, and individual sites, and then rented to users or revoked at any time

[^EUDICrypto2024]: ***Cryptographers' Feedback on the EU Digital Identity's ARF*** (2024). [GitHub discussion]. *Baum, Blazy, Camenisch, Hoepman, Lehmann, Lysyanskaya, Mayrhofer, Montgomery, Nguyen, Preneel, shelat, Slamanig, Tessaro, Thomsen, Troncoso, et al.* Discussion #211, 19 June 2024. Retrieved 2026-08-20 from: <https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/discussions/211>

    > we do not see a way to fix the proposed solution to meet all privacy features … a larger redesign is in order.

[^Allen2022]: ***Musings of a Trust Architect: Progressive Trust*** (2022). [Article]. *Allen, Christopher.* Blockchain Commons, 13 December 2022. Retrieved 2026-08-20 from: <https://www.blockchaincommons.com/musings/musings-progressive-trust/>
