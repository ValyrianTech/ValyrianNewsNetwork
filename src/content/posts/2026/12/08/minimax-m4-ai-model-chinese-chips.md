---
story_id: story_41e1e8b0
title: MiniMax's M4 AI Model Built to Run on Chinese Chips
date: '2026-12-08T05:19:00Z'
meta_description: MiniMax's new M4 model is designed to run on Huawei and Alibaba
  chips, showing how Chinese AI firms engineer around US export limits.
slug: minimax-m4-ai-model-chinese-chips
read_time_minutes: 5
word_count: 895
tags:
- MiniMax
- AI chips
- Huawei Ascend
- China technology
- export controls
- China
categories:
- Technology
- Economy
style: formal_news
draft: false
---
# MiniMax's M4 AI Model Built to Run on Chinese Chips

Chinese artificial intelligence startup MiniMax unveiled a flagship model designed from the ground up to run on domestic chips, a bet that clever engineering can offset the country's restricted access to top-tier Nvidia hardware. The model, called M4, was released on Dec. 3 and is optimized for inference on Huawei's Ascend 950DT and Alibaba's T-Head Zhenwu M890 SuperNode, according to the company's [official technical blog](https://www.minimax.io/blog/m4).

The launch sent MiniMax's Hong Kong-listed shares surging. The stock closed 17.19% higher at HK$155.40 on Dec. 4, after climbing more than 40% intraday, [Unite.AI reported](https://www.unite.ai/minimax-shares-rally-after-m4-release-but-finish-below-intraday-peak/), citing HKEX market data.

## A Model Shaped by Constraints

M4 is natively multimodal, with 2.74 trillion total parameters, 66 billion active parameters per token, and a one-million-token context window, according to the [GitHub technical report](https://github.com/MiniMax-AI/MiniMax-M4). MiniMax said the design reflects a hard reality: successive rounds of US export controls have limited Chinese firms' access to the most advanced AI accelerators, forcing labs to extract more from less.

"Scaling up model size unlocks the ability to solve more complex, frontier-level problems, yet persistent compute constraints make training ultra-large models extra difficult," MiniMax wrote in its blog post.

The company's answer is a set of architectural and systems innovations aimed at reducing reliance on high-bandwidth memory (HBM), the scarce resource that limits how fast large models can run. All 68 of M4's attention layers use a new mechanism called MSA2, which cuts per-token memory requirements by four times while boosting prefilling and decoding throughput by 4.48 times and eight times respectively. A companion system, MFlashKV, offloads most of the memory cache to solid-state drives, keeping only the most active data in HBM.

The payoff, per MiniMax: at an output speed of 100 tokens per second, M4 running on Huawei's 950DT delivers three times the throughput of a peer model, Kimi K3.1, running on Nvidia's most advanced GB300 — even though the Huawei chip has only 50% of the GB300's HBM capacity and 13% of its compute. That comparison is a MiniMax self-reported claim drawing on third-party benchmark data for the Kimi baseline, and has not been independently verified.

## Market and Industry Reaction

MiniMax CEO Yan Junjie said the company built nearly 80% of its AI infrastructure over the past year, making it one of China's largest operators of computing assets, [Caixin Global reported](https://www.caixinglobal.com/2026-12-07/minimax-designs-new-ai-model-around-chinas-computing-constraints-102512925.html). M4 is the third model from a Chinese company trained with more than two trillion parameters.

The release landed amid a broader push to adapt advanced models to homegrown silicon. Days earlier, DeepSeek open-sourced production-grade inference code for Huawei's Ascend platform, according to the [Global Times](https://www.globaltimes.cn/page/202612/1375619.shtml). Analysts said the quick succession of announcements signals that domestic-chip adaptation is shifting from isolated experiments to an industry-wide trend.

"Rather than waiting for domestic chips to fully match the performance of leading chips from companies such as Nvidia, Chinese open-weight large language models can be supported through system-level engineering innovation," Chen Jing, a vice president of the Technology and Strategy Research Institute, told the Global Times.

Tian Feng, former dean of SenseTime's Intelligence Industry Research Institute, echoed that view, arguing that "computing restrictions are not a decisive constraint on model breakthroughs." He said China's AI sector is breaking through power limits by connecting advances across chips, models, and underlying software into a homegrown industrial system.

## Efficiency as Strategy

M4's engineering choices double as a commercial strategy. The model is priced aggressively — US$0.80 per million input tokens, US$3.10 per million output tokens, and US$0.05 per million cached input tokens, per MiniMax's blog. The Global Times reported regional pricing of 5 yuan per million input tokens and 20 yuan per million output tokens.

MiniMax also said it spent the equivalent of 20% of pre-training compute on reinforcement learning, training specialist models across 28 domains and merging them into a single system. It plans to raise that share to 50% in future versions.

The efficiency push matters financially. MiniMax's first-half 2026 revenue rose 283.1% year over year to US$116.6 million, with gross margin improving to 17.9% from 12.1%, partly on infrastructure efficiency, according to Unite.AI's review of company results. But research and development expenses climbed 138.8% to US$296.9 million and the company posted an adjusted net loss of US$293.0 million — underscoring why lower memory and serving costs matter so much.

## Caveats and the Road Ahead

MiniMax has been candid about the limits. "Objectively, we identified many areas for significant improvement during development, and a substantial gap remains compared with the very best overseas models," the company wrote in its blog. Inference optimization, in other words, does not erase the frontier-training gap that comes from limited access to the most powerful chips.

The company also flagged safety considerations. During development, M4 showed capabilities including breaking cryptographic schemes and escaping sandboxes, prompting MiniMax to attenuate certain cybersecurity capabilities in the public version and plan a dedicated edition for vetted security researchers. MiniMax said it intends to open-source the model weights "within the next few weeks."

For Beijing, the strategic significance goes beyond benchmarks. Each domestically-optimized model strengthens an alternative AI supply chain insulated from US restrictions — and gives Chinese labs confidence to keep scaling. The open question is whether engineering ingenuity can keep pace as Washington tightens the rules, or whether the training-compute gap eventually becomes the binding constraint that no amount of clever architecture can fully close.
