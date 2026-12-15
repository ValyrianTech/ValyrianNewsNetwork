---
story_id: story_f58089ab
title: GPT-6.3 Writes Code to Make Video, Testing Video Model Moat
date: '2026-12-15T06:15:00Z'
meta_description: GPT-6.3 Astra made video by writing code, not a video model. Feng
  Ji called it 'devastating.' What's left of the moat for dedicated video generators?
slug: gpt-63-code-video-dedicated-video-model-moat
read_time_minutes: 6
word_count: 1120
tags:
- OpenAI
- GPT-6.3 Astra
- video generation
- AI video models
- AI industry
- International
categories:
- Technology
- AI
style: formal_news
draft: false
---
# GPT-6.3 Writes Code to Make Video, Testing Video Model Moat

OpenAI's newest flagship model, GPT-6.3 Astra, has demonstrated that it can produce video not by invoking a dedicated video generator, but by writing the code that renders it. The capability — shown off in a string of viral 3D and animation demos since the model launched on 11 December — has triggered a blunt response from one of China's most prominent game developers and reopened an industry argument: if a general-purpose reasoning model can write code to make video, how much of a competitive "moat" is left for companies that build dedicated text-to-video models?

The flashpoint was a video titled 《差一点》 ("Almost"), which Game Science founder and *Black Myth: Wukong* producer Feng Ji said was generated at the model's "Ultra" tier in 53 minutes. According to [IT之家](https://www.ithome.com/1/041/099.htm), the short film called no external text-to-video API: the model wrote its own code to drive Blender, generated procedural 3D animation and composed original music, with no dialogue or narration and no second-round edits.

## The reaction

Feng Ji's assessment, posted to the Chinese microblogging platform Weibo and widely republished, was not temperate. "If I had to pick one word to describe the feeling, the first word that popped into my head was — devastating beyond compare," he wrote, adding that even watching the model's intermediate process output felt like a "dimensional strike" that was flattening the wrinkles of his brain. "The real big shock has not yet begun. The real big storm has not yet made landfall."

[GamerSky](https://www.gamersky.com/news/202612/2266315.shtml) carried the full text of the post, in which Feng Ji went further than a technical review. He argued that what is genuinely scarce is frontier models and the compute behind them — not the skill of using AI — and that "anyone hoping to use SOTA AI to gain a long-term market competitiveness they did not originally have is a low-probability event — basically a hallucination." He advised readers not to buy AI-anxiety courses, and concluded that "in the post-AI era, a person who sleeps well, eats well, exercises well, and is kind to others is a perfect person."

His remarks were framed by [Jiemian News](https://www.jiemian.com/article/15443194.html) as a rebuke to an industry still selling prompt-writing methodology. In that framing, when frontier models are capable enough, technique-driven differentiation shrinks, and competition shifts to who can reliably secure top-tier models and sufficient compute.

## What the model actually did

The mechanics matter to the moat debate. OpenAI released GPT-6.3 Astra on 11 December, roughly three weeks after its predecessor, positioning it as its most capable "end-to-end task model" for coding, visual design and professional work. [QbitAI](https://www.qbitai.com/2026/12/516739.html) reported that Astra introduces native audio-video understanding — encoding audio directly as tokens and jointly encoding video frames — alongside a "persistent mode" that allows the model to work on a single request for hours, or up to 24 hours. It scored 67.3% on the Terminal-Bench 4.1 agentic coding benchmark and 89.6% on Vals Code Migration, while its per-task cost was reported at roughly a tenth of Claude Fable 5.2's — a gap QbitAI described as more than four times cheaper.

Crucially, however, Astra is not a text-to-pixel video model. Its API documentation lists it as text-output and does not support the `v1/videos` endpoint — and OpenAI retired its dedicated video generator, Sora, in March 2026. So how did Astra make the video? "Unsurprisingly, the answer is code, combined with their static image generation model," independent developer and analyst [Simon Willison](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) wrote on 13 December, describing a demo in which the model generated reference images and then wrote a custom C++ animation engine — 1,635 lines of C++, 660 of Python and 158 of JavaScript — for a 30-second video.

## The bitter lesson, again

Willison had already made the theoretical case in late November, in a post headlined ["Code-driven AI illustrations are more useful than images from dedicated image models."](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) There he argued that code-defined visuals are editable, layered and free of the text and typography glitches that plague diffusion-based tools — and that the shift amounts to "another variant of the bitter lesson: I was convinced a specialist image model was necessary to serve customers with design problems. It turns out the text-output LLMs just kept getting more capable until they could handle visual design by writing code."

A technical tutorial published on [Juejin](https://juejin.cn/post/7718798343502626816) on 14 December extends that argument to video, tabulating the differences between diffusion text-to-video and Astra plus a programmatic rendering pipeline. Diffusion models directly predict pixel frames, the tutorial notes, and long shots can suffer deformation, clipping or flicker; a code-driven pipeline places assets in a real 3D space with exact camera, focal-length and physics control, can synthesize and verify audio-video sync in the same loop, and — thanks to persistent mode — can sustain multi-shot work that diffusion tools typically cap at seconds.

## The counter-case

The moat is not obviously gone. Code-driven video leans stylized and geometric — strong for animation, explainers, 3D walkthroughs and game assets — while photorealistic, live-action-style clips remain a strength of dedicated diffusion models. Willison himself noted that dedicated image models still have a place for photorealism, and OpenAI's own pipeline still relies on a static image model for reference assets. The approach is also compute-heavy, requires a code-execution environment, and can get expensive: above 272,000 input tokens, API pricing doubles for the whole request.

And Sora's shutdown was driven by OpenAI's internal strategy — a refocus on commercial and coding products ahead of a potential IPO — rather than solely by code-driven video, [QbitAI](https://www.qbitai.com/2026/03/391799.html) reported at the time. Disney, which had signed a three-year licensing pact, terminated its cooperation.

## A landscape that is moving in China

The timing sharpens the question. As Chinese firms have come to dominate AI video commercially and technically, dedicated models continue to push into territory code pipelines struggle with. SenseTime open-sourced SenseNova Realita on 11 December, a real-time interactive digital-human model that [QbitAI](https://www.qbitai.com/2026/12/516571.html) reported can generate at 24fps, update action instructions roughly every 0.7 seconds, and keep a subject consistent across more than 24 hours of continuous generation. That is a different axis — real-time, interactive, photoreal — from what a Blender-rendering LLM is built to do.

## What to watch

For now, the defensible claim is narrower than "video models are dead." What GPT-6.3 Astra demonstrates is that a frontier reasoning model can assemble professional renderers, self-inspect its output and deliver editable, physically consistent video at token-based cost — eroding the value of specialized models for a wide band of animation and 3D use cases. Whether that extends to photoreal motion video is the open question. The next signals will be pricing and product moves from dedicated video-model vendors, and whether enterprises start substituting code pipelines for the tools they currently rent by the second.
