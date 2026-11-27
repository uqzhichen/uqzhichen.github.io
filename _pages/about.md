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

<!-- ══ TAB 1 — About ════════════════════════════════════════════════ -->
<div class="tab-panel" id="tab-about" role="tabpanel" markdown="1">

<span class='anchor' id='about-me'></span>

My research sits at the frontier of **machine learning** and **computer vision**, driven by a fundamental question: *how can AI reliably recognise and reason about what it has never seen before?* I develop methods in **zero-shot & few-shot learning**, **vision–language models**, **continual learning**, and **generative modelling** — building systems that generalise beyond labelled data and operate robustly in open, ever-changing environments. My work has appeared in top-tier venues including **CVPR**, **ICCV**, **AAAI**, **ACM MM**, **IJCAI**, **NeurIPS**, **PR**, **TMM** and **Nature Portfolio** journals.

I lead interdisciplinary AI projects tackling real-world problems, particularly in **AI for Agriculture** — large-scale crop disease recognition, plant phenotyping, and precision farming tools to help safeguard global food security where label scarcity demands the generalisable models I specialise in. Together, these projects have attracted over **$900K** in competitive funding from **GRDC**, **Department of Education**, **CSIRO**, and the **Queensland Government**.

My research has been recognised with the **Best Student Paper Award at ACM MM 2023**, **Best Student Paper Award at PAKDD 2024**, **1st Place at the CVPPA@ECCV 2024 Challenge**, and the **ECR Research Staff Award at UniSQ 2025**, among others.

<div class="rf-themes">
  <div class="rf-theme">
    <div class="rf-theme__title">Zero-shot &amp; few-shot recognition</div>
    <p class="rf-theme__desc">Recognising and reasoning about concepts never seen in training, from semantic attributes and language.</p>
    <div class="rf-theme__refs">SVIP · ICCV 2025 &nbsp;|&nbsp; GSMFlow · TMM 2022 &nbsp;|&nbsp; SDGZSL · ICCV 2021</div>
  </div>
  <div class="rf-theme">
    <div class="rf-theme__title">Vision–language models &amp; efficient MLLMs</div>
    <p class="rf-theme__desc">Adapting VLMs with few labels, and making multimodal LLMs faster through token pruning and reduction.</p>
    <div class="rf-theme__refs">ECCV 2026 ×2 &nbsp;|&nbsp; CVPR 2026 Findings &nbsp;|&nbsp; Pattern Recognition 2025</div>
  </div>
  <div class="rf-theme">
    <div class="rf-theme__title">Continual &amp; open-world learning</div>
    <p class="rf-theme__desc">Models that keep learning as tasks, domains and classes change, without forgetting or source data.</p>
    <div class="rf-theme__refs">ACM MM 2026 &nbsp;|&nbsp; IJCAI 2025 &nbsp;|&nbsp; SIGIR 2025 &nbsp;|&nbsp; AAAI 2025</div>
  </div>
  <div class="rf-theme">
    <div class="rf-theme__title">AI for agriculture</div>
    <p class="rf-theme__desc">Crop disease recognition, plant phenotyping and large in-the-wild datasets for label-scarce field conditions.</p>
    <div class="rf-theme__refs">PlantSeg · Scientific Data &nbsp;|&nbsp; GWFSS · Plant Phenomics &nbsp;|&nbsp; CVPPA@ECCV 1st</div>
  </div>
</div>

<div class="rf-join">
  <div class="rf-join__label">Prospective students</div>
  <p>I am recruiting <strong>Ph.D. students</strong>, <strong>Master's students</strong>, <strong>Research Assistants</strong> and <strong>Visiting Scholars</strong> in computer vision and applied AI. Please email me with your CV and a short note on which of the directions above interests you.</p>
</div>

<div class="research-tags">
  <span class="tag">Zero-Shot Learning</span>
  <span class="tag">Computer Vision</span>
  <span class="tag">Vision-Language Models</span>
  <span class="tag">AI for Agriculture</span>
  <span class="tag">AI for Healthcare</span>
  <span class="tag">Domain Adaptation</span>
  <span class="tag">Continual Learning</span>
  <span class="tag">Diffusion Models</span>
  <span class="tag">Image/Video Generation</span>
</div>

<span class='anchor' id='news'></span>
# News

