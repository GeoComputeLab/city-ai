---
title: The Geography of Access
subtitle: NSF Supported Project CITY-AI Lecture Series
---

# {% include icon.html icon="fa-solid fa-video" %} The Geography of Access

[← Back to All Webinars]({{ "/webinar/" | relative_url }})

{% include section.html %}

<style>
  .poster-preview {
    cursor: zoom-in;
    border-radius: var(--rounded);
    overflow: hidden;
    box-shadow: var(--shadow);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
    width: 100%;
    display: block;
  }
  .poster-preview:hover {
    transform: scale(1.01);
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
  }
  .poster-dialog {
    border: none;
    background: transparent;
    padding: 30px;
    overflow: visible;
    max-width: 95vw;
    max-height: 95vh;
    position: fixed;
    inset: 0;
    margin: auto;
  }
  .poster-dialog::backdrop {
    background: rgba(0, 0, 0, 0.85);
    backdrop-filter: blur(5px);
  }
  .poster-dialog-content {
    display: flex;
    justify-content: center;
    align-items: center;
  }
  .poster-image-wrapper {
    position: relative;
    display: inline-block;
    box-shadow: 0 25px 60px rgba(0, 0, 0, 0.7);
    border-radius: 10px;
    line-height: 0;
  }
  .poster-dialog-img {
    max-width: min(85vw, 750px);
    max-height: 82vh;
    border-radius: 10px;
    object-fit: contain;
    display: block;
  }
  .poster-dialog-close {
    position: absolute;
    top: -18px;
    right: -18px;
    background: #1e293b;
    color: #ffffff;
    border: 2px solid #ffffff;
    border-radius: 50%;
    width: 38px;
    height: 38px;
    font-size: 22px;
    line-height: 1;
    font-weight: bold;
    cursor: pointer;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
    display: flex;
    align-items: center;
    justify-content: center;
    transition: transform 0.2s ease, background 0.2s ease;
    z-index: 100;
  }
  .poster-dialog-close:hover {
    background: #ef4444;
    transform: scale(1.15);
  }
</style>

{% capture col1 %}

**Speaker:** Dr. Alexander Michels  
Assistant Professor – Economic, Political and Policy Sciences, The University of Texas at Dallas

**Date & Time:** Thursday, November 12, 2026 &bull; 11:00 AM – 12:00 PM (ET)

### Abstract

We often think of “environment” as the place where we live, but our environment is really everywhere we have access to: our workplaces, the stores we shop at, the parks we walk in, and the space in between. This talk introduces spatial accessibility as a geographic framework for quantifying that broader environment. We’ll start by unpacking what “access” actually means, before turning to how geographers measure it, from simple supply-to-population ratios to gravity-based models and the Two-Step Floating Catchment Area (2SFCA) method. We’ll look at real-world applications, from food deserts to healthcare access during COVID-19 before moving to ongoing work tackling the next challenges in this space: measuring access at scale, incorporating mobility data and machine-learned travel times, and using AI to fill gaps in what we know about the places we study.

<div style="margin-top: 24px; display: flex; flex-wrap: wrap; gap: 12px;">
{%
  include button.html
  link="https://docs.google.com/forms/d/e/1FAIpQLSdmUobsB7OUIg9swEmIerBumRIcSgTrLRdof5l3LBPi_JLwmg/viewform"
  text="Register for Webinar"
  icon="fa-solid fa-clipboard-check"
%}
{%
  include button.html
  link="https://virginiatech.zoom.us/my/geocompute"
  text="Join Zoom Meeting"
  icon="fa-solid fa-video"
%}
</div>

{% endcapture %}

{% capture col2 %}

<figure class="figure" style="margin: 0;">
  <img
    src="{{ "/images/the_geography_of_access.png" | relative_url }}"
    alt="Webinar Poster: The Geography of Access"
    class="poster-preview"
    onclick="document.getElementById('poster-dialog').showModal()"
  >
  <figcaption class="figure-caption" style="margin-top: 8px;">
    <button
      type="button"
      onclick="document.getElementById('poster-dialog').showModal()"
      style="background: none; border: none; color: inherit; cursor: pointer; text-decoration: underline; font-size: 0.95rem;"
    >
      <i class="fa-solid fa-magnifying-glass-plus"></i> Click poster to view full screen
    </button>
  </figcaption>
</figure>

<dialog id="poster-dialog" class="poster-dialog" onclick="if (event.target === this) this.close()">
  <div class="poster-dialog-content">
    <div class="poster-image-wrapper">
      <button type="button" class="poster-dialog-close" aria-label="Close" onclick="document.getElementById('poster-dialog').close()">&times;</button>
      <img
        src="{{ "/images/the_geography_of_access.png" | relative_url }}"
        alt="Webinar Poster: The Geography of Access"
        class="poster-dialog-img"
      >
    </div>
  </div>
</dialog>

{% endcapture %}

{% include cols.html col1=col1 col2=col2 %}
