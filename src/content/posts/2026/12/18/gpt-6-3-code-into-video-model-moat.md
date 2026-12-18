---
story_id: story_890f8573
title: GPT-6.3 Turns Code into Video, Testing the Video-Model Moat
date: '2026-12-18T06:57:00Z'
meta_description: OpenAI's GPT-6.3 writes code to build 3D scenes and render video,
  prompting debate over whether specialized video models retain a moat.
slug: gpt-6-3-code-into-video-model-moat
read_time_minutes: 7
word_count: 1322
tags:
- OpenAI
- GPT-6.3 Astra
- AI video generation
- Kling 4.5
- Blender
- International
categories:
- Technology
- International
style: formal_news
draft: false
---
# GPT-6.3 Turns Code into Video, Testing the Video-Model Moat

A general-purpose language model that writes its way to a finished video — rather than calling a dedicated video generator — has reignited a strategic argument over where competitive advantage actually sits in the AI video business.

OpenAI released GPT-6.3 Astra on 11 December, describing it as setting "the frontier across coding, visual design and professional work," with native audio and video understanding and usage allowances tripled for Plus, Pro and Business subscribers versus the previous generation, according to a [launch summary](https://aishow.dev/p/diagnosing-a-car-from-audio). Within days, users had demonstrated the model building 3D scenes in Blender through generated code, animating them, adding a soundtrack and rendering finished films without touching any external text-to-video API.

The most prominent reaction came from Feng Ji (冯骥), founder of Game Science and producer of *Black Myth: Wukong*. He published an AI-made animated short, 《差一点》 ("Almost"), and described his response to the demonstrations as "惨绝人寰" — roughly, horrifyingly matchless. "Even just watching the process output while it works is a dimensional-reduction strike," he wrote, adding that the film was generated in a single pass at the model's Ultra tier in 53 minutes, with "no feedback and no second revision" and "no external text-to-video API called at any point," as reported by [Pengpai News](https://news.qq.com/rain/a/20261215A0544A00).

## Why the "moat" question matters

Until now, professional video generation has meant models trained on video that synthesize frames directly — OpenAI's own Sora, Kuaishou's Kling, ByteDance's Seedance, and others. GPT-6.3 inverts that: a text-and-code model produces video indirectly by constructing a 3D project and rendering it.

The distinction is economic, not just technical. As commentator Kazike (数字生命卡兹克) argued in a widely read [first-person account](https://user.guancha.cn/main/content?id=1790121), a video model creates a one-off consumable each time it runs and must re-spend compute on every regeneration. A coding approach leaves behind what he called 生产资料 — means of production: reusable assets, materials, procedural modelling tools and a render workflow. The same Old Summer Palace project, he noted, could be re-shot from a new camera angle, in a different season, or imported into a game engine as an explorable world.

That structural difference underpins the cost argument. Wang Yiwei (王益为), chief operating officer of Metaso (秘塔科技), told Pengpai that the competitive barrier "hasn't really changed: one is quality — the video result — and one is cost." He said his company had pushed MiniMax H3 pricing down to about one cent per second and predicted quality would keep rising while prices fall over the next six months, warning that humanity's capacity to absorb such rapid change may hit its limit before model capability does.

## What the demos actually showed

The demonstrations that circulated after launch spanned far more than filmmaking. Fu Sheng (傅盛), chairman and CEO of Cheetah Mobile, used the model to build a working web-game prototype emulating *Honor of Kings* with five-versus-five human-against-AI play in roughly 20 minutes. A creator rebuilt Beijing's Old Summer Palace in 4K from more than 300 historical documents — a 92.5-second film that reportedly consumed 3 billion tokens over 24 hours. OpenAI Codex developer Thomas Ricouard reconstructed London's Crystal Palace, spending four hours on scene building and more than 10 on 4K rendering, intervening only once to redo a conductor's motion — which the model corrected by finding live-action reference footage.

Other tests probed perception. The model can isolate key seconds from an hour of footage and re-watch them at higher frame rate, and a Huayuan Securities research note cited by Pengpai said multi-frame joint encoding reduces token consumption and lowers the cost of video analysis. In one OpenAI-published demonstration, given a single behind-the-server camera angle of a tennis rally, the model combined impact sounds with the imagery to estimate the ball's three-dimensional trajectory, generate a top-down view and mark the landing point.  

On robotics, third-party evaluator Artificial Analysis had the model observe a workspace through four cameras and write code commanding a robot arm to write, pour drinks and measure boxes. GPT-6.3 averaged 96 points across eight tasks, up 17 points on the prior generation — a result that coincided with a rally in Chinese humanoid-robot concept stocks on 14 December.

## Incumbents are not standing still

Independent analysts argue the technical contest is less settled than the viral clips suggest. Han Sirui (韩斯睿), an assistant professor at HKUST and head of the model department at the Hong Kong Generative AI Research and Development Center, told Pengpai that GPT excels at grand scenes, storyboarding, layout and camera movement — but that restoring fine detail is bounded by the 3D engine's rendering power rather than by GPT's coding ability. "In terms of artistic visual effect alone, GPT still falls far short," he said, adding that dedicated models such as Seedance 2.5 and HappyWan are better at single-shot visual detail. Kazike has likewise acknowledged that organic character models, faces, clothing and motion in current GPT-6.3 output retain a "cheap-looking render" quality.

Dedicated video models are also competing aggressively on price and workflow. Kuaishou released [Kling 4.5 Preview](https://higgsfield.ai/kling/4-5) on the evening of 14 December, supporting clips of up to 45 seconds from a single prompt, native synchronized audio, and a draft mode that lets creators validate a shot at 480p before committing to a 1080p render. Reported promotional pricing for domestic individual members starts around ¥0.11 per second at 480p and ¥0.57 per second at 1080p.

The tooling and drafting of content is growing more precise as a result. Han described a division of labour already taking shape: platforms such as Qwen's virtual film set and Kuaishou's creation tools let an assistant build a 3D preview — a fishing village by a river, with set character paths and camera moves — and then hand those shots to a video model for final rendering. In that pipeline, GPT functions as a virtual film set; dedicated models still handle detail-heavy hero shots.

## The next bottleneck: distribution

A follow-on argument published on 18 December by commentator Wang Yuquan (前哨王煜全) shifts the question entirely. Even if one accepts that generative capability is becoming commoditized, he contended in a [market analysis](https://news.qq.com/rain/a/20261218A04IIC00), the scarce asset becomes precise distribution. He cited figures showing that of 56,800 AI dramas and animated shorts launched on Douyin in October alone, fewer than 1% passed 100 million views while capturing more than half of that month's viewing — with the bottom 80% together collecting under 2%. On Steam, roughly 80% of new titles peak below 10 concurrent players; on the music platform TIDAL, 96% of some 27 million AI-flagged tracks registered zero plays over three months.

His conclusion: whoever can match a creator to the right audience — whether in games, music, video or services — captures value, and platforms that can do so at one-to-one precision could become the next Douyin or Meta. Epic Games chief operating officer Daniel Vogel made a similar point from the incumbent's side, noting when asked about Epic's moat that distribution topped his list of five advantages.

## What to watch

Three questions will shape the next phase. First, whether OpenAI ships a first-party video product built on Astra, or leaves video generation as an emergent consequence of coding. Second, whether the code-to-video approach scales to arbitrary high-fidelity production, or remains capped by 3D-engine rendering and asset quality. And third, how token economics compare with the cents-per-second trajectory of dedicated video models — the Old Summer Palace case consumed 3 billion tokens for 92.5 seconds of finished film.

What is already clear is that the boundary between "writing code" and "making video" has blurred. Feng Ji's own conclusion was less about models than about strategy: anyone hoping to secure a lasting advantage they never possessed by relying on state-of-the-art AI, he argued, is essentially deluded. As AI content floods into an already-saturated market, the decisive question may no longer be which model generates the frames — but who controls the moment a user presses generate, and who decides what that user ever sees.
