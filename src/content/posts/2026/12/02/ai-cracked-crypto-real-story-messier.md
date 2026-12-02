---
story_id: story_e441029e
title: AI May Have Cracked Crypto. The Real Story Is Messier
date: '2026-12-02T06:51:02Z'
meta_description: Experts warn an AI breakthrough may threaten global encryption,
  but the earliest claims were overstated and one key RSA rumor has been debunked.
slug: ai-cracked-crypto-real-story-messier
read_time_minutes: 6
word_count: 1142
tags:
- cryptography
- artificial intelligence
- encryption
- RSA
- cybersecurity
- International
categories:
- Technology
- Science
style: formal_news
draft: false
---
# AI May Have Cracked Crypto. The Real Story Is Messier

For a few tense days in late November, the internet appeared to face a doomsday scenario: that frontier artificial-intelligence labs had quietly broken the cryptographic math protecting bank transfers, government secrets and private messages. The reality, according to researchers, is both less apocalyptic and more consequential than the headlines suggested.

The alarm began with a Guardian exclusive on 28 November, which reported that AI companies might be 'sitting on bombshell revelations that could disrupt a cornerstone of security for banks and governments in as soon as a few months.' The article, by global technology reporter Aisha Down, cited leading experts who believed that recent advances in mathematical reasoning pointed to a breakthrough in the decades-old problem underpinning much of the world's encryption.

But within days, the picture had fractured. The most specific rumor — that AI had cracked RSA, the public-key algorithm that secures everything from HTTPS websites to digital signatures — was publicly debunked. What remained was a murkier and arguably more important signal: that AI is now solving mathematical problems once thought to be generations away, and that the cryptography implications, whatever they turn out to be, are arriving faster than the world has prepared for.

## What Actually Triggered the Alarm

The story's epicenter was Scott Aaronson, a theoretical computer scientist at the University of Texas at Austin. In a widely shared blog post titled with four repetitions of an expletive, [Aaronson wrote](https://scottaaronson.blog/?p=10379) that he was virtually certain, from multiple reliable sources, that the AI labs were now sitting on one or more bombshells in cryptography.

Crucially, he hedged almost immediately. I do not wish to be responsible for spreading unverified rumors, he wrote, adding that he felt much, much less confident about the specific nature of those bombshells and worried that exact statements of what was done may have been mangled in a game of Telephone.

Aaronson's post came amid what some mathematicians had begun calling the Mathocalypse — a wave of late-2026 announcements from OpenAI and Anthropic claiming proofs of major open problems, including the Riemann Hypothesis, the separation VP != VNP, and the exact exponent of matrix multiplication. While abstract, those results convinced many experts that AI had crossed a threshold in mathematical discovery.

The people who thought AI could not do any interesting maths are definitely wrong at this stage, and so it is no longer clear where the limit is, Steven Murdoch, a professor of computer science at University College London, told the Guardian.

The leap from abstract math to broken encryption is where matters grew speculative. RSA and similar public-key systems rest on the assumed difficulty of factoring large numbers. A fast factoring method would, in theory, collapse a vast swath of deployed security. As Cybernews [reported](https://cybernews.com/ai-news/anthropic-openai-encryption/), Charles Guilleme, chief technology officer at the digital-asset security firm Ledger, said that factoring large numbers in polynomial time would simply break RSA.

## The RSA Rumor Gets Debunked

Then came the correction. On 30 November, the security researcher Nadim Kobeissi obtained a copy of the cryptanalysis paper Anthropic was preparing to publish — and threw cold water on the most alarming interpretation.

Yes, there is a result. Yes, it is very significant, [ForkLog quoted Kobeissi as saying](https://forklog.com/en/cryptographer-debunks-rumors-of-ai-cracking-rsa-encryption/). But, he added, the result does not concern RSA; I think it is okay to defuse that rumor since it was silly to begin with.

Kobeissi said the result appeared to have been entirely discovered by prompting Claude, Anthropic's AI model, and added a note aimed at calming markets: the finding will not affect major cryptocurrencies like Bitcoin or Ethereum in their current form.

The debunk mattered. It separated a genuine cryptographic advance from a sensationalized narrative that had traveled far beyond the evidence. Aaronson himself later observed that social media users and the media had distorted the meaning of his posts, noting that the potential breakthrough will not pose an immediate threat to any existing cryptosystems, according to ForkLog.

## Why the Warnings Still Stand

Yet experts stressed that debunking the RSA rumor does not close the story. Even a narrower cryptanalytic result — one unrelated to the exact scheme securing credit cards — would signal that AI can accelerate discovery in fields that govern digital security, compressing timelines that governments and banks had assumed were measured in years.

Governments and technology companies have been preparing for a post-quantum migration, moving to stronger encryption resistant to quantum attack, with a target around 2032. Murdoch noted that schedule was probably going to be missed even before AI entered the picture. AI-driven advances, he suggested, could pull the threat forward — by months, or a year or two — upending the migration timetable.

Alan Woodward, a professor of computer science at the University of Surrey, cautioned against expecting instant chaos, deeming it unlikely that any discovery would undo encryption by the end of the week. Real-world exploitation, he said, faces technical hurdles. But he warned that readiness would determine who weathers the transition. The ones that are agile and can change quickly will be safe. The ones that are the laggards could get caught out.

The concern has reached the highest levels of finance. Andrew Bailey, governor of the Bank of England, said companies such as OpenAI and Anthropic [should be cautious about releasing new models](https://www.ft.com/content/450920b9-82b8-4a66-960b-5740aa7f94ae) to the public.

## The Deeper Question

Beneath the encryption drama lies a more unsettling theme: the incentive structure of the AI labs themselves. No company has confirmed a cryptographic breakthrough. Yet, as Cybernews noted, the labs would benefit from a narrative of extremely dangerous AI that justifies self-policing by the firms that build it — a point sharpened by reports that employees at OpenAI and Anthropic believe some unreleased models are too powerful to release safely.

Aaronson, for his part, repeatedly insisted that the cryptography thread should not eclipse the larger intellectual story. I do not want the cryptography part of the story to overshadow the intellectual enormity of what is happening, he wrote. We have never seen a period like this. I am trying to face the reality of what is happening.

## What to Watch

Several questions remain open. The full details of Anthropic's result were expected within days of Kobeissi's disclosure, and it remains unclear whether any lab holds a separate, RSA-relevant finding — or whether AI has instead proved that certain codes are harder to break than feared, which would make systems safer.

What is no longer in doubt is the pace. Whether or not a cryptographic bombshell is confirmed, the episode has demonstrated that AI can now pose, and rapidly advance, questions at the foundation of global security. For banks, spy agencies and anyone whose secrets travel across the internet, the lesson is less about a single breakthrough than about velocity: the timetable for defending against one has almost certainly gotten shorter.
