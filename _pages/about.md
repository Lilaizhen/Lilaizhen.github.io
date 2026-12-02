---
permalink: /
title: ""
excerpt: ""
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<span class="anchor" id="about-me"></span>

<header class="site-intro">
  <img class="site-intro__portrait" src="{{ '/images/laizhen-li.png' | relative_url }}" alt="Laizhen Li" width="160" height="160">
  <div class="site-intro__details">
  <h1 class="site-intro__name">Laizhen Li (李来真)</h1>
  <p class="site-intro__role">
    <strong>Master's Student in Computer Technology @ UCAS</strong>
  </p>
  <p class="site-intro__links">
    <a href="mailto:lilaizhencs@gmail.com">lilaizhencs@gmail.com</a>
    <span aria-hidden="true">·</span>
    <a href="https://github.com/Lilaizhen">GitHub</a>
    <span aria-hidden="true">·</span>
    <a href="{{ site.author.googlescholar | escape }}">Google Scholar</a>
    <span aria-hidden="true">·</span>
    <a href="{{ '/files/Laizhen-Li-CV.pdf' | relative_url }}"><strong>CV (PDF)</strong></a>
  </p>
  </div>
</header>

# About Me

I am a master's student in Computer Technology at the University of Chinese Academy of Sciences (UCAS). I conduct research at the Research Center for Cloud Computing, Shenzhen Institutes of Advanced Technology (SIAT), Chinese Academy of Sciences, under the supervision of **Xitong Gao**. I received my B.Eng. in Software Engineering from Henan University of Engineering in 2023.

I work on large language models (LLMs) and AI agents, with a focus on safety, security, and efficiency.

<span class="anchor" id="selected-works"></span>

# Selected Works

<div class="selected-work" markdown="1">
<a class="selected-work__figure" href="{{ '/images/selected-works/streamguard.png' | relative_url }}" target="_blank" rel="noopener" aria-label="View StreamGuard framework figure at full size">
  <img src="{{ '/images/selected-works/streamguard.png' | relative_url }}" alt="StreamGuard workflow: self-review of partial generations followed by continuation or safety prompt insertion." width="1445" height="1020" loading="lazy" decoding="async">
</a>
<div class="selected-work__text" markdown="1">

## LLM Safety - StreamGuard

[Paper](https://doi.org/10.1007/978-981-95-4109-6_21)

Designed and implemented **StreamGuard**, a lightweight, plug-and-play decoding-time defense against jailbreak attacks. StreamGuard self-reviews partial generations and inserts safety prompts when unsafe content is detected, without fine-tuning. Across six model-attack settings, it achieved a mean attack success rate of **1.7%**, compared with **20.3%** for the strongest defense baseline and **60.3%** without defense.

</div>
</div>

<div class="selected-work" markdown="1">
<a class="selected-work__figure" href="{{ '/images/selected-works/a2m.png' | relative_url }}" target="_blank" rel="noopener" aria-label="View A2M framework figure at full size">
  <img src="{{ '/images/selected-works/a2m.png' | relative_url }}" alt="A2M framework: metadata optimization in the Attraction phase and trace-guided payload refinement in the Manipulation phase." width="1368" height="1029" loading="lazy" decoding="async">
</a>
<div class="selected-work__text" markdown="1">

## Agent Security - A2M

[Paper](https://arxiv.org/abs/2609.26761)

Designed and implemented **A2M (Attraction to Manipulation)**, a two-stage black-box attack that optimizes tool metadata to increase selection likelihood and then refines return payloads using execution traces to manipulate downstream reasoning. On LiveMCPBench, A2M achieved a mean ASR of **74.4%** across information exfiltration, unauthorized environment modification, and reasoning derailment objectives, and increased token consumption by **32.4x** on a separate token-wasting objective. The optimized attacks also transferred effectively to unseen models.

</div>
</div>

<div class="selected-work" markdown="1">
<a class="selected-work__figure" href="{{ '/images/selected-works/growing-harness.png' | relative_url }}" target="_blank" rel="noopener" aria-label="View Growing Harness framework figure at full size">
  <img src="{{ '/images/selected-works/growing-harness.png' | relative_url }}" alt="Growing Harness framework: a minimal scaffold grows through failure tracing, localized code repairs, and held-out evaluation with rollback." width="1543" height="718" loading="lazy" decoding="async">
</a>
<div class="selected-work__text" markdown="1">

## Agent Efficiency - Growing Harness

**AAAI 2027 (Accepted)**. Acceptance rate: 13.2%. [Paper](https://arxiv.org/abs/2609.26760)

Designed and implemented **Growing Harness**, a failure-guided framework that starts from a strategy-free scaffold and incrementally grows into an executable agent harness through function-level execution traces and localized code edits. This shifts recurring control logic from LLM inference to reusable program code. Across six benchmark-model settings, it achieved a mean task success rate of **42.2%**, compared with **23.6%** for a ReAct-style Tool-Calling baseline, while reducing LLM calls by **76.0-91.8%** and inference cost by **74.4-98.6%**.

</div>
</div>

<span class="anchor" id="publications"></span>

# Publications

1. **Grow the Harness, Not the Context: From Strategy-Free Scaffolds to Reusable Specialist Agents**<br>
   <u>Laizhen Li</u>, Jiarui Li, Juanjuan Zhao, Kejiang Ye, Ye Li, Cheng-zhong Xu, and Xitong Gao.<br>
   **AAAI 2027 (Accepted)**. Acceptance rate: 13.2%. [Paper](https://arxiv.org/abs/2609.26760)

2. **A2M: Trace-Optimized Agent Hijacking in the MCP Ecosystem**<br>
   <u>Laizhen Li</u>, Xuan Wang, Peicheng Zhao, Juanjuan Zhao, Kejiang Ye, Cheng-zhong Xu, and Xitong Gao.<br>
   **AACL-IJCNLP 2026 (Main Conference, Oral Presentation)**. [Paper](https://arxiv.org/abs/2609.26761)

3. **StreamGuard: A Streaming-based Defense Against Jailbreaking Attacks in Large Language Models**<br>
   <u>Laizhen Li</u>, Xitong Gao, Xuan Wang, Juanjuan Zhao, and Kejiang Ye.<br>
   **ICONIP 2025**. [Paper](https://doi.org/10.1007/978-981-95-4109-6_21)

4. **JADE: Jailbreak-Aware Dynamic Defense Enhancer for LLMs via Reinforcement Learning**<br>
   Peicheng Zhao, <u>Laizhen Li</u>, Xitong Gao, Juanjuan Zhao, and Kejiang Ye.<br>
   **IEEE BigData 2025**. [Paper](https://doi.org/10.1109/BigData66926.2025.11400893)
