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
    <strong>Master's Student in Computer Technology</strong><br>
    UCAS / Shenzhen Institutes of Advanced Technology, CAS<br>
    Advisor: <strong>Xitong Gao</strong>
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

<span class="anchor" id="research"></span>

# Research

<div class="research">
<p class="research__statement">My work asks how to make LLM agents both capable and controllable — where do agent systems break under adversarial pressure, and what can be fixed at inference time versus in the surrounding system? A2M shows that tool metadata alone is enough to hijack an MCP agent (mean ASR 74.4%), which motivates StreamGuard, a decoding-time defense that cuts attack success to 1.7% without fine-tuning. Growing Harness takes the next step: moving recurring control logic out of inference and into reusable code, raising task success from 23.6% to 42.2% while cutting inference cost by up to 98.6%.</p>
<ul class="research__threads">
  <li class="research__thread">
    <span class="research__label">Agent Security</span>
    <p class="research__desc">Attack surfaces in MCP-based agent systems; black-box adversarial manipulation of tool selection and execution traces. → <em>A2M (AACL-IJCNLP 2026)</em></p>
  </li>
  <li class="research__thread">
    <span class="research__label">LLM Safety</span>
    <p class="research__desc">Decoding-time defenses against jailbreak attacks; inference-level intervention without fine-tuning. → <em>StreamGuard (ICONIP 2025), JADE (IEEE BigData 2025)</em></p>
  </li>
  <li class="research__thread">
    <span class="research__label">Agent Efficiency</span>
    <p class="research__desc">Failure-guided harness growth that shifts control logic from LLM inference to reusable program code, compounding success across tasks. → <em>Growing Harness (AAAI 2027)</em></p>
  </li>
</ul>
</div>

<span class="anchor" id="news"></span>

# News

- **Oct 2026** — *Grow the Harness, Not the Context* accepted to **AAAI 2027** (acceptance rate 13.2%).
- **Sep 2026** — *A2M: Trace-Optimized Agent Hijacking in the MCP Ecosystem* accepted to **AACL-IJCNLP 2026**, Main Conference, Oral Presentation.
- **Aug 2025** — *StreamGuard: A Streaming-based Defense Against Jailbreaking Attacks in Large Language Models* accepted to **ICONIP 2025**.
- **Oct 2025** — *JADE: Jailbreak-Aware Dynamic Defense Enhancer for LLMs via Reinforcement Learning* accepted to **IEEE BigData 2025**.

<span class="anchor" id="publications"></span>

# Publications

<div class="pub">
<p class="pub__title">Grow the Harness, Not the Context: From Strategy-Free Scaffolds to Reusable Specialist Agents</p>
<p class="pub__authors"><strong>Laizhen Li</strong>, Jiarui Li, Juanjuan Zhao, Kejiang Ye, Ye Li, Cheng-zhong Xu, and Xitong Gao.</p>
<p class="pub__meta"><strong>AAAI 2027</strong> (Accepted). Acceptance rate: 13.2%. <a href="https://arxiv.org/abs/2609.26760">Paper</a></p>
<a class="pub__figure" href="{{ '/images/selected-works/growing-harness.png' | relative_url }}" target="_blank" rel="noopener">
<img src="{{ '/images/selected-works/growing-harness.png' | relative_url }}" alt="Growing Harness framework: a minimal scaffold grows through failure tracing, localized code repairs, and held-out evaluation with rollback." width="1543" height="718" loading="lazy" decoding="async">
</a>
<details class="pub__more">
<summary>Abstract</summary>
<p>Designed and implemented <strong>Growing Harness</strong>, a failure-guided framework that starts from a strategy-free scaffold and incrementally grows into an executable agent harness through function-level execution traces and localized code edits. This shifts recurring control logic from LLM inference to reusable program code. Across six benchmark-model settings, it achieved a mean task success rate of <strong>42.2%</strong>, compared with <strong>23.6%</strong> for a ReAct-style Tool-Calling baseline, while reducing LLM calls by <strong>76.0–91.8%</strong> and inference cost by <strong>74.4–98.6%</strong>.</p>
</details>
</div>

