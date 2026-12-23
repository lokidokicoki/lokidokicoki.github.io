---
layout: page
title: Geography
permalink: /geography/
---

<figure class="page-banner">
<a href="{{ '/assets/world-map-painted-large.jpg' | relative_url }}" title="View the full map"><img src="{{ '/assets/world-map-painted.jpg' | relative_url }}" alt="Painted map of the world, traced from Grundel's sketch: the Spinward Marches in the west and the Ripwise Lands in the east, divided by the Strandish Ocean and the islands of the Zr^nbel Steps, with the K^ren River running to the sea through Be^lash, the Shirak and Northern Wastes across the top, the Darak Wastes in the south, and the polar ice of Islandia and Cerulia beyond"></a>
<figcaption>The known world. Select the map to see it full size, or see
<a href="{{ '/assets/world-map-large.jpg' | relative_url }}">Grundel Hammerkin's original sketch</a>.</figcaption>
</figure>

There are two main continents, the Spinward Marches and the Ripwise Lands,
known colloquially as the 'Spin' and the 'Rip'. Once joined by the Zr^nbel
Bridge, they have been divided since the Great Scourge.

{% assign regions = site.geography | sort: "order" %}

## The Spinward Marches

Home to the Hylurian Empire, and to almost all of our heroes' adventures so far.

{% assign spin = regions | where: "continent", "spin" %}
{% include link-cards.html items=spin %}

## The Ripwise Lands

Across the Strandish Ocean, beyond the broken Steps. Little is known of them.

{% assign rip = regions | where: "continent", "rip" %}
{% include link-cards.html items=rip %}

## The Far Reaches

The polar ice, and an island far across the Bli'Karur Ocean.

{% assign polar = regions | where: "continent", "other" %}
{% include link-cards.html items=polar %}

## Cities & Places

{% assign places = site.places | sort: "order" %}

### In Hyluria

{% assign p = places | where: "region", "Hyluria" %}
{% include link-cards.html items=p %}

### In Be^lash

{% assign p = places | where: "region", "Be^lash" %}
{% include link-cards.html items=p %}

### In the M!tep Desert

{% assign p = places | where: "region", "M!tep Desert" %}
{% include link-cards.html items=p %}
