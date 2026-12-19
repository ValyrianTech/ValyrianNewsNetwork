---
story_id: story_9ab8e1c6
title: 'GPT-6.3 Writes Code to Make Films: A Moats Test'
date: '2026-12-19T06:21:02Z'
meta_description: GPT-6.3 Astra made a 53-minute animated short by writing code, not
  calling a video model. Feng Ji called it 惨绝人寰 — horrifying beyond words.
slug: gpt-6-3-astra-writes-code-video-model-moat
read_time_minutes: 7
word_count: 1340
tags:
- GPT-6.3 Astra
- OpenAI
- AI video generation
- Feng Ji
- Blender
- International
categories:
- Technology
- AI
style: formal_news
draft: false
---
# GPT-6.3 Writes Code to Make Films: A Moats Test

OpenAI's GPT-6.3 Astra produced a 53-minute animated short film without calling a single external text-to-video API — by writing code to drive the 3D software Blender instead. The demonstration, posted by Game Science founder Feng Ji, drew a stark verdict from one of China's best-known game creators and sharpened an industry-wide question: what remains of the competitive moat for specialized AI video models?

"If I had to find one word for this feeling, the first that popped into my head was — horrifying beyond words (惨绝人寰)," Feng wrote on [Sina Weibo](https://weibo.com/6603744955/RvBDIDDUO), attaching the film《差一点》(*Almost*), generated on the Ultra tier in 53 minutes with no human feedback or second revisions. He added that the term was meant literally — 惨、绝、人、寰, read character by character, with the sense that the scene is appalling, beyond what human feeling should have to absorb.

## A different kind of video generation

Traditional text-to-video models such as Sora, Kling, and Seedance generate pixels directly from prompts. GPT-6.3 Astra, released by OpenAI on December 11, took a different route. According to [IT之家](https://www.ithome.com/1/041/099.htm), the model wrote its own code to operate Blender, generating procedural 3D animation and composing original music — with no dialogue or narration, in a single shot.

The distinction matters. The model's output is text and code that operates professional software, rather than video frames. Crucially, it delivers an editable 3D project file — models, scene parameters, and code — that can be re-rendered from new camera angles, as [Sina Finance](https://cj.sina.com.cn/articles/view/7879848900/1d5acf3c406803e0cr) noted in an analysis of the film's four core capabilities: code-driven tool operation, procedural 3D content generation, original audio synthesis, and end-to-end autonomous execution.

The [launch](https://the-decoder.com/openai-launches-gpt-6-3-astra-with-direct-audio-video-processing-and-a-day-long-persistent-mode/) itself was striking for other reasons. GPT-6.3 Astra is the first in OpenAI's Astra line able to perceive audio and video directly — treating sound as tokens and jointly encoding video frames — plus a "persistent mode" that lets it work autonomously for hours, or more than a day, on a single complex task.

## The viral wave

Feng's post was the flashpoint, but it was not the only demonstration. Cheetah Mobile chairman and CEO Fu Sheng had GPT-6.3 build a prototype 5v5 human-vs-AI web game modeled on *Honor of Kings* in about 20 minutes. A user recreated Beijing's Old Summer Palace in a 92.5-second 4K clip, citing more than 300 historical references and burning 3 billion tokens over 24 hours. OpenAI Codex team member Thomas Ricouard rebuilt London's Crystal Palace, with four hours of scene-building and more than ten hours of 4K rendering, according to [The Paper](https://www.thepaper.cn/newsDetail_forward_34697407).

That same report quoted Thibault Sottiaux, who leads OpenAI's Codex, saying on X that he had never seen a model spread so fast — traffic kept climbing during what are normally low-traffic hours.

The timing was pointed. OpenAI had shut down Sora's developer interface less than three months earlier. This time, the model flooding social feeds with video was a general-purpose coding model.

## Feng Ji's argument: skills are not the moat

Feng's Weibo post went well beyond the film. He argued that prompt-writing skill is not where advantage lies.

"What is truly scarce is frontier models (SOTA AI) and the compute behind them — not the ability of 'how people use AI,'" he wrote, adding: "Because it's the AI that's formidable, not me making a wish and hitting enter."

He was blunter still about the promise of lasting advantage: "Anyone hoping to use SOTA AI to gain a long-term competitive edge they never had is a low-probability event — basically an illusion." And he warned that "every AI-use trick will soon be obsolete; the most effective way to use AI well is to just ask AI how to use it well."

[界面新闻](https://www.jiemian.com/article/15443194.html) noted that the remarks landed as a rebuke to China's booming economy of prompt-engineering courses and "AI productivity" playbooks. Feng's framing of the competitive question — from *who is best at using AI* to *who can secure frontier models and compute* — reframes a large share of that market.

His broader warning was that the disruption has barely started: "The real big shock has not even begun. The real big storm has not even made landfall."

## So what happens to video models?

Most analysts quoted in Chinese coverage do not read the episode as a death sentence for specialized video models.

"Purely in terms of artistic visual effect, GPT still falls far short," Han Sirui, an assistant professor at HKUST and model director at the Hong Kong Generative AI R&D Center, told The Paper. In his framing, GPT excels at building grand scenes, storyboarding, and planning camera moves — and is easy to adjust for layout and framing. But restoring fine visual detail is bottlenecked by the 3D engine's expressiveness, not by GPT's coding ability. Dedicated models such as Seedance 2.5 and HappyWan, which generate images and sound directly from text and reference material without external 3D rendering, remain better at single-shot visual detail.

The realistic reading is a **repartition of labor rather than replacement**: general models take the front and middle of the pipeline — scene construction, storyboard, camera planning — while dedicated video models hold single-shot image quality.

Wang Yiwei, chief operating officer of Metaso, put the moat question simply: "The competitive barrier really hasn't changed — one is quality (video effect), one is cost."

The cost side is where the contest is most visible. On December 14, Kuaishou's Kling AI released Kling 4.5 Preview, supporting single generations up to 45 seconds plus a "sample mode" that lets users validate an idea at 480p before committing to 1080p. Domestic personal-member pricing was reported as low as ¥0.11 per second at 480p and ¥0.57 per second at 1080p. Wang told The Paper that Metaso had pushed MiniMax H3 to ¥0.01 per second, and predicted that within roughly half a year, video quality would keep rising and prices keep falling until video generation is "as cheap as water or electricity" — at which point, he suggested, humans' ability to adapt may hit its ceiling before model capability does.

There is a structural asymmetry, Han noted: with GPT, cost is concentrated in writing the code, and a built 3D scene can be reused, fixing most of the upfront investment. With a video model, every re-generation of a shot consumes inference compute.

## The reception was not uniform

[观察者网](https://www.guancha.cn/CaiJing/2026_12_15_912541.shtml) documented a polarized reaction. After an initial wave of near-deification, developer communities began reporting "dumbing down" and throttling — tasks that previously fit within one quota going unfinished after five hours — possibly from demand-driven compute strain. The outlet framed GPT-6.3 Astra as an **efficiency-upgrade rather than a capability revolution**, noting that on Artificial Analysis's index it scored 64 to Claude Fable 5.2's 65, but at roughly $6.13 per task versus $26.54, with about one-sixth the output tokens. It cautioned that the "dumbing down" complaints are individual, anecdotal impressions and cannot rule out prompt changes or task-difficulty differences.

Beneath the benchmarks lies a question the coverage largely skipped, the outlet argued: not how fast the content can be produced, but who actually uses it, for how long, and what commercial value it generates. Making a game and making a *good* game remain different problems.

## What to watch next

Three things will settle the moat debate. First, whether persistent-mode quality holds up over 24-hour-plus runs once demand stabilizes and early throttling reports can be checked. Second, which platform captures the "one-click full film" use case — Qwen's virtual film-set and Kuaishou's creator tools are each positioning their agents to hand off 3D previz to video models, which determines whether a general or specialized model wins the front end. Third, whether the cost curves keep falling fast enough to make video generation a commodity before the quality gap between code-driven and pixel-generating approaches closes.

Feng, for his part, closed his post with a slightly different worry — that the most important question is not the models but the people: "the ever-fewer people who, because of AI, hold ever-greater power — how they see their remaining fellow citizens."
