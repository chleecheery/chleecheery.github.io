---
permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
  .xp-card { display: flex; gap: 1.2em; align-items: flex-start; margin: 1.4em 0; }
  .xp-card img, .xp-card video { width: 300px; height: 160px; object-fit: cover; flex-shrink: 0; border-radius: 4px; border: 1px solid #e5e5e5; }
  .xp-card .xp-body { font-size: 0.9em; line-height: 1.5; }
  .xp-card .xp-title { font-weight: bold; }
  .xp-card .xp-meta { color: #777; font-size: 0.92em; margin-bottom: 0.4em; }
  .xp-card p { margin: 0; }
  .news-item { margin: 0.2em 0 0.8em 0; font-size: 0.95em; }
  @media (max-width: 700px) {
    .xp-card { flex-direction: column; }
    .xp-card img, .xp-card video { width: 100%; height: auto; }
  }
</style>

I am a researcher at the Korea Ocean Satellite Center of the [Korea Institute of Ocean Science and Technology](https://www.kiost.ac.kr/) (KIOST). This website collects my [research projects](/publications/) in computer vision for maritime applications.

My research interests mainly lie in maritime perception: ship detection in satellite imagery, monocular distance estimation, and visual odometry from shipborne cameras. I am also interested in learning from imperfect supervision, such as incomplete or point-level annotations.

I obtained my master's degree in ICT Convergence Engineering from [Pusan National University](https://www.pusan.ac.kr/) (PNU) in 2026. My master's thesis was on the topic of "Defect Region Expansion for Ship Painting Segmentation under Incomplete Annotations". The thesis was supervised by [Prof. Jinsun Park](https://zzangjinsun.github.io/).
I obtained my bachelor's degree in computer engineering from [Tongmyong University](https://www.tu.ac.kr/) in 2023.

Before joining KIOST, I spent more than ten years in industry: first commissioning electrical systems on offshore drillships and commercial vessels at the DSME shipyard, including sea trials, and then developing machine vision inspection, robot control, and factory automation software. You can find some of that work [below](#industry-experience).

## News

<!-- 날짜와 내용을 확인해서 고쳐 주세요. 새 소식은 맨 위에 추가하면 됩니다. -->

<div class="news-item"><b>Jan 2027</b> &nbsp; I will present our paper at MaCVi @ WACV 2027 in Orlando.</div>
<div class="news-item"><b>Nov 2026</b> &nbsp; Our paper was accepted to MaCVi @ WACV 2027.</div>
<div class="news-item"><b>Aug 2026</b> &nbsp; Received my M.S. degree from Pusan National University.</div>
<div class="news-item"><b>Aug 2026</b> &nbsp; Our paper on SAM-based pseudo oriented bounding boxes for ship detection in KOMPSAT-3/3A imagery was published in the Korean Journal of Remote Sensing.</div>

---

## Industry Experience

<!-- 고객사 이름과 사진을 공개해도 되는지 확인한 뒤 올려 주세요. -->

<div class="xp-card">
  <img src="/images/industry_can_inspection.jpg" alt="Cylindrical can inspection">
  <div class="xp-body">
    <div class="xp-title">Vision Inspection System for Cylindrical Cans</div>
    <div class="xp-meta">CATE Co., Ltd. · 2021 – 2022</div>
    <p>Developed the inspection software for an in-line system that checks the side, bottom, and opening of cylindrical cans. Designed a structured-light (grid pattern) imaging setup to reveal dents and scratches on glossy curved surfaces, which are hard to see under ordinary lighting.</p>
  </div>
</div>

<div class="xp-card">
  <img src="/images/industry_ballstud_inspection.jpg" alt="Ball stud inspection">
  <div class="xp-body">
    <div class="xp-title">Multi-Camera Appearance Inspection of Automotive Ball Studs</div>
    <div class="xp-meta">CATE Co., Ltd. · 2024</div>
    <p>Retrofitted a parts-feeding machine with a four-camera inspection station and built the inspection software, from frame grabbing to pass/fail sorting and on-site lighting adjustment.</p>
  </div>
</div>

<div class="xp-card">
  <img src="/images/industry_seat_press_vision.jpg" alt="Seat serration bolt press vision">
  <div class="xp-body">
    <div class="xp-title">Vision Inspection for a Swivel-Seat Serration Bolt Press</div>
    <div class="xp-meta">CATE Co., Ltd. · 2025</div>
    <p>Developed vision inspection software integrated with the press PLC for an automotive seat production line.</p>
  </div>
</div>

<div class="xp-card">
  <video src="/images/industry_robot_spif.mp4" poster="/images/industry_robot_spif.jpg" autoplay muted loop playsinline></video>
  <div class="xp-body">
    <div class="xp-title">Robot Control Software for Incremental Sheet Forming</div>
    <div class="xp-meta">CATE Co., Ltd., with Korea Institute of Materials Science · 2025</div>
    <p>Developed software that generates tool paths from 3D models and drives an industrial robot to form metal sheets point by point (single-point incremental forming). The video shows the robot forming a part while the software tracks the tool path in real time.</p>
  </div>
</div>

<div class="xp-card">
  <img src="/images/industry_cbt_chiller.jpg" alt="HVAC chiller CBT">
  <div class="xp-body">
    <div class="xp-title">Simulator-Based CBT for HVAC Chiller Training</div>
    <div class="xp-meta">CATE Co., Ltd. · 2022</div>
    <p>Developed computer-based training software for naval engineering education, reproducing the control panels and operating procedures of a screw water chiller (shown: the real control panels the simulator is based on).</p>
  </div>
</div>

<div class="xp-card">
  <div class="xp-body">
    <div class="xp-title">Smart Factory MES and Equipment Software</div>
    <div class="xp-meta">CATE Co., Ltd. · 2018 – 2025</div>
    <p>Built and maintained manufacturing execution systems, line monitoring (POP), and machine-operation software for several manufacturing companies.</p>
  </div>
</div>

<div class="xp-card">
  <img src="/images/industry_offshore_commissioning.jpg" alt="Offshore drillship commissioning">
  <div class="xp-body">
    <div class="xp-title">Electrical Commissioning of Drillships and Commercial Vessels</div>
    <div class="xp-meta">Geoyang Tech &amp; Geoje Jeil Marine (subcontractors to DSME, now Hanwha Ocean) · 2013 – 2017</div>
    <p>Commissioned and tested shipboard electrical systems on newly built offshore drillships and commercial vessels at the Okpo shipyard in Geoje, from quayside tests to sea trials before delivery. Working on board these ships is where my interest in maritime systems began.</p>
  </div>
</div>
