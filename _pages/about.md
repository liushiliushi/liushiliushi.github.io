---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am a PhD candidate in the School of Computing at National University of Singapore (NUS), advised by Prof. [Bryan Hooi](https://bhooi.github.io/). Prior to that, I received my Master's degree at Beijing University of Posts and Telecommunications, jointly advised by Prof. [Chuan Shi](http://www.shichuan.org/) and Prof. [Xiao Wang](https://wangxiaocs.github.io/). I study how large language model agents learn from experience and improve over time.


# 🔥 News
- *2026.12*: &nbsp; [APEX](https://openreview.net/forum?id=ncKzSlyejW) was selected for an <strong style="color:#e74d3c">🗣️ Oral</strong> presentation at the [NeurIPS 2026 CL4FMAgents Workshop](https://neurips26-cl4fmagents.github.io/#schedule).
- *2026.12*: &nbsp; TACT and ApodexEval appeared at NeurIPS 2026.
- *2026.10*: &nbsp; We released [Learn2Play Bench](https://liushiliushi.github.io/learn2play-bench-website/) to test how agents learn unfamiliar games from experience.
- *2026.10*: &nbsp; Our [personalization study](https://aclanthology.org/2026.findings-emnlp.2378/) appeared in Findings of EMNLP 2026.
- *2026.04*: &nbsp; ICML 2026 accepted two papers, including JitRL <strong style="color:#e74d3c">🌟 Spotlight (Top 2.2%)</strong>.
- *2026.01*: &nbsp; ICLR 2026 accepted EvoTest.


# 📝 Publications

<style>
.page__content .publication {
  padding: 1.05em 0;
  overflow-wrap: anywhere;
  break-inside: avoid;
}
.publication + .publication { border-top: 1px solid #e4e9ef; }
.page__content .publication p {
  margin: 0;
  color: #505c68;
  font-size: max(14px, .94em);
  line-height: 1.48;
}
.page__content .publication p + p { margin-top: .26em; }
.page__content .publication p:first-child {
  font-size: max(16px, 1.09em);
  font-weight: 700;
  line-height: 1.35;
}
.page__content .publication p:last-child {
  font-size: max(14px, .9em);
  color: #48596a;
}
.publication strong { color: #263646; white-space: nowrap; }
.publication p:last-child strong { color: #b63b28; display: inline-block; }
.page__content .publication a {
  color: #204e94;
  text-decoration: none;
  text-underline-offset: .16em;
}
.page__content .publication p:last-child a:first-child { color: inherit; }
.page__content .publication a:hover,
.page__content .publication a:focus-visible {
  color: #153d7b;
  text-decoration: underline;
}
</style>

<div class="publication" markdown="1">

[APEX: Sustaining Exploration in Self-Evolving LLM Agents](https://openreview.net/forum?id=ncKzSlyejW)

**Yibo Li**, Jiashuo Yang, Zhi Zheng, Zhiyuan Hu, Yuan Sui, Shizun Wang, Yufei He, Bryan Hooi

[NeurIPS 2026 CL4FMAgents Workshop](https://neurips26-cl4fmagents.github.io/#schedule) <strong>Oral</strong> · [arXiv](https://arxiv.org/abs/2605.21240)

</div>

<div class="publication" markdown="1">

[Learn2Play Bench: How Well Do LLM Agents Learn from Experience in Unfamiliar Environments?](https://arxiv.org/abs/2610.08215)

**Yibo Li**, Jinhang Qiu, Zhi Zheng, Qianyun Guo, Jiaying Wu, Shuo Ji, Bryan Hooi

<span>Preprint</span> · [Project page](https://liushiliushi.github.io/learn2play-bench-website/)

</div>

<div class="publication" markdown="1">

[TACT: Mitigating Overthinking and Overacting in Coding Agents via Activation Steering](https://arxiv.org/abs/2605.05980)

Yuan Sui, Yulin Chen, **Yibo Li**, Xue Jiang, Yufei He, Yihong Dong, Xiaoxin He, Tianyu Gao, Bryan Hooi

[NeurIPS 2026](https://neurips.cc/virtual/2026/poster/150484)

</div>

<div class="publication" markdown="1">

[ApodexEval: Benchmarking Multimodal Deep Research Agents in Process and Outcome](https://openreview.net/forum?id=iGWauw47NW)

Fangda Ye, Yuxin Hu, Pengxiang Zhu, **Yibo Li**, Ziqi Jin, Yao Xiao, Yibo Wang, Lei Wang, Zhen Zhang, Lu Wang, Yue Deng, Bin Wang, Yifan Zhang, Liangcai Su, Xinyu Wang, He Zhao, Chen Wei, Qiang Ren, Bryan Hooi, Bo An, Shuicheng Yan, Lidong Bing

[NeurIPS 2026, Evaluations and Datasets Track](https://neurips.cc/virtual/2026/poster/139149) · [arXiv (MiroEval)](https://arxiv.org/abs/2603.28407)

</div>

<div class="publication" markdown="1">

[Towards Natural Personalization: Evaluating Long-Horizon Preference Following in Personalized User-LLM Interactions](https://arxiv.org/abs/2603.04191)

Qianyun Guo, **Yibo Li**, Yue Liu, Bryan Hooi

[Findings of EMNLP 2026](https://aclanthology.org/2026.findings-emnlp.2378/)

</div>

<div class="publication" markdown="1">

[Just-In-Time Reinforcement Learning: Continual Learning in LLM Agents Without Gradient Updates](https://arxiv.org/abs/2601.18510)

**Yibo Li**, Zijie Lin, Ailin Deng, Xuan Zhang, Yufei He, Shuo Ji, Tri Cao, Bryan Hooi

ICML 2026 <strong>Spotlight (Top 2.2%)</strong><br>
[ICLR 2026 MemAgents Workshop](https://openreview.net/forum?id=us2YPNouOm) <strong>Oral</strong>

</div>

<div class="publication" markdown="1">

[Memory is Reconstructed, Not Retrieved: Graph Memory for LLM Agents](https://arxiv.org/abs/2606.06036)

Shuo Ji, **Yibo Li**, Bryan Hooi

ICML 2026

</div>

<div class="publication" markdown="1">

[WARD: Adversarially Robust Defense of Web Agents Against Prompt Injections](https://arxiv.org/abs/2605.15030)

Tri Cao, Yulin Chen, Hieu Cao, **Yibo Li**, Khoi Le, Thong Nguyen, Yuexin Li, Yufei He, Yue Liu, Shuicheng Yan, Bryan Hooi

[ICML 2026 AIWILD Workshop](https://openreview.net/forum?id=wjnoc49RpR)

</div>

<div class="publication" markdown="1">

[WebAgentGuard: A Reasoning-Driven Guard Model for Detecting Prompt Injection Attacks in Web Agents](https://arxiv.org/abs/2604.12284)

Yulin Chen, Tri Cao, Haoran Li, Yue Liu, **Yibo Li**, Yufei He, Le Minh Khoi, Yangqiu Song, Shuicheng Yan, Bryan Hooi

[ICML 2026 AIWILD Workshop](https://openreview.net/forum?id=jM8p3cBjNF)

</div>

<div class="publication" markdown="1">

[Meta-TTL: Meta-Learning Self-Improvement Policies for Language Agents](https://arxiv.org/abs/2604.00830)

Zhanzhi Lou, Hui Chen, **Yibo Li**, Qian Wang, Bryan Hooi

Preprint

</div>

<div class="publication" markdown="1">

[GuardReasoner-Omni: A Reasoning-based Multi-modal Guardrail for Text, Image, Video, and Audio](https://arxiv.org/pdf/2602.03328)

Zhenhao Zhu*, Yue Liu*, Yanpei Guo, Wenjie Qu, Cancan Chen, Yufei He, **Yibo Li**, Yulin Chen, Tianyi Wu, Huiying Xu, Xinzhong Zhu, Jiaheng Zhang

[ICLR 2026 Trustworthy AI Workshop](https://openreview.net/forum?id=lMU7QgKFtk)

</div>

<div class="publication" markdown="1">

[EvoClinician: A Self-Evolving Agent for Multi-Turn Medical Diagnosis via Test-Time Evolutionary Learning](https://arxiv.org/abs/2601.22964)

Yufei He, Juncheng Liu, Zhiyuan Hu, Yulin Chen, Yue Liu, Yuan Sui, **Yibo Li**, Nuo Chen, Jun Hu, Bryan Hooi, Xinxing Xu, Jiang Bian

Preprint

</div>

<div class="publication" markdown="1">

[EvoTest: Evolutionary Test-Time Learning for Self-Improving Agentic Systems](https://arxiv.org/abs/2510.13220)

Yufei He, Juncheng Liu, Yue Liu, **Yibo Li**, Tri Cao, Zhiyuan Hu, Xinxing Xu, Bryan Hooi

ICLR 2026

</div>

<div class="publication" markdown="1">

[ConfTuner: Training Large Language Models to Express Their Confidence Verbally](https://arxiv.org/abs/2508.18847)

**Yibo Li**, Miao Xiong, Jiaying Wu, Bryan Hooi

NeurIPS 2025

</div>

<div class="publication" markdown="1">

[MLR-Bench: Evaluating AI Agents on Open-Ended Machine Learning Research](https://arxiv.org/abs/2505.19955)

Hui Chen, Miao Xiong, Yujie Lu, Wei Han, Ailin Deng, Yufei He, Jiaying Wu, **Yibo Li**, Yue Liu, Bryan Hooi

NeurIPS 2025

</div>

<div class="publication" markdown="1">

[AuCoGNN: Enhancing Graph Fairness Learning under Distribution Shifts with Automated Graph Generation](https://ieeexplore.ieee.org/abstract/document/11080132)

Xiao Wang, **Yibo Li**, Yujie Xing, Shaohua Fan, Chuan Shi

TKDE 2025

</div>

<div class="publication" markdown="1">

[Advancing Molecular Graph-Text Pre-training via Fine-grained Alignment](https://arxiv.org/abs/2409.14106)

**Yibo Li**, Yuan Fang, Mengmei Zhang, Chuan Shi

KDD 2025

</div>

<div class="publication" markdown="1">

[Graph foundation models: Concepts, opportunities and challenges](https://smufang.github.io/paper/TPAMI25_GFM.pdf)

Jiawei Liu, Cheng Yang, Zhiyuan Lu, Junze Chen, **Yibo Li**, Mengmei Zhang, Ting Bai, Yuan Fang, Lichao Sun, Philip S. Yu, Chuan Shi

TPAMI 2025

</div>

<div class="publication" markdown="1">

[Graph Fairness Learning under Distribution Shifts](https://arxiv.org/pdf/2401.16784)

**Yibo Li**, Xiao Wang, Yujie Xing, Shaohua Fan, Ruijia Wang, Yaoqi Liu, Chuan Shi

WWW 2024

</div>

<div class="publication" markdown="1">

[A Generalized Neural Diffusion Framework on Graphs](https://ojs.aaai.org/index.php/AAAI/article/view/28716/29384)

**Yibo Li**, Xiao Wang, Hongrui Liu, Chuan Shi

AAAI 2024

</div>

<div class="publication" markdown="1">

[Less is More: on the Over-Globalizing Problem in Graph Transformers](https://arxiv.org/pdf/2405.01102)

Yujie Xing, Xiao Wang, **Yibo Li**, Hai Huang, Chuan Shi

ICML 2024 <strong>Oral</strong>

</div>

<div class="publication" markdown="1">

[Towards adaptive information fusion in graph convolutional networks](https://ieeexplore.ieee.org/abstract/document/10113741)

Meiqi Zhu, Xiao Wang, Chuan Shi, **Yibo Li**, Junping Du

TKDE 2023

</div>

<div class="publication" markdown="1">

[Space4hgnn: A Novel, Modularized and Reproducible Platform to Evaluate Heterogeneous Graph Neural Network](https://arxiv.org/pdf/2202.09177)

Tianyu Zhao, Cheng Yang, **Yibo Li**, Quan Gan, Zhenyi Wang, Fengqi Liang, Huan Zhao, Yingxia Shao, Xiao Wang, Chuan Shi

SIGIR 2022

</div>

# 🎖 Honors and Awards
- *2022.07* Outstanding Graduate Student Award of Beijing
- *2023.10* The University’s First-Class Scholarship

# 📖 Educations
- *2025.08 - now*, PhD candidate in School of Computing, National University of Singapore, Singapore
- *2022.09 - 2025.06*, Postgraduate in the School of Computer Science, Beijing University of Posts and Telecommunications, Beijing, China
- *2018.09 - 2022.06*, Undergraduate in the School of Computer Science, Beijing University of Posts and Telecommunications, Beijing, China

# 💻 Internships
- *2023.10 - 2024.03*, Singapore Management University, Singapore
