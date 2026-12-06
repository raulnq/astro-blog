---
title: "How a Blog Comment and an Anthropic Panel Sparked a Global Internet Encryption Panic"
description: "A casual comment on Scott Aaronson's blog and a renamed MIT panel triggered widespread panic that a major AI lab had cracked RSA. The reality, however, points to lattice cryptography and post-quantum transitions."
date: 2026-12-06
tags: ["cryptography","rsa","anthropic","quantum-computing","security"]
source: "https://www.youtube.com/watch?v=_uakNjlJ718"
author: "Fireship"
---
Last week, the tech world experienced a brief existential panic following a comment on UT Austin professor Scott Aaronson's blog regarding the security of the 49-year-old RSA encryption algorithm. Aaronson noted he had heard rumors of a major AI lab discovering a fast prime factorization method, a sentiment amplified when an upcoming MIT panel titled 'Understanding the Anthropic Results' was quietly renamed to a generic discussion. The rumor quickly escalated on X, prompting fears that global public-key infrastructure had been compromised and leading high-profile figures like Elon Musk to acknowledge the speculation.

The panic subsided when Anthropic published four papers spanning 541 pages of math, revealing no breakthrough against RSA, but rather advancing lattice cryptography—the mathematical foundation for upcoming post-quantum standards. Cryptographers reviewing the papers noted that the new quantum algorithm still wouldn't crack standard key sizes before the end of the universe, and Anthropic confirmed the results have no immediate practical consequences for current security systems. Nevertheless, the incident underscores the urgency surrounding NIST's timeline to deprecate RSA and ED25519 by 2030, reinforcing industry recommendations to adopt hybrid setups combining ML-KEM with elliptic curves to mitigate emerging post-quantum threats.