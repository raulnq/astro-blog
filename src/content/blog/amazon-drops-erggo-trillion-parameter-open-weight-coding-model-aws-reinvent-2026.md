---
title: "Amazon Unveils Erggo: A 1.1 Trillion Parameter Open-Weight Coding Model at AWS re:Invent 2026"
description: "Amazon surprised the AI community at re:Invent 2026 by dropping Erggo, a massive open-weight coding model designed to tackle enterprise compliance and context exhaust. Built in-house and powered by Tranium 3 chips, the model is free to fine-tune but comes with monetization restrictions for competing cloud providers."
date: 2026-12-06
tags: ["aws","ai","llm","cloud","coding-agents"]
source: "https://www.youtube.com/watch?v=jB7dhzsucMs"
author: "Fireship"
---
At AWS re:Invent 2026, Amazon shifted away from traditional infrastructure announcements to debut Erggo, a 1.1 trillion-parameter mixture-of-experts (MoE) open-weight coding model featuring a one-million-token context window. Led by Peter Dantis, the release aims to fill a major gap in the enterprise market for trusted, domestic open-weight models that bypass compliance hurdles associated with international options like Moonshot or underperforming domestic benchmarks like Nvidia's Neotron 3 Ultra. Running on Amazon's custom Tranium 3 chips, Erggo achieves speeds exceeding 400 tokens per second and is priced at $1 per million input tokens and $3 for output when accessed via Bedrock.

While Amazon promotes Erggo's enterprise value—specifically mitigating "context exhaust" by allowing local execution and fine-tuning—independent evaluations suggest raw intelligence may lag behind competitors. In practical developer tests involving 3JS graphics generation, Erggo scored a low 0.4 on Thoroughbench, struggling with spatial geometry compared to models like Opus 5.5 or Kimi K3.1 Pro. Furthermore, Amazon's licensing terms permit free commercial fine-tuning for most enterprises, but require a written agreement for any entity making over $20 million annually from direct model API reselling, effectively barring rival cloud providers from hosting it without permission.