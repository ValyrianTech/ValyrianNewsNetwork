---
story_id: story_1ca92283
title: GPT-6.3 Makes Video by Writing Code, Testing Video AI's Moat
date: '2026-12-16T06:28:00Z'
meta_description: GPT-6.3 Astra writes code to build 3D scenes and render video. Feng
  Ji called it 'devastatingly good' — but do pro video models still have a moat?
slug: gpt-6-3-code-video-moat-debate
read_time_minutes: 7
word_count: 1303
tags:
- GPT-6.3 Astra
- OpenAI
- video generation
- AI video models
- Kling
- International
categories:
- Technology
- AI
style: formal_news
draft: false
---
# GPT-6.3 Makes Video by Writing Code, Testing Video AI's Moat

OpenAI's GPT-6.3 Astra, released on December 11, can generate video not by calling a video model but by writing code that drives 3D authoring software — an approach that stunned a leading Chinese game developer and reopened a debate over how much of a defensive moat remains for dedicated professional video-generation models.

Feng Ji, founder of Game Science and producer of *Black Myth: Wukong*, described the results on social media as "惨绝人寰" — devastatingly good — and warned that "the real shock hasn't begun; the real storm hasn't made landfall," according to [The Paper](https://www.thepaper.cn/newsDetail_forward_34697407), which published the primary analysis of the debate on December 15.

## From text-to-video to code-to-video

Astra's headline feature is native audio and video perception. Unlike earlier models that transcribed recordings or extracted individual video frames, the new model processes sound and continuous footage directly — identifying speech, tone, background noise and on-screen action, and analyzing recordings up to an hour long. According to [Interesting Engineering](https://interestingengineering.com/ai-robotics/openai-gpt-6-3-astra-native-audio-video), the model scored 90.6 percent on the LVBench benchmark for hour-long video comprehension, up from 89.5 percent for GPT-6.2 Astra, while the estimated cost per answer fell from $5.11 to $0.26.

The model also introduces a Persistent Mode in Codex and the Responses API, allowing it to work continuously on a single task for up to 24 hours. On difficult mathematical research problems, completion rose from 67.3 percent in normal maximum-reasoning mode to 78.5 percent with persistent mode.

But it is the coding-plus-3D path to video that has dominated discussion in China. Feng said his short animated film 《差一点》 (Just Short) was generated at Astra's "Ultra" tier in 53 minutes: the model wrote code to operate the 3D software Blender, generated a procedural 3D animation and composed an original score, with no dialogue or narration. He emphasized that "no external text-to-video API was called" — and that the result came from a single one-shot generation with no feedback or revision. Within hours, his post had been viewed more than 860,000 times.

## A string of demos, from the Yuanmingyuan to a robot arm

Feng is not the only one impressed. Cheetah Mobile CEO Fu Sheng had GPT-6.3 build a web-game prototype mimicking *Honor of Kings*, supporting 5v5 human-versus-AI matches, in about 20 minutes.

A 4K video attempting to reconstruct Beijing's destroyed Old Summer Palace circulated on December 14. According to [Sina Finance](https://finance.sina.com.cn/tech/discovery/2026-12-14/doc-inkeannp3084034.shtml), the project took 24 hours, referenced more than 300 historical documents and consumed roughly 3 billion tokens to produce a 92.5-second, 2,220-frame native 4K film — with the model writing code to build the 3D scene rather than using a video generator. Costs might reach into the tens of thousands of dollars depending on token mix, the report noted. OpenAI Codex developer Thomas Ricouard rebuilt London's Crystal Palace in four hours of scene-building plus more than ten hours of 4K rendering, intervening only once to fix a conductor's motion.

The system's perception is not limited to video. OpenAI demonstrated a tennis clip where the model combined racket-impact sound and visuals to estimate the ball's 3D trajectory, then generated a top-down view marking the landing point. Separately, third-party evaluator Artificial Analysis tested GPT-6.3 commanding a robotic arm through four cameras — writing, pouring drinks, measuring boxes — and the model averaged 96 across eight tasks, up 17 points from GPT-6.2 Astra. Chinese A-share humanoid-robot stocks rallied on December 14, with several hitting limit-up.

## Two paths, two cost structures

Han Sirui, an assistant professor at the Hong Kong University of Science and Technology and head of the LLM division at the Hong Kong Generative AI R&D Center, explained the split to The Paper. GPT can build a game-world and re-render it at will: how a scene is constructed, how objects move, where the camera goes — all written into code. Keeping the 3D project file allows "reshooting" from a new angle.

Dedicated video models such as Seedance 2.5, HappyWan, Kling and MiniMax H3 take a different route: they generate visuals and sound directly from text prompts and reference material, with no external 3D software rendering. Han said these models are better at artistic nuance and fine visual detail within an individual shot.

The cost math differs just as sharply. Building scenes with GPT concentrates spending in code-writing, but the finished 3D scene is reusable, so the upfront investment is largely fixed. Video-generation models consume inference compute every time a shot is regenerated — and re-reading the same clip twice is billed twice, re-rendering adds compute too.

## Does the moat hold?

The verdict from practitioners is not that the moat has vanished, but that its location has clarified. "The competitive barrier really hasn't changed — one is quality (video results), one is cost," Wang Yiwei, chief operating officer of Mita Tech, told The Paper, adding that the company had pushed MiniMax H3 down to ¥0.01 per second. He predicted video quality will keep improving and prices keep sinking over the next six months until video generation is as cheap as water and electricity.

Han is more skeptical of GPT's encroachment: "On artistic visual effect alone, GPT still lags a lot," he said, arguing that fine detail depends on the 3D engine's expressiveness — something that improving GPT's coding alone cannot solve.

Domestic players are responding on both fronts. Kuaishou released Kling 4.5 Preview on the evening of December 14, supporting single-pass generation of videos up to 45 seconds and adding a "draft mode" that lets creators preview a 480p sample before committing to a 1080p final. Alibaba's Qwen virtual studio lets an AI assistant lay out a scene and hand 3D previs to a video model. Kuaishou also supports third-party AI agents calling Kling 4.0 while upgrading its own platform.

The Paper's framing captures what is actually at stake: whether a user presses that "one-click" button inside a general-purpose model, or inside a video model, determines whether an AI vendor captures an entire promotional film or just a few seconds of a shot.

## A note of irony — and a warning
The timing is hard to ignore. OpenAI disabled the Sora developer API less than three months before GPT-6.3 Astra; this time it is a general-purpose coding model, not a video generator, that has gone viral for video. OpenAI CEO Sam Altman, per [21st Century Business Herald via NetEase](https://www.163.com/dy/article/LE1UH6LI0514R9P4.html), wrote on X: "Please forgive what happened with the previous model — we're back!"

Feng, who published an essay on the post-AI world in late November, was more philosophical. In remarks covered by [Jiemian News](https://www.jiemian.com/article/15443194.html), he argued that what is scarce is frontier models and the compute behind them, not the ability to use AI — and that anyone hoping to gain long-term competitive advantage from SOTA AI they never had is chasing a delusion. "Intelligence is detaching from the body" and becoming a capital input, he wrote; human value cannot rest on production capability.

His advice to individuals was almost defiantly ordinary: if AI saves you time, spend it resting, playing, walking, daydreaming — or just wasting it. Don't buy AI-anxiety courses; prompt tricks expire. Go meet real people, enter real production sites, practice craft.

And yet he framed the shift as a structural threat — while conceding that AI has no independent body and, for now, no self-awareness hostile to humans. "The train is unstoppable," he wrote. What matters, he said, is whether it leaves a decent seat for every ordinary person.

## What to watch

The next few months will test whether cheap, code-driven scene building erodes demand for dedicated video models in China — or whether artistic detail and per-shot pricing keep them entrenched. Watch how OpenAI prices and positions a model that produces video without ever calling a video API, and whether the A-share robotics rally following the Artificial Analysis results has follow-through.
