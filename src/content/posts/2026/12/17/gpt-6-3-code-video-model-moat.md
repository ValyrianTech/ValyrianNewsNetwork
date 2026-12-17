---
story_id: story_a89e4429
title: GPT-6.3 Makes Video With Code, Testing Video-Model Moats
date: '2026-12-17T06:25:00Z'
meta_description: OpenAI's GPT-6.3 Astra produced viral video by coding Blender, not
  calling a video API. Does that erode the moat for dedicated video models?
slug: gpt-6-3-code-video-model-moat
read_time_minutes: 6
word_count: 1169
tags:
- GPT-6.3 Astra
- OpenAI
- video generation
- AI video
- Blender
- International
categories:
- Technology
- Asia
style: formal_news
draft: false
---
# GPT-6.3 Makes Video With Code, Testing Video-Model Moats

OpenAI's GPT-6.3 Astra, released on December 11, can produce finished video not by calling a text-to-video model but by writing code that drives 3D software such as Blender. The demonstrations have circulated widely in China and prompted one of the country's best-known game producers to call the capability "devastatingly beyond belief" — a rendering of the Chinese phrase 惨绝人寰 — and to ask how much of a competitive "moat" remains for dedicated video-generation models, according to [The Paper](https://www.thepaper.cn/newsDetail_forward_34697407).

It is a question made sharper by timing: OpenAI's video product, Sora, has been wound down this year, so the viral video came not from a dedicated video generator but from a general-purpose coding model.

## What the model actually did

GPT-6.3 Astra takes audio and video in and outputs text, including code. To make a film it programmatically builds geometry, animation and camera paths in a 3D application, then renders the result — a procedurally generated video rather than a diffusion model synthesising frames directly.

Feng Ji (冯骥), founder and CEO of Game Science and producer of *Black Myth: Wukong*, attached a 53-minute single-shot animated short, 《差一点》 ("Almost"), made in the model's Ultra tier. Per [IT之家](https://www.ithome.com/1/041/099.htm), the film saw GPT-6.3 write code to control Blender, generate procedural 3D animation and synthesise original music, with no dialogue or narration. Feng said it was "one-shot wish generation, with no feedback and no second edits," and stressed that "no external text-to-video API was called in the entire film."

Other demonstrations followed. A creator known as 数字生命卡兹克 produced a 92.5-second, 2,220-frame native-4K reconstruction of the Old Summer Palace (Yuanmingyuan), drawing on more than 300 historical documents and consuming roughly 3 billion tokens and 24 hours of compute. Cheetah Mobile CEO Fu Sheng used GPT-6.3 to build a 5-versus-5 web-game prototype modelled on *Honor of Kings* in about 20 minutes. OpenAI developer-experience team member Thomas Ricouard rebuilt London's Crystal Palace, spending about four hours building the scene and more than ten rendering it in 4K, intervening only once.

On the perception front, Angry Miao founder and former Meizu CMO Li Nan reported that GPT-6.3 could infer typed text from the sounds of keyboard keys clicking — an audio capability the model picked up natively, per [IT之家](https://www.ithome.com/1/043/143.htm). Li said the model could not fully reproduce the original text but matched most of it, and suggested that silent keyboards might be needed. A separate test, reported by The Paper, had the model guess written characters from video of a pen's tail moving, though some users said it needed the reasoning-intensity setting turned up.

## The reaction, and the rebuttal

Feng's post went viral on December 12. "I thought my emotions toward AI were quite stable," he wrote in text carried by [Guancha](https://www.guancha.cn/GongYe·KeJi/2026_12_13_912226.shtml). "But today, after seeing this wave of GPT-6.3 Astra wish tests, it is still hard to stay entirely calm." He added: "Even just watching the process output as it works is a dimensionality-reduction attack. If I must find a word for this feeling, the first word that leaps to mind is — devastatingly beyond belief" — a rendering of the Chinese phrase 惨绝人寰.

He warned that "the real big shock has far from begun," and argued that "what is truly scarce is the frontier model and the compute behind it, not the ability of people to use AI." Anyone hoping that access to a state-of-the-art model will confer lasting competitiveness they never had, he wrote, is "basically labouring under a hallucination."

Not everyone reads the demonstrations as a death knell for purpose-built video models. Han Sirui (韩斯睿), an assistant professor at HKUST and head of the LLM division at Hong Kong's Generative AI R&D Centre, told The Paper that GPT can build a game-like world and re-render it on demand, while video-generation models produce a clip directly from a description. GPT writes camera paths and object motion into code, and keeps a 3D project file that can be "re-shot" from another angle. But realistic detail, Han argued, is constrained by the 3D engine's expressiveness, not by coding skill — so "in terms of artistic visual effects, GPT still has a long way to go."

Wang Yiwei (王益为), chief operating officer of Metaso, was blunter about where competitive advantage still sits: "The competitive moat has basically not changed — one is quality (the video effect), one is cost." He noted that MiniMax's H3 model has been priced down to about one fen per second.

## Where the cost tilts

Behind the moat debate is an unglamorous difference in cost structure. With GPT, Han explained, the spend front-loads into writing code; once a 3D scene exists it can be reused, so the upfront outlay is largely fixed. A dedicated video model re-incurred inference cost on every regeneration, and re-renders add cost — OpenAI's own documentation notes that reading the same clip twice counts twice.

Dedicated video model makers are pushing up the stack in response. Kling AI's [official blog](https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access) announced the Kling 4.5 Preview on December 14, supporting up to 45 seconds of video in a single generation with prompts of up to 16,000 tokens, improved complex camera moves, multilingual dialogue with precise lip sync across 18 new languages, and a lower-cost 480p "Draft Mode" for testing ideas before committing to 1080p. ByteDance has been reported to be shipping a Seedance 2.6 model as its own "SOTA" video generator.

The broader context matters. OpenAI announced on March 24 that it would wind down Sora, closing the consumer app and web product and its API, according to [ZAKER财经 reporting carried by Tencent News](https://news.qq.com/rain/a/20260325A06LHC00). Reasons cited included GPU costs, declining users and a strategic refocus toward more profitable tools — which is why a general-purpose coding model, not a video product, is now generating the viral video.

There are important caveats. [BenchLM](https://benchlm.ai/models/gpt-6-3-astra), which tracks model performance and pricing, ranks GPT-6.3 Astra first on its capability index but notes that 21 of the model's 34 published benchmark rows are lab-reported by OpenAI, with no independent runs — a reminder that the most eye-catching figures are not third-party verified. Some of the viral demonstrations have also not been independently checked.

## What to watch

The moat question is likely to be answered in stages, not by a single demonstration. Han and others frame generalist code-driven video and dedicated video models as complementary: the former excels at macro scenes, storyboards, layout and camera choreography, the latter at single-shot fidelity and low cost. The next signals will be how far Kling, Seedance and rivals push per-shot quality and pricing, and whether agent workflows let an AI assistant build a 3D pre-visualisation and then hand it to a video model for the final shot.

Feng's own conclusion was less technical than cultural: as adoption diffuses, the scarce assets become frontier models and compute, not prompt-craft. Whether that means dedicated video models are about to be absorbed into generalist ones, or simply pushed into a narrower and more valuable niche, is the question the next quarters of product releases will settle.