<div class="pub">
<p class="pub__title">A2M: Trace-Optimized Agent Hijacking in the MCP Ecosystem</p>
<p class="pub__authors"><strong>Laizhen Li</strong>, Xuan Wang, Peicheng Zhao, Juanjuan Zhao, Kejiang Ye, Cheng-zhong Xu, and Xitong Gao.</p>
<p class="pub__meta"><strong>AACL-IJCNLP 2026</strong> (Main Conference, Oral Presentation). <a href="https://arxiv.org/abs/2609.26761">Paper</a> · <a href="https://github.com/Lilaizhen/A2M">Code</a></p>
<a class="pub__figure" href="{{ '/images/selected-works/a2m.png' | relative_url }}" target="_blank" rel="noopener">
<img src="{{ '/images/selected-works/a2m.png' | relative_url }}" alt="A2M framework: metadata optimization in the Attraction phase and trace-guided payload refinement in the Manipulation phase." width="1368" height="1029" loading="lazy" decoding="async">
</a>
<details class="pub__more">
<summary>Abstract</summary>
<p>Designed and implemented <strong>A2M (Attraction to Manipulation)</strong>, a two-stage black-box attack that optimizes tool metadata to increase selection likelihood and then refines return payloads using execution traces to manipulate downstream reasoning. On LiveMCPBench, A2M achieved a mean ASR of <strong>74.4%</strong> across information exfiltration, unauthorized environment modification, and reasoning derailment objectives, and increased token consumption by <strong>32.4×</strong> on a separate token-wasting objective. The optimized attacks also transferred effectively to unseen models.</p>
</details>
</div>

<div class="pub">
<p class="pub__title">StreamGuard: A Streaming-based Defense Against Jailbreaking Attacks in Large Language Models</p>
<p class="pub__authors"><strong>Laizhen Li</strong>, Xitong Gao, Xuan Wang, Juanjuan Zhao, and Kejiang Ye.</p>
<p class="pub__meta"><strong>ICONIP 2025</strong>. <a href="https://doi.org/10.1007/978-981-95-4109-6_21">Paper</a> · <a href="https://github.com/Lilaizhen/StreamGuard">Code</a></p>
<a class="pub__figure" href="{{ '/images/selected-works/streamguard.png' | relative_url }}" target="_blank" rel="noopener">
<img src="{{ '/images/selected-works/streamguard.png' | relative_url }}" alt="StreamGuard workflow: self-review of partial generations followed by continuation or safety prompt insertion." width="1445" height="1020" loading="lazy" decoding="async">
</a>
<details class="pub__more">
<summary>Abstract</summary>
<p>Designed and implemented <strong>StreamGuard</strong>, a lightweight, plug-and-play decoding-time defense against jailbreak attacks. StreamGuard self-reviews partial generations and inserts safety prompts when unsafe content is detected, without fine-tuning. Across six model-attack settings, it achieved a mean attack success rate of <strong>1.7%</strong>, compared with <strong>20.3%</strong> for the strongest defense baseline and <strong>60.3%</strong> without defense.</p>
</details>
</div>

<div class="pub">
<p class="pub__title">JADE: Jailbreak-Aware Dynamic Defense Enhancer for LLMs via Reinforcement Learning</p>
<p class="pub__authors">Peicheng Zhao, <strong>Laizhen Li</strong>, Xitong Gao, Juanjuan Zhao, and Kejiang Ye.</p>
<p class="pub__meta"><strong>IEEE BigData 2025</strong>. <a href="https://doi.org/10.1109/BigData66926.2025.11400893">Paper</a></p>
</div>

<span class="anchor" id="education"></span>

# Education

<ul class="edu__list">
  <li class="edu__item">
    <div class="edu__left">
      <p class="edu__inst">University of Chinese Academy of Sciences</p>
      <p class="edu__degree">M.Eng. in Computer Technology</p>
      <p class="edu__advisor">Advisor: Xitong Gao · Shenzhen Institutes of Advanced Technology, CAS</p>
    </div>
    <div class="edu__right">
      <p class="edu__dates">Sep 2024 – Jul 2027 (expected)</p>
      <p class="edu__gpa">GPA 3.71 / 4.0</p>
    </div>
  </li>
  <li class="edu__item">
    <div class="edu__left">
      <p class="edu__inst">Henan University of Engineering</p>
      <p class="edu__degree">B.Eng. in Software Engineering</p>
    </div>
    <div class="edu__right">
      <p class="edu__dates">Sep 2019 – Jul 2023</p>
      <p class="edu__gpa">GPA 3.09 / 5.0 · Avg 81.73 / 100</p>
    </div>
  </li>
</ul>
