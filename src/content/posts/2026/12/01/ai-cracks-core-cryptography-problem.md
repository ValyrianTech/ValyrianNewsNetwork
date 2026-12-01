---
story_id: story_6793cccc
title: AI Cracks a Core Cryptography Problem
date: '2026-12-01T06:55:00Z'
meta_description: Anthropic says its AI found a theoretical way to break post-quantum
  lattice encryption, raising fears about global financial and government security.
slug: ai-cracks-core-cryptography-problem
read_time_minutes: 5
word_count: 968
tags:
- cryptography
- artificial intelligence
- Anthropic
- cybersecurity
- post-quantum
- International
categories:
- Technology
- Cybersecurity
style: formal_news
draft: false
---
# AI Cracks a Core Cryptography Problem

Anthropic said its artificial intelligence models have discovered a theoretical way to break a powerful class of encryption designed to withstand future quantum computers — a result that sent a brief shudder through financial markets and reignited a global debate about how quickly AI is eroding the foundations of digital security.

The company [said](https://apnews.com/article/anthropic-encryption-cryptography-lattice-88c9148acb39fb23fc344f0f53cd1596) on Monday that it had released four papers on lattice cryptography, the mathematical backbone of the so-called post-quantum encryption standards that the U.S. National Institute of Standards and Technology (NIST) finalized in 2024. Crucially, Anthropic and outside experts stressed that the findings pose no imminent danger to currently deployed systems.

## What Anthropic Found

Lattice-based cryptography is widely viewed as the leading candidate to replace older schemes such as RSA and elliptic-curve encryption — the kind of math that protects everything from bank transfers and diplomatic cables to private messages — should quantum computers one day become powerful enough to break them.

According to [The Guardian](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers), the new algorithm affects the ML-KEM and ML-DSA standards promoted by NIST and now widely used. The paper's finding, if confirmed, would call into question the long-term safety of those standards — but it is unlikely to cause immediate chaos, because what appears to have been discovered is a quantum algorithm that would require a quantum computer to execute.

“The results do not have practical, real-world consequences for today's security systems,” Anthropic said in a post on X. The company added that it tested whether the method could be extended to pose a practical threat to widely deployed security schemes, and found that it could not. Anthropic said it made the discovery using “unreleased Claude models,” and that the algorithm “will still be difficult to deploy.”

## From Rumor to Reality

The announcement capped a turbulent week that began with rumor rather than peer review. On 27 November, the theoretical computer scientist Scott Aaronson wrote on his blog that there were “well-attested rumours” that powerful AI models had “broken ground on decades-old maths problems related to how the world encodes secret information.”

The [Guardian reported](https://www.theguardian.com/technology/2026/nov/28/ai-artificial-intelligence-encryption-global-chaos) that AI companies might be “sitting on 'bombshell' revelations” that could disrupt a cornerstone of security for banks and governments within months. Aaronson cautioned even then that any breakthrough “will not lead to imminent danger for any currently deployed cryptosystems.”

The speculation intensified when the Cryptography Incident Review Group — a recently formed body of leading cryptographers from MIT, Stanford and other institutions — posted a placeholder link for a “forthcoming statement,” helping to fuel online chatter about Anthropic's plans. Once the company published its papers, the group said the findings showed the importance of continued collaboration with AI labs. “This collaboration should be part of a broader investment in cryptanalysis and in the design of more resilient cryptographic systems,” it said.

## Why It Matters

The immediate practical risk is low, but the strategic implications are significant. The world had been preparing for the quantum-computing threat on a roughly 2032-or-later horizon — and already running behind schedule. The fear now is that AI could compress that timeline dramatically by finding mathematical shortcuts, forcing banks, governments and cloud providers to re-engineer their defenses far sooner than planned.

Steven Murdoch, a professor of computer science at University College London, told the Guardian that the quantum-resistant encryption transition was targeted around 2032 and was “probably going to be missed.” AI's rapid advances in mathematics, he suggested, could bring impact in months to a year or two instead — upending the global security transition.

Market reaction was swift but short-lived. According to ZeroHedge, Bitcoin briefly hit a panic low around $58,000 on fears that AI had “broken encryption,” then recovered once Anthropic released its papers clarifying that nothing currently deployed had been compromised. Bitcoin and Ethereum are structurally unaffected, because those networks secure wallets with elliptic-curve signatures, not lattices.

The episode also deepened a debate over disclosure. Andrew Bailey, the governor of the Bank of England, publicly urged OpenAI, Anthropic and other AI leaders to be highly cautious when releasing more capable models, according to the Guardian. Anthropic, meanwhile, separately announced it would delay development of its next model by at least six weeks to reduce potential safety risks — a self-imposed pause its chief executive, Dario Amodei, described as “very substantial.”

## The Reality Check

Experts were careful to separate a genuine mathematical advance from a global security collapse. Alan Woodward, a professor of computer science at the University of Surrey, told the Guardian that even a real breakthrough would require rigorous human verification and faces technical barriers before becoming a large-scale practical attack — it won't unravel global encryption “before this weekend.”

But Woodward also warned that the trend is irreversible. Agile institutions that can adopt new cryptographic standards quickly will cope, he suggested, while slower-moving organizations “could get caught out.”

Aaronson struck a similar note of measured alarm. “We don't know what else might come,” he told the Guardian, adding that if a classical algorithm to break RSA exists, “I think it's almost certain that AI will be the thing that discovers it.” So far, RSA — a far more widely deployed standard — remains untouched.

## What to Watch

The coming weeks will test how quickly the cryptographic community can independently verify Anthropic's results and determine whether the lattice attacks can be translated into practical tools. The company's use of unreleased models also sharpens a broader question: whether frontier labs should disclose — or withhold — capability breakthroughs given their dual-use risk.

For now, the consensus among cryptographers is that deployed systems remain intact, lattice attacks are hard to operationalize, and the major cryptocurrencies are unaffected. The deeper message is that the timeline for securing the world's digital secrets may be shorter — and more unpredictable — than anyone planned for.