- *2026.09*: &nbsp; Our paper [StomataSeg: Semi-Supervised Instance Segmentation for Sorghum Stomatal Components](https://arxiv.org/pdf/2602.00703) has been accepted for publication in Computers and Electronics in Agriculture.

- *2026.08*: &nbsp; I was interviewed by ABC Southern Queensland about the Western Downs Digital Park data centre and regional digital infrastructure.

- *2026.08*: &nbsp; I was invited to serve as a judge for the 2026 Premier's Coding Challenge, organised by the Queensland Government Department of Education.

- *2026.07*: &nbsp; One paper, "Continual Video-MLLM Adaptation over Evolving Domains", has been accepted to the ACM Multimedia 2026 Main Track.

- *2026.06*: &nbsp; Our paper [Synthesizing crop modelling and deep learning for remote estimation of wheat biomass dynamics from multispectral and weather observations](https://doi.org/10.1016/j.aiia.2026.06.007) has been accepted for publication in Artificial Intelligence in Agriculture (IF: 16.1).

- *2026.06*: &nbsp; Our survey paper [On the Element-Wise Representation and Reasoning in Zero-Shot Image Recognition](https://arxiv.org/pdf/2408.04879) has been accepted for publication in Edge Intelligence and Systems.

- *2026.06*: &nbsp; Three papers have been accepted to ECCV 2026.

- *2026.03*: &nbsp; One paper has been accepted to CVPR 2026.

- *2026.02*: &nbsp; One RUIC program project ($100,000) has been granted by the Queensland Government and CSIRO.

- *2026.02*: &nbsp; One AEA Ignite Project ($474,886 grant; $549,886 total incl. $75,000 industry cash contribution) has been granted by the Department of Education.

- *2026.02*: &nbsp; One [GRDC grant ($250,000)](https://grdc.com.au/grdc-investments/investments/investment?code=USQ2605-002BGX) on Exploring Data Efficient Machine Learning for Australian Grains Disease Recognition has been awarded.

- *2025.12*：&nbsp; Our dataset paper [PlantSeg](https://www.nature.com/articles/s41597-025-06513-4) has been accepted to Scientific Data (Nature Portfolio, JCR Q1, IF: 8.7).

- *2025.12*: &nbsp; I gave a talk on AI for Agriculture in the AI4Impact Research Symposium, hosted by UniSQ Business School and SRMIST India.

- *2025.12*: &nbsp; I gave a tutorial on zero-shot learning in [DICTA2025](https://dicta2025.dictaconference.org/workshop_tutorial.html).

<details>
<summary class="news-expand-btn" data-closed-label="Show all news (16 more) ▼" data-open-label="Hide all news ▲">Show all news (16 more) ▼</summary>
<div markdown="1">

- *2025.11*: &nbsp; Our paper on Diffusion Quantization has been accepted to AAAI 2026, paper coming soon. 

- *2025.10*: &nbsp; My first-author paper "Distribution Zero-Shot Learning for Visual recognition" has been accepted to IEEE Transactions on Multimedia (JCR Q1, Core A*, IF:9.7). Paper coming soon.

- *2025.10*: &nbsp; My first-author paper on [Few-Shot Vision-Language Model Adaptation](https://arxiv.org/pdf/2510.09867) has been accepted to the journal Pattern Recognition (JCR Q1, Core A*, IF: 9.1).

- *2025.10*: &nbsp; My first author paper on [Single-Image Editing](https://arxiv.org/pdf/2408.03355) has been accepted to the Special Issue: Beneficial Noise Learning in the journal Pattern Recognition (JCR Q1) (Core A*).

- *2025.08*: &nbsp; Our [Global Wheat Full Semantic Organ Segmentation (GWFSS) Dataset](https://www.sciencedirect.com/science/article/pii/S2643651525000901) has been accepted to Plant Phenomics (JCR Q1, IF: 8.2, No.1 Journal for Phenotyping). [Project Page](https://www.global-wheat.com/gwfss.html)

- *2025.08*: &nbsp; Our benchmark on [video generative models for video retrieval](https://arxiv.org/pdf/2507.02316) has been accepted to ACM MM Dataset Track. 

- *2025.07*: &nbsp; One paper on Test-Time Adaptation has been accepted to ACM MM 2025. Paper coming soon.

- *2025.06*: &nbsp; My first author paper on [Zero-Shot Learning](https://arxiv.org/abs/2503.10252) has been accepted to ICCV 2025.

- *2025.05*: &nbsp; Serve as Guest Editor for Complex & Intelligent Systems (JCR-Q1) ([Special Issue on Efficient AI for Resource-Constrained and Complex Applications](https://link.springer.com/collections/fcaeibbcig)).

- *2025.04*: &nbsp; One paper on [Continual Learning](https://arxiv.org/pdf/2501.15454) has been accepted to IJCAI 2025.

- *2025.04*: &nbsp; One paper on [Continual Text-to-Video Retrieval](https://arxiv.org/pdf/2503.10111) has been accepted to SIGIR 2025.

- *2025.04*: &nbsp; I have joined the University of Southern Queensland as a Lecturer (Assistant Professor) after working as a Postdoc at UQ for two years.

- *2024.12*: &nbsp; One paper on [Source-free Open-Set Domain Adaptation](https://ojs.aaai.org/index.php/AAAI/article/view/34380/36535) has been accepted to AAAI 2025.

- *2024.10*: &nbsp; One paper on [Class-Agnostic Object Detection](https://arxiv.org/pdf/2406.14924) has been accepted to NeurIPS 2024.

- *2024.09*: &nbsp; Our [Coarse-to-Fine Prototype Refining Network for Point Cloud Completion and Reconstruction](https://arxiv.org/pdf/2409.08443) for CVPPA@ECCV 2024 challenge won the first place solution! 

- *2024.07*: &nbsp; One paper on [In-the-wild Multimodal Disease Recognition](https://dl.acm.org/doi/10.1145/3664647.3680599) has been accepted to ACM MM 2024.

</div>
</details>

</div><!-- /tab-about -->

<!-- ══ TAB 2 — Publications ═════════════════════════════════════════ -->
<div class="tab-panel" id="tab-publications" role="tabpanel" markdown="1">

<span class='anchor' id='publications'></span>
# Publications


<h3>2026</h3> 
<table style="width:100%;border:0px;border-spacing:10px 15px;border-collapse:separate;margin-right:auto;margin-left:auto;">
  <tbody>
    <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="https://uqzhichen.github.io/images/LMMP.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://arxiv.org/pdf/2602.18811">
     <papertitle>Learning Multi-Modal Prototypes for Cross-Domain Few-Shot Object Detection</papertitle>
     </a>
     <br>
     Wanqi Wang, Jingcai Guo, Yuxiang Cai, <strong>Zhi Chen*</strong>
     <br>
     <em>CVPR 2026 Findings (Core A*)</em><br>
     <div><abbr style="background-color:#27ae60"><strong>Few-Shot</strong></abbr></div>
     <a href="https://arxiv.org/pdf/2602.18811">paper</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p>
     </td>
     </tr>
     <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="images/plantmicro.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://arxiv.org/pdf/2606.22497v1">
     <papertitle>Benchmarking Vision-Language Models for Microscopic Plant Image Understanding</papertitle>
     </a>
     <br>
     Tianqi Wei, Xin Yu, <strong>Zhi Chen</strong>, Scott Chapman, Zi Huang
     <br>
     <em>European Conference on Computer Vision (ECCV) 2026 (Core A*)</em><br>
     <div><abbr style="background-color:#16a34a"><strong>AI for Agriculture</strong></abbr></div>
     <a href="https://arxiv.org/pdf/2606.22497v1">arXiv</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p>
     </td>
     </tr>
     <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="images/clse.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://arxiv.org/pdf/2606.24165">
     <papertitle>Spectral Evolution-Guided Token Pruning in Multimodal Large Language Models</papertitle>
     </a>
     <br>
     Bin Chen, Yuxiang Cai, Yadan Luo, Yi Zhang, Jianwei Yin, <strong>Zhi Chen</strong>
     <br>
     <em>European Conference on Computer Vision (ECCV) 2026 (Core A*)</em><br>
     <div><abbr style="background-color:#58D68D"><strong>VLM</strong></abbr></div>
     <a href="https://arxiv.org/pdf/2606.24165">arXiv</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p>
     </td>
     </tr>
     <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="images/priortr.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://arxiv.org/pdf/2606.24156">
     <papertitle>Accelerating Multimodal Large Language Models with Prior-Corrected Token Reduction</papertitle>
     </a>
     <br>
     Zengjie Chen, Yuxiang Cai, Jingcai Guo, Taotao Cai, Jianwei Yin, <strong>Zhi Chen</strong>
     <br>
     <em>European Conference on Computer Vision (ECCV) 2026 (Core A*)</em><br>
     <div><abbr style="background-color:#58D68D"><strong>VLM</strong></abbr></div>
     <a href="https://arxiv.org/pdf/2606.24156">arXiv</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p>
     </td>
     </tr>
     <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="images/daer.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://arxiv.org/pdf/2607.18716">
     <papertitle>Continual Video-MLLM Adaptation over Evolving Domains</papertitle>
     </a>
     <br>
     Rui Cheng, Meixing Shi, Yuxiang Cai*, Jingcai Guo, Jianwei Yin, <strong>Zhi Chen*</strong>
     <br>
     <em>ACM Multimedia 2026 (ACM MM 2026, Core A*)</em><br>
     <div><abbr style="background-color:#58D68D"><strong>VLM</strong></abbr></div>
     <a href="https://arxiv.org/pdf/2607.18716">arXiv</a> / <a href="https://github.com/ChengRui310/DAER" rel="noopener noreferrer">code</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p>
     </td>
     </tr>
     <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="https://uqzhichen.github.io/images/aaai2026.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://ojs.aaai.org/index.php/AAAI/article/view/37841/41803">
     <papertitle>TR-DQ: Time-Rotation Diffusion Quantization</papertitle>
     </a>
     <br>
     Yihua Shao, et al., <strong>Zhi Chen</strong>, Jingcai Guo
     <br>
     <em>The 40th Annual AAAI Conference on Artificial Intelligence AAAI 2026 (Core A*)</em><br>
     <div><abbr style="background-color:#9b59b6"><strong>Diffusion</strong></abbr></div>
     <a href="https://ojs.aaai.org/index.php/AAAI/article/view/37841/41803">paper</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p>
     </td>
     </tr>
     <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="images/specweanet.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://doi.org/10.1016/j.aiia.2026.06.007">
     <papertitle>Synthesizing crop modelling and deep learning for remote estimation of wheat biomass dynamics from multispectral and weather observations</papertitle>
     </a>
     <br>
     Qiaomin Chen*, <strong>Zhi Chen*</strong>, Pengcheng Hu, Bangyou Zheng, Daniel T.L. Smith, Javier Fernandez, Ismail I. Garba, Scott C. Chapman
     <br>
     <em>Artificial Intelligence in Agriculture (2026, IF: 16.1)</em><br>
     <div><abbr style="background-color:#16a34a"><strong>AI for Agriculture</strong></abbr></div>
     <a href="https://doi.org/10.1016/j.aiia.2026.06.007">paper</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p>
     </td>
     </tr>
     <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="images/stomataseg.png" width="180" height="100" alt="Paper figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://arxiv.org/pdf/2602.00703">
     <papertitle>StomataSeg: Semi-Supervised Instance Segmentation for Sorghum Stomatal Components</papertitle>
     </a>
     <br>
     Zhongtian Huang, <strong>Zhi Chen*</strong>, Zi Huang, Xin Yu, Daniel Smith, Chaitanya Purushothama, Erik Van Oosterom, Alex Wu, William Salter, Yan Li, Scott Chapman
     <br>
     <em>Computers and Electronics in Agriculture (2026)</em><br>
     <div><abbr style="background-color:#16a34a"><strong>AI for Agriculture</strong></abbr></div>
     <a href="https://arxiv.org/pdf/2602.00703">arXiv</a> / <a href="https://github.com/Davidhzt/StomataSeg_full" rel="noopener noreferrer">code</a> / <a href="https://zenodo.org/records/18216859" rel="noopener noreferrer">dataset</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p>
     </td>
     </tr>
    <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="https://uqzhichen.github.io/images/distzsl.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://ieeexplore.ieee.org/abstract/document/11441981/">
     <papertitle>Distributed Zero-Shot Learning for Visual Recognition</papertitle>
     </a>
     <br>
     <strong>Zhi Chen</strong>, Yadan Luo, Zi Huang, Jingjing Li, Sen Wang, Xin Yu
     <br>
     <em>IEEE Transactions on Multimedia (Core A*, IF: 9.7)</em><br>
     <div><abbr style="background-color:#fcce03"><strong>ZSL</strong></abbr></div>
     <a href="https://ieeexplore.ieee.org/abstract/document/11441981/">paper</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
     </tr>
    <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="https://uqzhichen.github.io/images/survey2.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://arxiv.org/pdf/2408.04879">
     <papertitle>On the Element-Wise Representation and Reasoning in Zero-Shot Image Recognition: A Systematic Survey</papertitle>
     </a>
     <br>
     Jingcai Guo, Zhijie Rao, <strong>Zhi Chen</strong>, Jingren Zhou, Dacheng Tao, Song Guo
     <br>
     <em>Edge Intelligence and Systems (EIS)</em><br>
     <div><abbr style="background-color:#58D68D"><strong>ZSL</strong></abbr></div>
     <a href="https://arxiv.org/pdf/2408.04879">arXiv</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p>
     </td>
     </tr>
  </tbody>
</table>
<h3>2025</h3> 
<!-- <table  border="0" style="border: none; border-collapse: collapse; width: 100%; text-align: left;"> -->
<table style="width:100%;border:0px;border-spacing:10px 15px;border-collapse:separate;margin-right:auto;margin-left:auto;">
  <tbody>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/plantseg.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://www.nature.com/articles/s41597-025-06513-4">
    <papertitle>PlantSeg: A Large-Scale In-the-wild Dataset for Plant Disease Segmentation</papertitle>
    </a>
    <br>
    Tianqi Wei, <strong>Zhi Chen</strong>, Xin Yu, Scott Chapman, Paul Melloy, Zi Huang
    <br>
    <em>Scientific Data (Nature Portfolio)</em><br>
    <div><abbr style="background-color:#16a34a"><strong>AI for Agriculture</strong></abbr></div>
    <a href="https://www.nature.com/articles/s41597-025-06513-4">Paper</a> / <a href="https://github.com/tqwei05/PlantSeg" rel="noopener noreferrer">code</a> / <a href="https://zenodo.org/records/13762907" rel="noopener noreferrer">dataset</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/capel.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://www.sciencedirect.com/science/article/pii/S0031320325012592">
    <papertitle>Cluster-Aware Prompt Ensemble Learning for Few-Shot Vision-Language Model Adaptation</papertitle>
    </a>
    <br>
    <strong>Zhi Chen</strong>, Xin Yu, Xiaohui Tao, Yan Li, Zi Huang
    <br>
    <em>Pattern Recognition (PR) (Core A*) (IF: 9.1)</em><br>
    <div><abbr style="background-color:#58D68D"><strong>VLM</strong></abbr></div>
    <a href="https://www.sciencedirect.com/science/article/pii/S0031320325012592">Paper</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
        <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/fastedit.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://www.sciencedirect.com/science/article/pii/S0031320325012464">
    <papertitle>FastEdit: Fast Text-Guided Single-Image Editing via Semantic-Aware Diffusion Fine-Tuning</papertitle>
    </a>
    <br>
    <strong>Zhi Chen</strong>, Zecheng Zhao, Yadan Luo, Yan Li, Xiaohui Tao, Zi Huang
    <br>
    <em>Pattern Recognition (PR) (Core A*) (IF: 9.1)</em><br>
    <div><abbr style="background-color:#58D68D"><strong>Image Editing</strong></abbr></div>
    <a href="https://www.sciencedirect.com/science/article/pii/S0031320325012464">Paper</a> / <a href="https://github.com/JasonCodeMaker/FastEdit" rel="noopener noreferrer">code</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
    <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="https://uqzhichen.github.io/images/gwfss_sample.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://www.sciencedirect.com/science/article/pii/S2643651525000901">
     <papertitle>The Global Wheat Full Semantic Organ Segmentation (GWFSS) Dataset</papertitle>
     </a>
     <br>
     Zijian Wang, ..., <Strong>Zhi Chen</Strong>, ... et, al.
     <br>
     <em>Plant Phenomics (Q1) (IF: 8.2)</em><br>
     <div><abbr style="background-color:#16a34a"><strong>AI for Agriculture</strong></abbr></div>
     <a href="https://www.sciencedirect.com/science/article/pii/S2643651525000901">Paper</a> /
    <a href="https://www.global-wheat.com/gwfss.html" rel="noopener noreferrer">Project</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p><p></p><p></p>
     </td>
     </tr>
     <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="https://uqzhichen.github.io/images/video_benchmark.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://arxiv.org/pdf/2507.02316">
     <papertitle>Are Synthetic Videos Useful? A Benchmark for Retrieval-Centric Evaluation of Synthetic Videos</papertitle>
     </a>
     <br>
     Zecheng Zhao, Selena Song, Tong Chen, <strong>Zhi Chen</strong>, Shazia Sadiq, Yadan Luo
     <br>
     <em>ACM MM 2025</em><br>
     <div><abbr style="background-color:#58D68D"><strong>Video</strong></abbr></div>
     <a href="https://arxiv.org/pdf/2507.02316">arXiv</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p><p></p><p></p>
     </td>
     </tr>
         <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="https://uqzhichen.github.io/images/pataug.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://dl.acm.org/doi/pdf/10.1145/3746027.3755740">
     <papertitle>PatAug: Augmentation of Augmentation for Test-Time Adaptation</papertitle>
     </a>
     <br>
     Xinyao Li, Dan Zhang, Zhekai Du, Lei Zhu, <strong>Zhi Chen</strong>, Jingjing Li
     <br>
     <em>ACM MM 2025</em><br>
     <div><abbr style="background-color:#58D68D"><strong>DA</strong></abbr></div>
     <a href="https://dl.acm.org/doi/pdf/10.1145/3746027.3755740">Paper</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p><p></p><p></p>
     </td>
     </tr>
     <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="https://uqzhichen.github.io/images/image.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://openaccess.thecvf.com/content/ICCV2025/papers/Chen_SVIP_Semantically_Contextualized_Visual_Patches_for_Zero-Shot_Learning_ICCV_2025_paper.pdf">
     <papertitle>SVIP: Semantically Contextualized Visual Patches for Zero-Shot Learning</papertitle>
     </a>
     <br>
     <strong>Zhi Chen</strong>, Zecheng Zhao, Jingcai Guo, Jingjing Li, Zi Huang 
     <br>
     <em>ICCV 2025</em><br>
     <div><abbr style="background-color:#58D68D"><strong>ZSL</strong></abbr></div>
     <a href="https://openaccess.thecvf.com/content/ICCV2025/papers/Chen_SVIP_Semantically_Contextualized_Visual_Patches_for_Zero-Shot_Learning_ICCV_2025_paper.pdf">Paper</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p><p></p><p></p>
     </td>
     </tr>
     <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="https://uqzhichen.github.io/images/stablefusion.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://arxiv.org/pdf/2503.10111">
     <papertitle>Continual Text-to-Video Retrieval with Frame Fusion and Task-Aware Routing </papertitle>
     </a>
     <br>
     Zecheng Zhao, <strong>Zhi Chen</strong>, Zi Huang, Shazia Sadiq, Tong Chen
     <br>
     <em>SIGIR 2025 (Core A*)</em><br>
     <div><abbr style="background-color:#3279a8"><strong>CL</strong></abbr></div>
     <a href="https://arxiv.org/pdf/2503.10111">arXiv</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p><p></p><p></p>
     </td>
     </tr>
     <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="https://uqzhichen.github.io/images/continual1.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://arxiv.org/pdf/2501.15454">
     <papertitle>On the Discrimination and Consistency for Exemplar-Free Class Incremental Learning</papertitle>
     </a>
     <br>
     Tianqi Wang, Jingcai Guo, Depeng Li, <strong>Zhi Chen</strong>
     <br>
     <em>IJCAI 2025</em><br>
     <div><abbr style="background-color:#3279a8"><strong>CL</strong></abbr></div>
     <a href="https://arxiv.org/pdf/2501.15454">arXiv</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p><p></p><p></p>
     </td>
     </tr>
     <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="https://uqzhichen.github.io/images/aaai25.png" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="https://ojs.aaai.org/index.php/AAAI/article/view/34380/36535">
     <papertitle>Dynamic Target Distribution Estimation for Source-free Open-Set Domain Adaptation</papertitle>
     </a>
     <br>
     Zhiqi Yu, Zhichao Liao, Jingjing Li, <strong>Zhi Chen</strong>, Lei Zhu
     <br>
     <em>The 39th Annual AAAI Conference on Artificial Intelligence* AAAI 2025 (Core A*)</em><br>
     <div><abbr style="background-color:#fcce03"><strong>DA</strong></abbr></div>
     <a href="https://ojs.aaai.org/index.php/AAAI/article/view/34380/36535">paper</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p>
     </td>
     </tr>
      <tr>
     <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
     <img src="" width="180" height="100" alt="Paper 1 figure"/>
     </td>
     <td style="width:75%;vertical-align: middle;">
     <a href="">
     <papertitle>Physics-Informed Machine Learning Offers Multi-Scale Remote Estimation of Wheat Biomass Dynamics</papertitle>
     </a>
     <br>
     Qiaomin Chen*, <strong>Zhi Chen</strong>*, et al. (Co-First Author)
     <br>
     <em>IEEE International Geoscience and Remote Sensing Symposium 2025 (IGARSS)</em><br>
     <div><abbr style="background-color:#16a34a"><strong>AI for Agriculture</strong></abbr></div>
     <a href="">paper (coming soon)</a>
     &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
     <p></p>
     </td>
     </tr>
  </tbody>
</table>
<h3>2024</h3> 
<!-- <table  border="0" style="border: none; border-collapse: collapse; width: 100%; text-align: left;"> -->
<table style="width:100%;border:0px;border-spacing:10px 15px;border-collapse:separate;margin-right:auto;margin-left:auto;"><tbody>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/dipex.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://arxiv.org/pdf/2406.14924">
    <papertitle>DiPEx: Dispersing Prompt Expansion for Class-Agnostic Object Detection</papertitle>
    </a>
    <br>
    Jia Syuen Lim, Zhuoxiao Chen, <strong>Zhi Chen</strong>, Mahsa Baktashmotlagh, Xin Yu, Zi Huang, Yadan Luo
    <br>
    <em>NeurIPS 2024</em>&nbsp;&nbsp;<abbr title="Object Detection" style="background-color:#e67e22"><strong>Object Detection</strong></abbr><br>
    <a href="https://arxiv.org/pdf/2406.14924">arXiv</a> / <a href="https://github.com/jason-lim26/DiPEx/tree/master" rel="noopener noreferrer">code</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/mvpdr.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://dl.acm.org/doi/10.1145/3664647.3680599">
    <papertitle>Benchmarking In-the-wild Multimodal Disease Recognition and A Versatile Baseline</papertitle>
    </a>
    <br>
    Tianqi Wei, <strong>Zhi Chen</strong>, Zi Huang, Xin Yu
    <br>
    <em>ACM International Conference on Multimedia (MM)* 2024. (Core A*)</em><br>
    <div><abbr style="background-color:#16a34a"><strong>AI for Agriculture</strong></abbr></div>
    <a href="https://arxiv.org/abs/2408.03120">arXiv</a> / <a href="https://github.com/tqwei05/MVPDR" rel="noopener noreferrer">code</a> / <a href="https://huggingface.co/datasets/uqtwei2/PlantWild" rel="noopener noreferrer">dataset</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/cfprnet.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://arxiv.org/pdf/2409.08443">
    <papertitle>CF-PRNet: Coarse-to-Fine Prototype Refining Network for Point Cloud Completion and Reconstruction</papertitle>
    </a>
    <br>
    <strong>Zhi Chen</strong>, Tianqi Wei, Zecheng Zhao, Jia Syuen Lim, Yadan Luo, Hu Zhang, Xin Yu, Scott Chapman, Zi Huang
    <br>
    <em>1st Place solution to CVPPA@ECCV2024: Shape Completion and Reconstruction of Sweet Peppers Challenge.</em><br>
    <div><abbr style="background-color:#16a34a"><strong>AI for Agriculture</strong></abbr></div>
    <a href="https://arxiv.org/pdf/2409.08443">arXiv</a> / <a href="https://github.com/uqzhichen/CF-PRNet" rel="noopener noreferrer">code</a> / <a href="https://cvppa2024.github.io/challenges/" rel="noopener noreferrer">competition</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/tap.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://arxiv.org/pdf/2411.06702">
    <papertitle>Track Any Peppers: Weakly Supervised Sweet Pepper Tracking Using VLMs</papertitle>
    </a>
    <br>
    Jia Syuen Lim, Yadan Luo, <strong>Zhi Chen</strong>, Tianqi Wei, Scott Chapman, Zi Huang
    <br>
    <em>2st Place solution to CVPPA@ECCV2024: Detection and Multi-Object Tracking of Sweet Peppers Challenge.</em><br>
    <div><abbr style="background-color:#16a34a"><strong>AI for Agriculture</strong></abbr></div>
    <a href="https://arxiv.org/pdf/2411.06702">paper</a> / <a href="https://cvppa2024.github.io/challenges/" rel="noopener noreferrer">competition</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/snap.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://arxiv.org/pdf/2408.14723">
    <papertitle>Snap and Diagnose: An Advanced Multimodal Retrieval System for Identifying Plant Diseases in the Wild</papertitle>
    </a>
    <br>
    Tianqi Wei, <strong>Zhi Chen</strong>, Xin Yu, Scott Chapman, Paul Melloy, Zi Huang
    <br>
    <em>ACM International Conference on Multimedia in Asia 2024. </em><br>
    <div><abbr style="background-color:#16a34a"><strong>AI for Agriculture</strong></abbr></div>
    <a href="https://arxiv.org/pdf/2408.14723">paper</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/pakdd.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://openreview.net/pdf?id=nbN8Ilbg8c">
    <papertitle>Towards Cost-Efficient Federated Multi-Agent Reinforcement Learning with Learnable Aggregation</papertitle>
    </a>
    <br>
    Yi Zhang, Sen Wang, <strong>Zhi Chen</strong>, Xuwei Xu, Stano Funiak, Frank de Hoog, Jiajun Liu 
    <br>
    <em>The Pacific-Asia Conference on Knowledge Discovery and Data Mining* (PAKDD) 2024. (Best Student Paper Award)</em><br>
    <div><abbr style="background-color:#58D68D"><strong>RL</strong></abbr></div>
    <a href="https://openreview.net/pdf?id=nbN8Ilbg8c">paper</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/diabetes2024.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://www.sciencedirect.com/science/article/pii/S1871402123002321">
    <papertitle>Secondary analysis of newly diagnosed type 2 diabetes subgroups and treatment responses in the MARCH cohort</papertitle>
    </a>
    <br>
    Weihao Wang, Xiaobei Li, Fei Chen, Ran Wei, <strong>Zhi Chen</strong>, Jingjing Li, Jingtao Qiao, Qi Pan, Wenjing Yang, Lixin Guo
    <br>
    <em>Diabetes & Metabolic Syndrome: Clinical Research & Reviews.* 2024. (IF:10.0)</em><br>
    <div><abbr style="background-color:#0891b2"><strong>AI for Healthcare</strong></abbr></div>
    <a href="https://www.sciencedirect.com/science/article/pii/S1871402123002321">paper</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr></tbody>
</table>
<h3>2023</h3> 
<table style="width:100%;border:0px;border-spacing:10px 15px;border-collapse:separate;margin-right:auto;margin-left:auto;"><tbody>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/haszsl.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://arxiv.org/pdf/2308.00313.pdf">
    <papertitle>Zero-Shot Learning by Harnessing Adversarial Samples</papertitle>
    </a>
    <br>
    <strong>Zhi Chen</strong>, Pengfei Zhang, Jingjing Li, Sen Wang, Zi Huang 
    <br>
    <em>ACM International Conference on Multimedia 2023</em><br>
    <div><abbr style="background-color:#58D68D"><strong>ZSL</strong></abbr></div>
    <a href="https://arxiv.org/pdf/2308.00313.pdf">arXiv</a> / <a href="https://github.com/uqzhichen/HASZSL" rel="noopener noreferrer">code</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p><p></p><p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/fedzsl.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://arxiv.org/pdf/2209.01994">
    <papertitle>Federated Zero-Shot Learning for Visual Recognition</papertitle>
    </a>
    <br>
    <strong>Zhi Chen</strong>, Yan Luo, Sen Wang, Jingjing Li, Zi Huang
    <br>
    <em>pre-print</em><br>
    <div><abbr style="background-color:#58D68D"><strong>ZSL</strong></abbr></div>
    <a href="https://arxiv.org/pdf/2209.01994">arXiv</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p><p></p><p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/calsfda.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://arxiv.org/pdf/2308.00313.pdf">
    <papertitle>Cal-SFDA: Source-Free Domain-adaptive Semantic Segmentation with Differentiable Expected Calibration Error</papertitle>
    </a>
    <br>
    Zixin Wang, Yadan Luo, <strong>Zhi Chen</strong>, Sen Wang, Zi Huang
    <br>
    <em>ACM International Conference on Multimedia 2023</em><br>
    <div><abbr style="background-color:#fcce03"><strong>DA</strong></abbr></div>
    <a href="https://arxiv.org/pdf/2308.03003">arXiv</a> / <a href="https://github.com/Jo-wang/Cal-SFDA" rel="noopener noreferrer">code</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p><p></p><p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/taxi.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://link.springer.com/chapter/10.1007/978-3-031-47843-7_4">
    <papertitle>Optimizing Taxi Route Planning Based on Taxi Trajectory Data Analysis</papertitle>
    </a>
    <br>
    Xinyi Yang, <strong>Zhi Chen</strong>, Yadan Luo
    <br>
    <em>Australasian Database Conference* (ADC) 2023.</em><br>
    <div><abbr style="background-color:#58D68D"><strong>AI for Transport</strong></abbr></div>
    <a href="https://link.springer.com/chapter/10.1007/978-3-031-47843-7_4">paper</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr></tbody>
</table>
<h3>2022</h3> 
<table style="width:100%;border:0px;border-spacing:10px 15px;border-collapse:separate;margin-right:auto;margin-left:auto;"><tbody>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/gsmflow.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://arxiv.org/abs/2207.01798">
    <papertitle>GSMFlow: Generation Shifts Mitigating Flow for Generalized Zero-Shot Learning</papertitle>
    </a>
    <br>
    <strong>Zhi Chen</strong>, Yadan Luo, Sen Wang, Jingjing Li, Zi Huang 
    <br>
    <em>IEEE Transactions on Multimedia (TMM) (JCR Q1, Core A*, IF: 9.7)</em><br>
    <div><abbr style="background-color:#58D68D"><strong>ZSL</strong></abbr></div>
    <a href="https://arxiv.org/abs/2207.01798">paper</a> / <a href="https://github.com/uqzhichen/GSMFlow_TMM" rel="noopener noreferrer">code</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p><p></p><p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/distinguish.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://openaccess.thecvf.com/content/CVPR2022/papers/Su_Distinguishing_Unseen_From_Seen_for_Generalized_Zero-Shot_Learning_CVPR_2022_paper.pdf">
    <papertitle>Distinguishing Unseen from Seen for Generalized Zero-shot Learning</papertitle>
    </a>
    <br>
    Hongzu Su, Jingjing Li, <strong>Zhi Chen</strong>, Lei Zhu, Ke Lu 
    <br>
    <em>The IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) 2022. (Core A*)</em><br>
    <div><abbr style="background-color:#58D68D"><strong>ZSL</strong></abbr></div>
    <a href="https://openaccess.thecvf.com/content/CVPR2022/papers/Su_Distinguishing_Unseen_From_Seen_for_Generalized_Zero-Shot_Learning_CVPR_2022_paper.pdf">Paper</a> / <a href="https://github.com/TL-UESTC/OOD_Paddle" rel="noopener noreferrer">code</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p><p></p><p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/pixel1.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://dl.acm.org/doi/abs/10.1145/3503161.3548079">
    <papertitle>Pixel Exclusion: Uncertainty-aware Boundary Discovery for Active Cross-Domain Semantic Segmentation</papertitle>
    </a>
    <br>
    Fuming You, Jingjing Li, <strong>Zhi Chen</strong>, Lei Zhu
    <br>
    <em>ACM International Conference on Multimedia* (MM) 2022. (Core A*)</em><br>
    <div><abbr style="background-color:#fcce03"><strong>DA</strong></abbr></div>
    <a href="https://dl.acm.org/doi/abs/10.1145/3503161.3548079">paper</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/diabetes2022.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://www.sciencedirect.com/science/article/pii/S1871402123002321">
    <papertitle>Application of novel subgroups of Chinese inpatients with diabetes based on machine learning paradigm</papertitle>
    </a>
    <br>
    Weihao Wang, <strong>Zhi Chen</strong>,  Sen Wang, Fei Chen, Mingqun Deng, Qi Pan, Lixin Guo 
    <br>
    <em>Diabetes & Metabolic Syndrome: Clinical Research & Reviews. 2022. (JCR Q1) (IF:10.0) (Co-first Author)</em><br>
    <div><abbr style="background-color:#0891b2"><strong>AI for Healthcare</strong></abbr></div>
    <a href="https://www.sciencedirect.com/science/article/abs/pii/S1871402122001709">paper</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/flu.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://link.springer.com/chapter/10.1007/978-3-031-15512-3_12">
    <papertitle>FluMA: An Intelligent Platform for Influenza Monitoring and Analysis</papertitle>
    </a>
    <br>
    Xi Chen, <strong>Zhi Chen</strong>, Zijian Wang, Ruihong Qiu, Yadan Luo
    <br>
    <em>Australasian Database Conference* 2022</em><br>
    <div><abbr style="background-color:#0891b2"><strong>AI for Healthcare</strong></abbr></div>
    <a href="https://link.springer.com/chapter/10.1007/978-3-031-15512-3_12">paper</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr></tbody>
</table>
<h3>2021</h3> 
<table style="width:100%;border:0px;border-spacing:10px 15px;border-collapse:separate;margin-right:auto;margin-left:auto;"><tbody>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/sdgzsl.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://openaccess.thecvf.com/content/ICCV2021/papers/Chen_Semantics_Disentangling_for_Generalized_Zero-Shot_Learning_ICCV_2021_paper.pdf">
    <papertitle>Semantics Disentangling for Generalized Zero-Shot Learning</papertitle>
    </a>
    <br>
    <strong>Zhi Chen</strong>, Yadan Luo, Ruihong Qiu, Sen Wang, Zi Huang, Jingjing Li, Zheng Zhang<br>
    <em>ICCV 2021. (Core A*)</em><br>
    <div><abbr style="background-color:#58D68D"><strong>ZSL</strong></abbr></div>
    <a href="https://openaccess.thecvf.com/content/ICCV2021/papers/Chen_Semantics_Disentangling_for_Generalized_Zero-Shot_Learning_ICCV_2021_paper.pdf">paper</a> / <a href="https://github.com/uqzhichen/SDGZSL" rel="noopener noreferrer">code</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p><p></p><p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/mitigating.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://arxiv.org/abs/2107.03163">
    <papertitle>Mitigating Generation Shifts for Generalized Zero-Shot Learning</papertitle>
    </a>
    <br>
    <strong>Zhi Chen</strong>, Yadan Luo, Sen Wang, Ruihong Qiu, Jingjing Li, Zi Huang  <br>
    <em>ACM International Conference on Multimedia (MM) 2021. (Core A*)</em><br>
    <div><abbr style="background-color:#58D68D"><strong>ZSL</strong></abbr></div>
    <a href="https://arxiv.org/abs/2107.03163">paper</a> / <a href="https://github.com/uqzhichen/GSMFlow" rel="noopener noreferrer">code</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p><p></p><p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/entropyzsl.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://arxiv.org/pdf/2101.03292.pdf">
    <papertitle>Entropy-Based Uncertainty Calibration for Generalized Zero-Shot Learning</papertitle>
    </a>
    <br>
    <strong>Zhi Chen</strong>, Zi Huang, Jingjing Li, Zheng Zhang <br>
    <em>2021 Australasian Database Conference. (Best student paper – Highly Commended)</em><br>
    <div><abbr style="background-color:#58D68D"><strong>ZSL</strong></abbr></div>
    <a href="https://arxiv.org/pdf/2101.03292.pdf">arXiv</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p><p></p><p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/dasssd.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://dl.acm.org/doi/10.1145/3474085.3475482">
    <papertitle>Domain Adaptive Semantic Segmentation without Source Data</papertitle>
    </a>
    <br>
    Fuming You, Jingjing Li, Lei Zhu, <strong>Zhi Chen</strong>, Zi Huang
    <br>
    <em>ACM International Conference on Multimedia* (MM) 2021. (Core A*)</em><br>
    <div><abbr style="background-color:#fcce03"><strong>DA</strong></abbr></div>
    <a href="https://dl.acm.org/doi/10.1145/3474085.3475482">paper</a> / <a href="https://github.com/fumyou13/LDBE" rel="noopener noreferrer">code</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/hash1.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://dl.acm.org/doi/10.1145/3474085.3475346">
    <papertitle>Local Graph Convolutional Networks for Cross-Modal Hashing</papertitle>
    </a>
    <br>
    Yudong Chen, Sen Wang, Jianlin Lu, <strong>Zhi Chen</strong>, Zheng Zhang, Zi Huang
    <br>
    <em>ACM International Conference on Multimedia* (MM) 2021. (Core A*)</em><br>
    <div><abbr style="background-color:#58D68D"><strong>Hashing</strong></abbr></div>
    <a href="https://dl.acm.org/doi/10.1145/3474085.3475346">paper</a> / <a href="https://github.com/chenyd7/LGCNH" rel="noopener noreferrer">code</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/casualrec.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://arxiv.org/abs/2107.02390">
    <papertitle>CausalRec: Causal Inference for Visual Debiasing in Visually-Aware Recommendation</papertitle>
    </a>
    <br>
    Ruihong Qiu, Sen Wang, <strong>Zhi Chen</strong>, Hongzhi Yin, Zi Huang
    <br>
    <em>ACM International Conference on Multimedia* (MM) 2021. (Core A*)</em><br>
    <div><abbr style="background-color:#58D68D"><strong>Rec</strong></abbr></div>
    <a href="https://arxiv.org/abs/2107.02390">paper</a> / <a href="https://github.com/RuihongQiu/CausalRec?tab=readme-ov-file" rel="noopener noreferrer">code</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/diabetes2021.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://onlinelibrary.wiley.com/doi/epdf/10.1002/dmrr.3427">
    <papertitle>Application of new international classification of adult-onset diabetes in Chinese inpatients with diabetes mellitus</papertitle>
    </a>
    <br>
    Weihao Wang, Xiaobei Pei, Lina Zhang, <strong>Zhi Chen</strong>, Dong Lin, Xiaoye Duan, Jingwen Fan, Qi Pan, Lixin Guo
    <br>
    <em>Diabetes/Metabolism Research and Reviews. 2021.* (IF: 8.02)</em><br>
    <div><abbr style="background-color:#7bd5db"><strong>AI for Science</strong></abbr></div>
    <a href="https://onlinelibrary.wiley.com/doi/epdf/10.1002/dmrr.3427">paper</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p>
    </td>
    </tr></tbody>
</table>
<h3>2020</h3> 
<table style="width:100%;border:0px;border-spacing:10px 15px;border-collapse:separate;margin-right:auto;margin-left:auto;"><tbody>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/canzsl.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://arxiv.org/pdf/1909.09822">
    <papertitle>CANZSL: Cycle-Consistent Adversarial Networks for Zero-Shot Learning from Natural Language</papertitle>
    </a>
    <br>
    <strong>Zhi Chen</strong>, Jingjing Li, Yadan Luo, Zi Huang, Yang Yang <br>
    <em>The IEEE Winter Conference on Applications of Computer Vision (WACV) 2020. (Core A)</em><br>
    <div><abbr style="background-color:#58D68D"><strong>ZSL</strong></abbr></div>
    <a href="https://arxiv.org/pdf/1909.09822">arXiv</a> / <a href="https://github.com/uqzhichen/CANZSL" rel="noopener noreferrer">code</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p><p></p><p></p>
    </td>
    </tr>
    <tr>
    <td style="width: 25%; vertical-align: middle;padding-bottom: 20px;">
    <img src="https://uqzhichen.github.io/images/mpgan.png" width="180" height="100" alt="Paper 1 figure"/>
    </td>
    <td style="width:75%;vertical-align: middle;">
    <a href="https://arxiv.org/pdf/2007.13314.pdf">
    <papertitle>Rethinking Generative Zero-Shot Learning: An Ensemble Learning Perspective for Recognising Visual Patches</papertitle>
    </a>
    <br>
    <strong>Zhi Chen</strong>, Sen Wang, Jingjing Li, Zi Huang <br>
    <em>ACM International Conference on Multimedia 2020.* (Core A*)</em><br>
    <div><abbr style="background-color:#58D68D"><strong>ZSL</strong></abbr></div>
    <a href="https://arxiv.org/pdf/2007.13314.pdf">paper</a> / <a href="https://github.com/uqzhichen/MPGAN" rel="noopener noreferrer">code</a>
    &nbsp;<button class="bibtex-btn" onclick="copyBibtex(this)">BibTeX</button>
    <p></p><p></p><p></p>
    </td>
    </tr></tbody></table>

</div><!-- /tab-publications -->

<!-- ══ TAB 3 — Grants & Awards ═══════════════════════════════════════ -->
<div class="tab-panel" id="tab-grants" role="tabpanel" markdown="1">

<span class='anchor' id='grants'></span>
# Research Grants

<div class="grant-card" markdown="1">
<div class="grant-header">
<span class="grant-amount">$474,886</span>
<span class="grant-badge">AEA Ignite Project</span>
</div>

### Construction-AI: AI-Powered Compliance Review for Australian Building Sites

| | |
|---|---|
| **Funding Agency** | Department of Education, Queensland Government |
| **Program** | AEA Ignite Project Grant |
| **Period** | 2026 |
| **Role** | Co-Investigator |
| **Team** | Dr Taotao Cai (Lead), Professor Yan Li, **Dr Zhi Chen**, Dr Wencheng Yang |
| **Total Project Value** | $549,886 (incl. $75,000 industry cash contribution) |

Develop a "Construction-AI" system that understands the unique language, regulations, and rules of Australian building sites. The system will help small businesses in the construction sector reduce administrative burdens and improve workplace safety by instantly reviewing documents — such as contracts, safety plans, and compliance forms — for regulatory gaps and potential risks. By automating document compliance review with domain-specific AI, the project aims to reduce manual checking time and lower the risk of on-site accidents linked to overlooked requirements.

</div>

---

<div class="grant-card" markdown="1">
<div class="grant-header">
<span class="grant-amount">$100,000</span>
<span class="grant-badge">RUIC Program</span>
</div>

### Embodied AI Robots for Interactive K–12 Education

| | |
|---|---|
| **Funding Agency** | Queensland Government & CSIRO (RUIC Program) |
| **Period** | Nov 2025 – Nov 2026 (12 months) |
| **Role** | Lead Investigator |
| **Industry Partner** | JR Academy |
| **Total Project Value** | $166,655 (incl. $66,655 UniSQ in-kind) |

Develop a new generation of educational robots powered by embodied AI to engage and inspire students across K–12 levels. Unlike traditional screen-based tools, these robots provide interactive, multi-sensory experiences — using natural language understanding, gesture-based interaction, and real-time emotional feedback — to make abstract STEM concepts tangible and engaging. The project follows four phases: (1) co-design with educators and students, (2) AI development and robotic integration using the LeRobot platform, (3) pilot deployment in two partner schools, and (4) evaluation and refinement. Special emphasis is placed on inclusivity, ensuring the robots adapt to diverse learning paces, styles, and needs.

**Key Deliverables:** Design specification, embodied AI interaction prototype, classroom deployment toolkit, and evaluation report.

</div>

---

<div class="grant-card" markdown="1">
<div class="grant-header">
<span class="grant-amount">$250,000</span>
<span class="grant-badge">GRDC</span>
</div>

### [Exploring Data Efficient Machine Learning for Australian Grains Disease Recognition](https://grdc.com.au/grdc-investments/investments/investment?code=USQ2605-002BGX)

| | |
|---|---|
| **Funding Agency** | Grains Research and Development Corporation (GRDC) |
| **Role** | Lead CI |
| **Investigators** | **Zhi Chen** (Lead CI), Derek Long, Noel Knight |

Develop and deploy deep learning models for automated detection, segmentation, and monitoring of plant diseases and crop health in grain crops. Leveraging large-scale annotated datasets and vision-language models, the project aims to provide growers and agronomists with scalable, real-time AI tools that improve early disease identification, reduce crop losses, and support more informed farm management decisions.

</div>

---

<span class='anchor' id='awards'></span>
# Awards & Honors

- 🏅 **ECR Research Staff Award**, School of MPC, UniSQ (2025) — Acknowledging outstanding research achievements and potential as an early career researcher.
- 🥇 **1st Place**, CVPPA@ECCV2024 Challenge — Shape Completion and Reconstruction of Sweet Peppers, European Conference on Computer Vision (ECCV) (2024)
- 🏅 **Outstanding Reviewer**, ACM International Conference on Multimedia (ACM MM) (2024)
- 🏅 **Best Student Paper Award**, Pacific-Asia Conference on Knowledge Discovery and Data Mining (PAKDD) (2024) — with Yi Zhang, Sen Wang, Xuwei Xu, Stano Funiak, Jiajun Liu
- 🏅 **Dean's Award for Outstanding Higher Degree by Research Theses**, The University of Queensland (UQ) (2023)
- 🏅 **Best Student Paper Award**, ACM International Conference on Multimedia (ACM MM) (2023) — with Zixin Wang, Yadan Luo, Sen Wang, Zi Huang
- 🏅 **Best Student Paper (Highly Commended)**, Australasian Database Conference (ADC) (2021) — with Zi Huang, Jingjing Li, Zheng Zhang

</div><!-- /tab-grants -->

<!-- ══ TAB 4 — Teaching & Service ═══════════════════════════════════ -->
<div class="tab-panel" id="tab-teaching" role="tabpanel" markdown="1">

<span class='anchor' id='teachings'></span>
# Teaching

**Interactive classroom demo:** [Shapley lab]({{ '/shapley/' | relative_url }}) — Explore how feature contributions change with inclusion order, and calculate Shapley values with two or three features.

| Course | Institution | Period | Role | Rating |
|:---|:---|:---:|:---|:---:|
| **CSC3600** ICT Professional Project | UniSQ | 2025 T3 | Course Coordinator | 5.0 |
| **CSC6200** Advanced ICT Professional Project | UniSQ | 2025 T3 | Course Coordinator | 4.3 |
| **CSC1310** Network 1: Internetworking | UniSQ | 2025 T3 | Course Coordinator | 3.9 |
| **CSC8510** Internetworking | UniSQ | 2025 T3 | Course Coordinator | — |
| **CSC8470** Server-side Web Technology | UniSQ | 2025 T2 | Course Coordinator | 4.6 |
| **CSC1410** Software Engineering Foundations | UniSQ | 2025 T2 | Course Coordinator | 3.8 |
| **CSC8710** Software Design and Modelling | UniSQ | 2025 T2 | Course Coordinator | — |
| **DATA7002** Responsible Data Science | UQ | 2024 T2 | Co-Instructor | 4.28 |
| **INFS3208** Cloud Computing | UQ | 2024 T2 | Co-Instructor | 4.53 |
| **INFS7450** Advanced Database Systems | UQ | 2024 T2 | Co-Instructor | 4.63 |
| **DATA7002** Responsible Data Science | UQ | 2023 T2 | Co-Instructor | 4.21 |

<span class='anchor' id='services'></span>
# Services

##  Conference Service

- IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) 2022-present <br>
- IEEE/CVF International Conference on Computer Vision (ICCV) 2023-present <br>
- European Conference on Computer Vision (ECCV) 2022-present <br>
- ACM International Conference on Multimedia (MM) 2021-present (Outstanding Reviewer @ 2024) <br>
- AAAI Conf. on Artificial Intelligence (AAAI) 2022-present <br>
- Conference on Neural Information Processing Systems (NeurIPS) 2025-present <br>
- IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP) 2023-present <br>

##  Community & Outreach Service
- Media interview, ABC Southern Queensland, on the Western Downs Digital Park data centre (2026) <br>
- Judge, 2026 Premier's Coding Challenge, Queensland Government Department of Education <br>

##  Journal Editorship
- Associate Editor, Complex & Intelligent Systems <br>
- Associate Editor, Edge Intelligence and Systems <br>

##  Journal Reviewer Service
- IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI) 2024-present <br>
- International Journal of Computer Vision (IJCV) 2024-present <br>
- IEEE Transactions on Multimedia (TMM) 2022-present <br>
- IEEE Transactions on Image Processing (TIP) 2023-present <br>
- IEEE Transactions on Circuits and Systems for Video Technology (TCSVT) 2023-present <br>
- IEEE Transactions on Neural Networks and Learning Systems (TNNLS) 2024-present <br>
- Neural Networks 2024-present <br>
- Pattern Recognition (PR) 2025-present <br>
- Expert Systems with Applications (ESWA) 2025-present <br>
- IEEE Transactions on Cognitive and Developmental Systems (TCDS) 2025-present <br>
- ACM Transactions on Multimedia Computing, Communications, and Applications (TOMM) 2025-present <br>

</div><!-- /tab-teaching -->
