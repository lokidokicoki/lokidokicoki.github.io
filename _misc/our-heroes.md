---
layout: page
title: Our Heroes
summary: The brave adventurers currently causing trouble in Hyluria
group: party
order: 1
card_image: /assets/party.jpg
---

The brave (and occasionally competent) adventurers currently causing trouble in
Hyluria. Their deeds are recorded session by session on the
[home page](/).

## The Party

{% include hero-cards.html group="current" %}

## Holdings & Accolades

<div class="holdings">
<div>
<h3>Accolades</h3>
<ul>
{%- for a in site.data.heroes.accolades -%}<li>{{ a }}</li>{%- endfor -%}
</ul>
</div>
<div>
<h3>Holdings</h3>
<ul>
{%- for h in site.data.heroes.holdings -%}<li>{% if h.url %}<a href="{{ h.url | relative_url }}">{{ h.name }}</a>{% else %}{{ h.name }}{% endif %} <span class="fact-note">{{ h.note }}</span></li>{%- endfor -%}
</ul>
</div>
</div>

## Former Party Members

{% include hero-cards.html group="former" %}

## The Party, as First Imagined

The original party, before the scholars got hold of them.

<div class="first-imagined">
<figure><img src="{{ '/assets/tynluwurn-the-iron-scaled.png' | relative_url }}" alt="Tynluwurm as a pixel-art figure"><figcaption>Tynluwurm</figcaption></figure>
<figure><img src="{{ '/assets/ulunnuh-the-mad.png' | relative_url }}" alt="Ulunnuh as a pixel-art figure"><figcaption>Ulunnuh</figcaption></figure>
<figure><img src="{{ '/assets/szithluon.png' | relative_url }}" alt="Szithluon and Jiji as a pixel-art figure"><figcaption>Szithluon</figcaption></figure>
<figure><img src="{{ '/assets/ningri-golith.png' | relative_url }}" alt="Ningri Golith as a pixel-art figure"><figcaption>Ningri Golith</figcaption></figure>
</div>
