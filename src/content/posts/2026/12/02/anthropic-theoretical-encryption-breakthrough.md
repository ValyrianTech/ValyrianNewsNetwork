---
story_id: story_98bb7661
title: Anthropic Finds Theoretical Way to Crack Internet Encryption
date: '2026-12-02T18:44:00Z'
meta_description: Anthropic says its AI found a theoretical method to break lattice-based
  encryption that protects the internet. Experts stress it's not a practical threat.
slug: anthropic-theoretical-encryption-breakthrough
read_time_minutes: 5
word_count: 975
tags:
- Anthropic
- encryption
- cryptography
- post-quantum
- cybersecurity
- United States
categories:
- Technology
- Cybersecurity
style: formal_news
draft: false
---
# Anthropic Finds Theoretical Way to Crack Internet Encryption

Anthropic said its artificial intelligence models have identified a new theoretical method to attack the lattice-based cryptography that underpins much of the internet's security — a genuine mathematical advance that the company and independent experts nonetheless stress poses no immediate danger to today's systems. In a statement released Monday, [Anthropic](https://apnews.com/article/anthropic-encryption-cryptography-lattice-88c9148acb39fb23fc344f0f53cd1596) said the findings "do not have practical, real-world consequences for today's security systems."

The announcement capped days of online speculation that the AI company had discovered a vulnerability capable of rendering modern encryption obsolete. Instead, the results — published in four papers on lattice cryptography — describe an attack that would require a quantum computer of a scale far beyond anything physically possible to build.

## What Was Actually Found

Anthropic released the papers Monday on lattice cryptography, a form of encryption designed to withstand attacks from future quantum computers. Lattice-based methods hide secrets inside high-dimensional mathematical grids, and several such schemes have been standardized by the National Institute of Standards and Technology as the backbone of the coming "post-quantum" transition.

According to [NPR](https://www.npr.org/2026/11/30/nx-s1-6058206/anthropic-ai-lattice-advanced-encryption), which first reported details of the papers, Anthropic's attack would require a quantum computer with at least 2^1000 qubits — a machine demanding far more atoms than exist in the observable universe. The company said it found the results using "unreleased Claude models," a detail that underscores the growing role of frontier AI in mathematical discovery.

The finding only affects lattice-based encryption, not the widely used RSA encryption that secures much of the internet today. NPR also noted that a relatively simple change to other closely related lattice-based methods could protect against the attack.

## An Independent Verdict

A newly formed panel of 21 leading cryptographers — the Cryptography Incident Review Group (CIRG) — reviewed Anthropic's results and published an [initial assessment](https://cirg.org/statements/1/) the same day. The group's verdict was carefully calibrated: the advance is real and significant, but the practical threat is negligible.

"Those earlier attacks are already far beyond practical reach, and the scale of the new attack is galactic," CIRG wrote. "Moreover, the attack requires large-scale quantum computation, which is far more costly to carry out than classical computation of comparable scale."

CIRG described the significance as "asymptotic" — meaning that if the NIST standards were scaled up in a particular way, their quantum security would increase much more slowly than previously believed. Critically, the deployed standards reach higher security by a different mechanism, keeping the technical crux that separates theory from practice firmly intact.

![Paul Smith, chief commercial officer of Anthropic, and Krishna Rao, chief financial officer, react during the closing bell ceremony for the Anthropic IPO at Nasdaq MarketSite, Nov. 19, 2026.](https://newsroom.ap.org/editorial-photos-videos/detail?mediatype=photo&utm_source=apnews&utm_campaign=gallery&itemid=ac2d714dc9b044e4976cc37f0c857502)

## Why It Matters Anyway

The most consequential takeaway is not a security emergency but a confidence signal. Anthropic itself acknowledged that the results "lower our long-term confidence in structured lattices," the mathematical foundation on which both of the major NIST standards rely. That is a striking admission from the very company whose models produced the result.

The finding also illustrates a broader shift: frontier AI is becoming an engine of cryptographic research. Nadim Kobeissi, an applied cryptography researcher who reviewed the findings before publication, called it a "deeply remarkable cryptographic result" that "seems to have been entirely discovered by prompting Claude," according to the AP.

Vinod Vaikuntanathan, a computer scientist at MIT, welcomed the scrutiny. "The people with the biggest possible tools, you know, the best AI models trying to break cryptography should be encouraged," he told NPR. "That is the only thing that would make us trust cryptography more." Asked whether the public should panic about the encryption protecting bank transactions, he was blunt: "Absolutely not. The attack is only relevant in a world where there are quantum computers larger than the Earth or more. It's very, very theoretical."

Still, not everyone is relaxed. Scott Aaronson, a computer scientist at the University of Texas at Austin, said the results point to a potential vulnerability that technology could eventually exploit, given the rapid pace of AI-driven mathematical discovery. "I think we are in a period of enormous volatility for cryptography," he said.

## The Hype Before the Science

The episode is also a case study in how speculation outpaces publication. Researchers who attended a mid-November MIT workshop on lattice frontiers began hearing rumors of a major breakthrough. CIRG posted a placeholder "forthcoming statement" on its website before Anthropic's papers were public, fueling intense online chatter about a possible encryption apocalypse. The reality, when it arrived, was far narrower.

The disclosure process itself drew praise. Anthropic shared drafts of its results with independent cryptographers and the U.S. government before publication — a responsible approach that the broader community largely welcomed, and one that stands in contrast to the rumor-driven atmosphere surrounding the release.

## What to Watch

CIRG expects the attack technique to be refined in the near future; the key open question is whether such improvements will actually reduce the cost of breaking the NIST standards or other practical systems. The group recommended that organizations continue their migration to post-quantum cryptography, choose the highest security level each application can support, and favor hybrid designs that combine schemes built on different mathematical foundations.

Paradoxically, Anthropic's report contains findings that strengthen the case for unstructured-lattice cryptography — a less efficient but potentially more attack-resistant alternative that could diversify the ecosystem of post-quantum defenses. Meanwhile, the episode adds to a pattern: combined with Anthropic's earlier work on cryptographic weaknesses, it signals that AI-produced mathematical results are arriving faster than the security community can absorb them.

For now, the internet's encryption is not broken. But the announcement is a clear reminder that the mathematical assumptions underpinning digital security are being stress-tested as never before — and that the tools doing the testing are increasingly artificial intelligences.

---

*Sources: AP News; NPR; Cryptography Incident Review Group.*
