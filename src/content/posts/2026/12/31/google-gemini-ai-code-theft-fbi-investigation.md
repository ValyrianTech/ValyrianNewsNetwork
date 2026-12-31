---
story_id: story_4a4f5317
title: Hacker Steals Google Gemini Code; FBI Hunts Attacker
date: '2026-12-31T17:28:00Z'
meta_description: Google says a hacker stole code for two Gemini models over Christmas.
  Whether the model weights were taken remains unknown as the FBI investigates.
slug: google-gemini-ai-code-theft-fbi-investigation
read_time_minutes: 6
word_count: 1199
tags:
- Google
- Gemini
- cybersecurity
- AI security
- FBI
- United States
categories:
- Technology
- United States
style: formal_news
draft: false
---
# Hacker Steals Google Gemini Code; FBI Hunts Attacker

A hacker breached a Google cloud testing environment over Christmas and made off with copies of the code behind two of the company's flagship Gemini AI models, an intrusion the FBI is now investigating and that Alphabet has told investors is "material" to its business. The central unanswered question, security experts say, is whether the thief also obtained the models' weights — the numerical parameters that encode an AI system's intelligence — which could allow a replica to be built without Google's safety guardrails.

Google disclosed the breach in a [blog post](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) published December 29, three days after the intrusion. According to the company, the attacker exploited a vulnerability "involving an employee credential" to reach a "standalone cloud testing environment hosting Gemini models" on December 24 and 25, and obtained "copies of code" from versions of two widely available models — Gemini 4 Hydrogen and Gemini 4 Carbon.

## What Google says was — and wasn't — taken

Google said its security teams blocked the attacker's access to the testing environment. The company reported "no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data," and said it had "seen no indication that the perpetrator accessed our other models — including our unreleased, next-generation offerings." Products and operations continue to operate normally, Google said.

What the company has declined to clarify is whether the stolen material included the models' weights. That distinction — between source code and weights — is the crux of the story. As [the Guardian](https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas) reported, "copies of code" could mean either the numerical parameters that underpin how a model functions, or the actual code used to train and fine-tune the models, and the two carry different risks.

"The latter would ultimately mean an attacker could have had access to Google's IP in understanding how they build and train their frontier models," said Heidy Khlaaf, chief scientist at the AI Now Institute. "If they were able to obtain the full model weights, it would potentially allow them to deploy and fine-tune the model itself."

Google introduced Gemini 4 Carbon in October, billing it as its most powerful AI model, with advanced capabilities in cybersecurity, software development and scientific reasoning. Carbon and the smaller, cheaper Hydrogen were released to the public in November.

## Why the weights question matters

If the weights were stolen, an attacker could theoretically run a copy of Gemini without the safety filters Google relies on to prevent severe misuse — and Google's own safety documentation suggests the stakes could be high. According to [ABC News](https://www.abc.net.au/news/2026-12-30/stolen-google-gemini-ai-hydrogen-carbon-codes-warning/107545856), a Google DeepMind safety report released alongside Carbon warned that, absent its added "out-of-model" safeguards, the model could give "low to medium-resourced actors" enough help in developing a biological weapon to create "additional expected harm at a severe scale," along with similar warnings about "high impact cyber attacks."

"An unguarded model is a dangerous beast," Toby Walsh, chief scientist at the UNSW AI Institute, told the ABC. "The hack highlights the fundamental problem of building AI models with these dangerous capabilities that are protected by guardrails that often can be defeated."

Rebecca Johnson, an AI safety specialist at the University of Sydney who previously worked at Google, told the ABC that Google had been "quite specific about what it believes wasn't compromised" but "remarkably unspecific about what actually was compromised." She added: "I would like to know whether Google is unable, or unwilling, to tell us whether the weights were stolen."

Walsh said it was "highly likely" the weights were taken, given they were "arguably the most valuable item." A person familiar with the incident told the Financial Times that reconstructing the two Gemini models from the stolen code alone would be difficult, according to a [Newsmax](https://www.yahoo.com/news/us/articles/fbi-probes-theft-googles-gemini-210307748.html) report citing the FT.

## A rare SEC filing — with an unanswered question

The disclosure to investors came via a Form 8-K filed under Item 1.05, a Securities and Exchange Commission provision reserved for cybersecurity incidents a company has determined to be material to investors. [CNBC](https://www.cnbc.com/2026/12/30/google-says-the-gemini-hack-was-material-it-hasnt-said-why.html) noted that Alphabet did not outline financial or operational impact in the filing, leaving observers to infer the basis for its materiality decision.

"They don't list it as operational impact, and they don't list it as financial impact, and so we are left unknowing what the materiality is," Erez Liebermann, a partner at Debevoise & Plimpton, told CNBC. "The theft of source code for the models here could create real reputational damage."

Under SEC rules adopted in 2023, publicly traded companies generally have four business days to report an incident once they determine it is material. CNBC reported that Alphabet's use of the formal route may signal what's to come in 2027, following a year of relentless AI-powered hacking. The filing marked a rare step for Google after a cyberattack, though not without precedent: the company used a similar disclosure after the 2010 "Aurora" cyberattack originating in China.

## The investigation and the broader pattern

The FBI is investigating the theft and Google is cooperating, though the bureau declined to confirm the probe publicly. "The FBI neither confirms nor denies the existence of an investigation and declines to comment further," the agency told the Financial Times, according to Newsmax. No attacker has been publicly identified.

Speculation has focused on foreign actors. "One has to be suspicious that it was a foreign, likely Chinese, hacker looking to build competing models," Walsh told the ABC. Cynthia Kaiser, a former deputy assistant director of the FBI's cyber division, told the FT that China and Russia were potential recipients of stolen technology, asking: "Why spend years and billions of dollars developing a technology when you can steal it?" No foreign-government involvement has been confirmed.

Google framed the incident within a wider pattern, saying it had seen "a number of attempts to access, distill, or exfiltrate code of AI models from Google and other AI companies." Multiple experts described this as the first publicly disclosed theft of AI model code from a major frontier lab. Isaac Evans, co-founder and chief executive of software security firm Semgrep, told the Guardian that may simply be because "Google's excellence at security means they might be more likely to detect a leak like this than other players."

The breach lands amid a year of escalating AI-enabled hacking. Other recent victims cited by the Guardian include the UK's Department for Work and Pensions, state unemployment insurance systems in the US, and Australian retailer Woolworths. The FBI warned in November that an AI system called Artex was being used by hackers "with minimal technical expertise" to launch attacks against numerous targets at once.

## What to watch

Whether the stolen material included model weights remains the pivotal open question, and Google has so far declined to answer it. Also unresolved: who was behind the intrusion, whether the FBI's investigation yields an attribution, and whether other frontier AI labs face similar public disclosures. For investors and policymakers, the episode has already established one precedent — that the theft of AI intellectual property can cross into territory a company deems material to its shareholders, and that the public may learn of it before learning what was actually lost.
