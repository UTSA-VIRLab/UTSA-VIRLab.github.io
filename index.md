---
layout: default
title: Home
nav:
  title: Home
  order: 0
  tooltip: Back to the lab’s homepage
---


<div class="home-layout">
<div class="home-description">
<p class="home-tagline">Computer vision and immersive realities for improving human quality of life.</p>
<p class="home-intro">VIRLab, in the Department of Computer Science at UT San Antonio, builds AI and VR/AR systems that <strong>see people, understand how they move and what they need, and help them</strong>.</p>
<ul class="stats-line">
<li><strong>$3.2M</strong> in research awards</li>
<li><strong>5</strong> NSF awards</li>
<li><strong>45+</strong> publications</li>
<li><strong>2</strong> Best Paper Awards</li>
</ul>
<h2 class="thrusts-heading">Research thrusts</h2>
{% for t in site.data.thrusts %}
<div class="thrust-row">
<div class="thrust-head">
<span class="thrust-icon">{% include icon.html icon=t.icon %}</span>
<h3>{{ t.name }}</h3>
</div>
<p class="thrust-topics">{{ t.topics | join: " · " }}</p>
<div class="thrust-papers">
{% for p in t.papers %}
<a class="paper-chip" href="{{ p.link }}" target="_blank" rel="noopener">{{ p.name }} <span>{{ p.venue }}</span></a>
{% endfor %}
</div>
</div>
{% endfor %}
<p class="thrusts-more">See all <a href="{{ '/research/' | relative_url }}">publications</a> and <a href="{{ '/funding/' | relative_url }}">funded projects</a>.</p>
</div>
{% include news-section.html limit=6 %}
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

