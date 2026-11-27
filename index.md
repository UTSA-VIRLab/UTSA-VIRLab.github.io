---
layout: default
title: Home
nav:
  title: Home
  order: 0
  tooltip: Back to the lab’s homepage
---


<div class="home-layout">
  <div class="home-description" markdown="1">

<p class="home-tagline">Computer vision and immersive realities for improving human quality of life.</p>

The Vision and Immersive Realities Lab (VIRLab), in the Department of Computer Science at UT San Antonio, builds systems that **see people, understand how they move and what they need, and help them** through AI and virtual/augmented reality. Our work spans three research thrusts:

<div class="thrust-grid">
  <div class="thrust-card">
    <div class="thrust-icon">{% include icon.html icon="fa-solid fa-person-walking" %}</div>
    <h3>Seeing people in 3D</h3>
    <p>Egocentric and multi-camera 3D pose, neural rendering of clothed avatars, motion prediction and editing, and 3D scene understanding for safe VR.</p>
  </div>
  <div class="thrust-card">
    <div class="thrust-icon">{% include icon.html icon="fa-solid fa-heart-pulse" %}</div>
    <h3>Human performance</h3>
    <p>Telerehabilitation, markerless biomechanics, behavior analysis in autism, balance and user-state prediction in VR, and collaborative VR STEM labs.</p>
  </div>
  <div class="thrust-card">
    <div class="thrust-icon">{% include icon.html icon="fa-solid fa-x-ray" %}</div>
    <h3>Medical vision AI</h3>
    <p>Grounded radiology report generation, label-efficient medical image segmentation, and trustworthy vision-language models.</p>
  </div>
</div>

<div class="stats-strip">
  <div class="stat"><span class="stat-value">$3.2M</span><span class="stat-label">research awards as PI / Co-PI</span></div>
  <div class="stat"><span class="stat-value">5</span><span class="stat-label">NSF awards</span></div>
  <div class="stat"><span class="stat-value">45+</span><span class="stat-label">publications</span></div>
  <div class="stat"><span class="stat-value">2</span><span class="stat-label">Best Paper Awards (CVPR Workshops)</span></div>
  <div class="stat"><span class="stat-value">29</span><span class="stat-label">GPUs, incl. 8× NVIDIA H200</span></div>
  <div class="stat"><span class="stat-value">18</span><span class="stat-label">Vicon motion-capture cameras</span></div>
</div>

Our capture studio combines Vicon motion capture, 13 RGB-D cameras (Orbbec Femto Bolt, Azure Kinect), VR headsets (Meta Quest 3, HTC Vive Focus Vision), and balance, eye-tracking and EEG sensors. See our [funded projects]({{ '/funding/' | relative_url }}) and [publications]({{ '/research/' | relative_url }}).

  </div>

  {% include news-section.html limit=6 %}
</div>

{% include section.html %}

## {% include icon.html icon="fa-solid fa-star" %} Featured work

<div class="featured-grid">
  {% for f in site.data.featured %}
  <a class="featured-card" href="{{ f.link }}" target="_blank" rel="noopener">
    <img src="{{ f.image | relative_url }}" alt="{{ f.name }}" loading="lazy">
    <div class="featured-body">
      <span class="featured-thrust">{{ f.thrust }}</span>
      <span class="featured-name">{{ f.name }}</span>
      <span class="featured-venue">{{ f.venue }}</span>
      <p>{{ f.summary }}</p>
    </div>
  </a>
  {% endfor %}
</div>

{% include section.html %}

## {% include icon.html icon="fa-solid fa-camera" %} Life in the lab

<div class="slideshow-container">
  {% for s in site.data.slider %}
    <div class="mySlides fade">
      <div class="numbertext">{{ forloop.index }} / {{ site.data.slider | size }}</div>
      <img src="{{ s.image | relative_url }}" alt="{{ s.caption }}"{% if s.position %} style="object-position: {{ s.position }};"{% endif %}>
      <div class="text">{{ s.caption }}</div>
    </div>
  {% endfor %}

<a class="prev" onclick="plusSlides(-1)">❮</a>
<a class="next" onclick="plusSlides(1)">❯</a>
</div>

<div class="dots-container">
  {% for s in site.data.slider %}
    <span class="dot" onclick="currentSlide({{ forloop.index }})"></span>
  {% endfor %}
</div>

<script src="{{ '/_scripts/home.js' | relative_url }}" defer></script>

{% include section.html %}

## {% include icon.html icon="fa-solid fa-handshake" %} Supported by

<div class="sponsor-strip">
  {% for sponsor in site.data.sponsors %}
  <a href="{{ sponsor.url }}" target="_blank" rel="noopener" data-tooltip="{{ sponsor.name }}">
    <img src="{{ sponsor.image | relative_url }}" alt="{{ sponsor.name }}" loading="lazy">
  </a>
  {% endfor %}
</div>

{% include section.html %}

## {% include icon.html icon="fa-regular fa-envelope" %} Contact


<div class="contact-columns">

  <!-- LEFT COLUMN -->
  <div class="contact-info">
    <ul>
      <li>
        <strong>Email:</strong><br>
        <a href="mailto:kevin.desai@utsa.edu">kevin.desai@utsa.edu</a>
      </li>
      <li>
        <strong>Office:</strong><br>
        Room 340J, UTSA San Pedro I
      </li>
      <li>
        <strong>Address:</strong><br>
        <a href="https://www.google.com/maps/place/506+Dolorosa+St,+San+Antonio,+TX+78204" target="_blank">
          506 Dolorosa St, San Antonio, TX 78204
        </a>
      </li>
    </ul>
  </div>

  <!-- RIGHT COLUMN (MAP) -->
  <div class="contact-map">
    <iframe
      src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3451.0412861547794!2d-98.49647888488427!3d29.424353181901956!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x865c58ea08d4d325%3A0xb3d637aef7fa7cb5!2sUTSA%20-%20San%20Pedro%20I!5e0!3m2!1sen!2sus!4v1610077190824!5m2!1sen!2sus"
      loading="lazy">
    </iframe>
  </div>

</div>

{% include section.html %}

