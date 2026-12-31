---
permalink: /
title: "Arash Azma - Robotics, Computer Vision and AI"
layout: home
author_profile: true
interests:
  - Large language models
  - Graph neural networks
  - Reinforcement learning
  - Computer vision
  - Robotics
redirect_from:
  - /about/
  - /about.html
---

{% include home-publications.html %}

<section class="home__section" aria-labelledby="research">
<h2 id="research">Research</h2>
<ul class="home__list">
{% include home-project-items.html slugs="persian-whisper-stt" %}
<li>
<a class="home__item-title" href="{{ site.baseurl }}/portfolio/visual-odometry/">Robotics and visual odometry</a>
<p class="home__item-meta">Robot Perception Laboratory, FUM &middot; Jul 2024 - present</p>
<p class="home__item-desc">Research supervised by Dr. Ahad Harati. I built a stereo visual odometry pipeline in OpenCV that matches SIFT and ORB features, estimates motion with Perspective-n-Point (PnP) and RANSAC, and compares trajectories with KITTI ground truth. I also developed LUSA, a plug-and-play channel-spatial attention module for vision backbones, accepted at ICCKE 2026.</p>
</li>
{% include home-project-items.html slugs="persian-tts-models" %}
<li>
<a class="home__item-title" href="{{ site.baseurl }}/publication/2026-06-serverless-hgt-qwen">Serverless function placement with GNNs and LLMs</a>
<p class="home__item-meta">Research Assistant with Dr. Saeid Abrishami, FUM &middot; Jun 2026 - present</p>
<p class="home__item-desc">A Heterogeneous Graph Transformer passes workflow dependencies and available resources to Qwen3.5-4B as soft tokens. A three-stage pipeline with LoRA fine-tuning reaches about 96% F1 on supervised placement, followed by GRPO post-training to balance cost and latency.</p>
</li>
<li>
<a class="home__item-title" href="{{ site.baseurl }}/portfolio/human-trajectory-forecasting/">Trajectory forecasting</a>
<p class="home__item-meta">Research Assistant, FUM &middot; 2024 - 2025</p>
<p class="home__item-desc">An end-to-end computer vision pipeline for human detection and trajectory prediction in aerial imagery: YOLOv11 detection on the Stanford Drone Dataset and a comparison of YNet and Social-GAN forecasting, with YNet reaching ADE 11.49 / FDE 20.23 for a 4-second prediction window.</p>
</li>
</ul>
</section>

<section class="home__section" aria-labelledby="experience">
<h2 id="experience">Work experience</h2>
<ul class="home__list">
<li>
<a class="home__item-title" href="https://c1tech.co/">Machine Learning Engineer, C1Tech Group</a>
<p class="home__item-meta">Feb 2025 - present</p>
<p class="home__item-desc">Reduced the Persian speech recognition character error rate from 28% to 2.5% by fine-tuning Whisper; the released models have over 5,000 downloads on Hugging Face. Built a semi-supervised annotation pipeline, fine-tuned Qwen and Gemma for intent detection (0.94 F1) and slot filling, and deployed an end-to-end voice assistant.</p>
</li>
<li>
<span class="home__item-title">React Native Developer, GAP Company</span>
<p class="home__item-meta">Sep 2023 - Sep 2024</p>
<p class="home__item-desc">Developed and scaled a React Native social media platform serving over 100,000 users. Earned a full-time position after a three-month internship.</p>
</li>
</ul>
</section>

{% include home-teaching.html %}

<section class="home__section home__section--quiet" markdown="1">

## At a glance

* **English:** TOEFL iBT: {{ site.author.toefl }}
* **Education:** B.Sc. in Computer Engineering, Ferdowsi University of Mashhad (Sep 2022 - Feb 2027) - GPA 19.08/20, ranked 5th of 87, selected member of the National Elites Foundation (INEF).
* **Skills:** PyTorch, TensorFlow, Hugging Face Transformers, PEFT, DeepSpeed, vLLM, ONNX Runtime, LangChain, OpenCV, ROS 2, Python, C++, C, FastAPI, React Native, Docker.

My full [CV]({{ site.baseurl }}/files/ArashAzma_CV.pdf) is available as a PDF.

</section>

<section class="home__section home__section--quiet" markdown="1">

## Contact

Email: [{{ site.author.email }}](mailto:{{ site.author.email }})

</section>
