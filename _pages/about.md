---
permalink: /
title: ""
excerpt: "Laizhen Li is a master's student at UCAS / SIAT working on LLM safety, agent security, and efficient agent systems. Applying to CS PhD programs for Fall 2027."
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
  <p class="site-intro__status">
    Applying to CS PhD programs for <strong>Fall 2027</strong>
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

I work on large language models (LLMs) and AI agents, with a focus on safety, security, and efficiency. I am currently applying to CS PhD programs starting in Fall 2027.

<span class="anchor" id="news"></span>

# News

<!-- TODO: add the exact notification date in place of the year once confirmed. -->

- **2026** — *Grow the Harness, Not the Context* accepted to **AAAI 2027** (acceptance rate 13.2%).
- **2026** — *A2M: Trace-Optimized Agent Hijacking in the MCP Ecosystem* accepted to **AACL-IJCNLP 2026**, Main Conference, Oral Presentation.
- **2025** — *StreamGuard: A Streaming-based Defense Against Jailbreaking Attacks in Large Language Models* accepted to **ICONIP 2025**.
- **2025** — *JADE: Jailbreak-Aware Dynamic Defense Enhancer for LLMs via Reinforcement Learning* accepted to **IEEE BigData 2025**.

<span class="anchor" id="publications"></span>

# Publications

<div class="pub">
<p class="pub__title">Grow the Harness, Not the Context: From Strategy-Free Scaffolds to Reusable Specialist Agents</p>
<p class="pub__authors"><strong>Laizhen Li</strong>, Jiarui Li, Juanjuan Zhao, Kejiang Ye, Ye Li, Cheng-zhong Xu, and Xitong Gao.</p>
<p class="pub__meta"><strong>AAAI 2027</strong> (Accepted). Acceptance rate: 13.2%. <a href="https://arxiv.org/abs/2609.26760">Paper</a></p>
<details class="pub__more">
<summary>Abstract &amp; key results</summary>
<a class="pub__figure" href="{{ '/images/selected-works/growing-harness.png' | relative_url }}" target="_blank" rel="noopener">
<img src="{{ '/images/selected-works/growing-harness.png' | relative_url }}" alt="Growing Harness framework: a minimal scaffold grows through failure tracing, localized code repairs, and held-out evaluation with rollback." width="1543" height="718" loading="lazy" decoding="async">
</a>
<p>Designed and implemented <strong>Growing Harness</strong>, a failure-guided framework that starts from a strategy-free scaffold and incrementally grows into an executable agent harness through function-level execution traces and localized code edits. This shifts recurring control logic from LLM inference to reusable program code. Across six benchmark-model settings, it achieved a mean task success rate of <strong>42.2%</strong>, compared with <strong>23.6%</strong> for a ReAct-style Tool-Calling baseline, while reducing LLM calls by <strong>76.0-91.8%</strong> and inference cost by <strong>74.4-98.6%</strong>.</p>
</details>
</div>

<div class="pub">
<p class="pub__title">A2M: Trace-Optimized Agent Hijacking in the MCP Ecosystem</p>
<p class="pub__authors"><strong>Laizhen Li</strong>, Xuan Wang, Peicheng Zhao, Juanjuan Zhao, Kejiang Ye, Cheng-zhong Xu, and Xitong Gao.</p>
<p class="pub__meta"><strong>AACL-IJCNLP 2026</strong> (Main Conference, Oral Presentation). <a href="https://arxiv.org/abs/2609.26761">Paper</a> · <a href="https://github.com/Lilaizhen/A2M">Code</a></p>
<details class="pub__more">
<summary>Abstract &amp; key results</summary>
<a class="pub__figure" href="{{ '/images/selected-works/a2m.png' | relative_url }}" target="_blank" rel="noopener">
<img src="{{ '/images/selected-works/a2m.png' | relative_url }}" alt="A2M framework: metadata optimization in the Attraction phase and trace-guided payload refinement in the Manipulation phase." width="1368" height="1029" loading="lazy" decoding="async">
</a>
<p>Designed and implemented <strong>A2M (Attraction to Manipulation)</strong>, a two-stage black-box attack that optimizes tool metadata to increase selection likelihood and then refines return payloads using execution traces to manipulate downstream reasoning. On LiveMCPBench, A2M achieved a mean ASR of <strong>74.4%</strong> across information exfiltration, unauthorized environment modification, and reasoning derailment objectives, and increased token consumption by <strong>32.4x</strong> on a separate token-wasting objective. The optimized attacks also transferred effectively to unseen models.</p>
</details>
</div>

<div class="pub">
<p class="pub__title">StreamGuard: A Streaming-based Defense Against Jailbreaking Attacks in Large Language Models</p>
<p class="pub__authors"><strong>Laizhen Li</strong>, Xitong Gao, Xuan Wang, Juanjuan Zhao, and Kejiang Ye.</p>
<p class="pub__meta"><strong>ICONIP 2025</strong>. <a href="https://doi.org/10.1007/978-981-95-4109-6_21">Paper</a> · <a href="https://github.com/Lilaizhen/StreamGuard">Code</a></p>
<details class="pub__more">
<summary>Abstract &amp; key results</summary>
<a class="pub__figure" href="{{ '/images/selected-works/streamguard.png' | relative_url }}" target="_blank" rel="noopener">
<img src="{{ '/images/selected-works/streamguard.png' | relative_url }}" alt="StreamGuard workflow: self-review of partial generations followed by continuation or safety prompt insertion." width="1445" height="1020" loading="lazy" decoding="async">
</a>
<p>Designed and implemented <strong>StreamGuard</strong>, a lightweight, plug-and-play decoding-time defense against jailbreak attacks. StreamGuard self-reviews partial generations and inserts safety prompts when unsafe content is detected, without fine-tuning. Across six model-attack settings, it achieved a mean attack success rate of <strong>1.7%</strong>, compared with <strong>20.3%</strong> for the strongest defense baseline and <strong>60.3%</strong> without defense.</p>
</details>
</div>

<div class="pub">
<p class="pub__title">JADE: Jailbreak-Aware Dynamic Defense Enhancer for LLMs via Reinforcement Learning</p>
<p class="pub__authors">Peicheng Zhao, <strong>Laizhen Li</strong>, Xitong Gao, Juanjuan Zhao, and Kejiang Ye.</p>
<p class="pub__meta"><strong>IEEE BigData 2025</strong>. <a href="https://doi.org/10.1109/BigData66926.2025.11400893">Paper</a></p>
</div>
