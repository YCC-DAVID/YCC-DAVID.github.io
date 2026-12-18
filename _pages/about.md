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


# 🔥 News
- **ICLR 2027**: &nbsp;🎉 My paper [BitNest](https://arxiv.org/abs/2610.02800) has been accepted at ICLR 2027! [Project page](https://ycc-david.github.io/BitNest/)
- *2026.12*: &nbsp;🎉 My [ProxyPilot](https://ycc-david.github.io/ProxyPilot/) [preprint](https://arxiv.org/abs/2612.12375) explores how physical adversarial patches affect robot policies.
- *2026.12*: &nbsp;🎉 Our [PAT preprint](https://arxiv.org/abs/2612.04896) introduces a local agent that teaches its own vision-language-action model.
- *2026.10*: &nbsp;🎉 My [BitNest](https://ycc-david.github.io/BitNest/) [preprint](https://arxiv.org/abs/2610.02800) explores how sharing weights between draft and target models reduces memory use during LLM inference.
- *2026.09*: &nbsp;🎉 Our [AnchorReasoning preprint](https://arxiv.org/abs/2609.28366) introduces a dataset for visual grounding and causal reasoning in rare driving scenarios.
- *2026.05*: &nbsp;🎉 Our [PhyWorld preprint](https://arxiv.org/abs/2605.19242) introduces a world model for generating videos that follow the laws of physics.
- *2026.05*: &nbsp;🎉🎉My paper is accepted to GLSVLSI 2026.
- *2026.02*: &nbsp;🎉🎉Our paper is accepted to CVPR 2026.
- *2025.08*: &nbsp;🎉🎉Join University of Georgia School of computing as a PhD student.
- *2024.05*: &nbsp;🎉🎉Graduate from Ohio State University, ECE Department for Master degree.
- *2021.06*: &nbsp;🎉🎉Graduate from Chang'an University, for Bacholer.

# 📝 Publications 

<div class="my-publications">

  <div class="my-publication">
    <img class="my-pub-thumb" src="images/papers/bitnest.png" alt="" loading="lazy" decoding="async" />
    <div class="my-pub-info">
      <div class="my-pub-tag">ICLR 2027</div>
      <p class="my-pub-title"><a href="https://arxiv.org/abs/2610.02800">BitNest: Bit-Nested Speculative Decoding for Memory-Efficient LLM Inference Acceleration</a></p>
      <p class="my-pub-authors"><strong>Chence Yang</strong>, N Cheng, A Akbari, Q Tan, Q Zhu, C Zhang, C Yang, Y Wang, W Niu, J Wang, J Lu, G Yuan</p>
      <p class="my-pub-venue">Accepted at the International Conference on Learning Representations (ICLR), 2027</p>
    </div>
  </div>

  <div class="my-publication">
    <img class="my-pub-thumb" src="images/papers/proxypilot.png" alt="" loading="lazy" decoding="async" />
    <div class="my-pub-info">
      <div class="my-pub-tag">arXiv 2026</div>
      <p class="my-pub-title"><a href="https://arxiv.org/abs/2612.12375">ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies</a></p>
      <p class="my-pub-authors"><strong>Chence Yang</strong>, Y Lei, X Yang, J Luo, Y Gao, C Zhang, J Lin, W Chen, Y Wang, G Yuan</p>
      <p class="my-pub-venue">arXiv preprint arXiv:2612.12375, 2026</p>
    </div>
  </div>

  <div class="my-publication">
    <img class="my-pub-thumb" src="images/papers/pat.png" alt="" loading="lazy" decoding="async" />
    <div class="my-pub-info">
      <div class="my-pub-tag">arXiv 2026</div>
      <p class="my-pub-title"><a href="https://arxiv.org/abs/2612.04896">PAT: A Local Physical Agent That Teaches Its Own VLA</a></p>
      <p class="my-pub-authors">J Lin, S Ma, Y Qi, J Luo, X Yang, <strong>Chence Yang</strong>, S Fang, G Yuan, Y Wang</p>
      <p class="my-pub-venue">arXiv preprint arXiv:2612.04896, 2026</p>
    </div>
  </div>

  <div class="my-publication">
    <img class="my-pub-thumb" src="images/papers/anchor.png" alt="" loading="lazy" decoding="async" />
    <div class="my-pub-info">
      <div class="my-pub-tag">arXiv 2026</div>
      <p class="my-pub-title"><a href="https://arxiv.org/abs/2609.28366">AnchorReasoning: A Visual Grounding and Causal Reasoning Dataset in Long-Tail Autonomous Driving Scenarios</a></p>
      <p class="my-pub-authors">Z Bao, W Zhao, T Zhu, H Que, <strong>Chence Yang</strong>, G Yuan, Q Li</p>
      <p class="my-pub-venue">arXiv preprint arXiv:2609.28366, 2026</p>
    </div>
  </div>

  <div class="my-publication">
    <img class="my-pub-thumb" src="images/papers/phyworld.png" alt="" loading="lazy" decoding="async" />
    <div class="my-pub-info">
      <div class="my-pub-tag">arXiv 2026</div>
      <p class="my-pub-title"><a href="https://arxiv.org/abs/2605.19242">PhyWorld: Physics-Faithful World Model for Video Generation</a></p>
      <p class="my-pub-authors">P Zhao, J Lin, T Rupprecht, Arash Akbari, <strong>Chence Yang</strong>, R Chowdhury, E Motamedi, Arman Akbari, Y He, C Wang, G Yuan, W Chen, Y Wang</p>
      <p class="my-pub-venue">arXiv preprint arXiv:2605.19242, 2026</p>
    </div>
  </div>

  <div class="my-publication">
    <img class="my-pub-thumb" src="images/papers/freezing.png" alt="Training stages before and after layer freezing and activation compression" loading="lazy" decoding="async" />
    <div class="my-pub-info">
      <div class="my-pub-tag">GLSVLSI 2026</div>
      <p class="my-pub-title"><a href="https://arxiv.org/abs/2508.15033">Rethinking the Potential of Layer Freezing for DNN Training Efficiency</a></p>
      <p class="my-pub-authors"><strong>Chence Yang</strong>, N Cheng, C Zhang, L Lu, Q Tan, S Li, A Li, X Tang, S Huang, ...</p>
      <p class="my-pub-venue">Proceedings of the Great Lakes Symposium on VLSI, 2026, 772–778</p>
    </div>
  </div>

  <div class="my-publication">
    <img class="my-pub-thumb" src="images/papers/roots.png" alt="" loading="lazy" decoding="async" />
    <div class="my-pub-info">
      <div class="my-pub-tag">CVPR 2026</div>
      <p class="my-pub-title"><a href="https://arxiv.org/abs/2603.06640">Roots Beneath the Cut: Uncovering the Risk of Concept Revival in Pruning-Based Unlearning for Diffusion Models</a></p>
      <p class="my-pub-authors">C Zhang, Z Ding, <strong>Chence Yang</strong>, J Liu, X Zhai, S Huang, B Li, X Ma, J Lu, G Yuan</p>
      <p class="my-pub-venue">Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2026</p>
    </div>
  </div>

  <div class="my-publication">
    <img class="my-pub-thumb" src="images/papers/iccad.png" alt="Random number generator shift and lookup table" loading="lazy" decoding="async" />
    <div class="my-pub-info">
      <div class="my-pub-tag">ICCAD 2025</div>
      <p class="my-pub-title"><a href="https://arxiv.org/abs/2504.20314">Perturbation-efficient zeroth-order optimization for hardware-friendly on-device training</a></p>
      <p class="my-pub-authors">Q Tan, SE Chang, R Xia, H Ji, <strong>Chence Yang</strong>, C Zhang, J Liu, Z Zhan, Z Fang, ...</p>
      <p class="my-pub-venue">IEEE/ACM International Conference On Computer Aided Design, 2025</p>
    </div>
  </div>

  <div class="my-publication">
    <img class="my-pub-thumb" src="images/papers/unlearning.svg" alt="" loading="lazy" decoding="async" />
    <div class="my-pub-info">
      <div class="my-pub-tag">GLSVLSI 2025</div>
      <p class="my-pub-title"><a href="https://doi.org/10.1145/3716368.3735273">Towards memory-efficient and sustainable machine unlearning on edge using zeroth-order optimizer</a></p>
      <p class="my-pub-authors">C Zhang, <strong>Chence Yang</strong>, Q Tan, J Liu, A Li, Y Wang, J Lu, J Wang, G Yuan</p>
      <p class="my-pub-venue">Proceedings of the Great Lakes Symposium on VLSI, 2025, 227–232</p>
    </div>
  </div>

  <div class="my-publication">
    <img class="my-pub-thumb" src="images/papers/sram.svg" alt="" loading="lazy" decoding="async" />
    <div class="my-pub-info">
      <div class="my-pub-tag">J-ESTCS 2025</div>
      <p class="my-pub-title"><a href="https://doi.org/10.1109/JETCAS.2025.3646841">A CMOS Compatible Energy Efficient 6T NV-SRAM Based Accelerator Employing Binary Neural Networks in 22 nm FDSOI Technology</a></p>
      <p class="my-pub-authors">UH Irin, MM Azmir, MR Sarkar, <strong>Chence Yang</strong>, G Yuan, Y Yi, J Wang</p>
      <p class="my-pub-venue">IEEE Journal on Emerging and Selected Topics in Circuits and Systems, 2025</p>
    </div>
  </div>

  <div class="my-publication">
    <img class="my-pub-thumb" src="images/papers/phase.png" alt="Phase measurement and signal processing pipeline" loading="lazy" decoding="async" />
    <div class="my-pub-info">
      <div class="my-pub-tag">Sensors &amp; Transducers 2021</div>
      <p class="my-pub-title"><a href="https://sensorsportal.com/HTML/ST_JOURNAL/PDF_Files/P_3248.pdf">A measurement method considering both phase noise and full frequency stability</a></p>
      <p class="my-pub-authors">W Zhou, M Miao, H Liu, <strong>Chence Yang</strong>, B Qu</p>
      <p class="my-pub-venue">Sensors &amp; Transducers, 254(7), 22–30, 2021</p>
    </div>
  </div>

</div>

# 📖 Educations
- *2025.08 - now* &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Athens, Georgia United State

  PhD student in School of Computing @ University of Georgia
  
- *2022.08 - 2024.05* &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   Columbus, Ohio United State

  Master student in Electrical and Computing Engineering @ The Ohio State University
  
- *2017.09 - 2021.06* &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Xi'an, Shaanxi China

  Undergraduate student in ECE @ Chang'an University(长安大学)

# 💻 Internships
- *2019.05 - 2019.07*,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Fuzhou, China
  
   Assitant Engineer, Fuzhou BOE Optoelectronic Technology Co.LTD.
