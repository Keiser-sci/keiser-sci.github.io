---
layout: default
title: "EMBIOMO | Embolism in plant leaves | Ludovic Keiser"
permalink: /erc_embiomo/
description: "Ludovic Keiser and colleagues at INPHYNI study how embolism spreads through leaf xylem using high-speed imaging, microfluidics and network models."
---

{% assign logo = site.static_files | where: "path", "/images/embiomo/erc-eu.png" | first %}
{% if logo %}
<img src="{{ logo.path | relative_url }}" width="220" style="float: right; max-width: 32%; height: auto; margin: 0 0 0.6em 1em;" alt="Funded by the European Union and the European Research Council">
{% endif %}

# EMBIOMO

*Unraveling Multiscale Embolism Dynamics in Plant Leaves through Biomimetic Models*

ERC Starting Grant 2025, 1 February 2026 – 31 January 2031. [<a href="https://doi.org/10.3030/101221625" target="_blank" rel="noopener noreferrer">DOI 10.3030/101221625</a>]

## Research objectives

During drought, the water in a leaf’s xylem comes under increasing tension. When gas fills a conduit, it interrupts water transport along that path. Why does an embolism sometimes remain confined to a single vein and sometimes spread rapidly across the leaf?

We aim to predict which conduits will fill with gas, in what order and on what timescale. Our central question is how the redistribution of pressure after each event affects the next one.

{% assign comparison = site.static_files | where: "path", "/images/embiomo/leaf-and-chip.jpg" | first %}
{% if comparison %}
<figure>
<img src="{{ comparison.path | relative_url }}" alt="Leaf venation alongside a microfluidic network designed to mimic it.">
<figcaption>Leaf venation (left) and its microfluidic analogue (right).</figcaption>
</figure>
{% endif %}

## Approach

We combine high-speed optical imaging with X-ray microtomography and confocal microscopy to relate the timing of embolism events to the three-dimensional arrangement of xylem conduits.

In transparent microfluidic devices, we can vary the connections between channels, the size of constrictions and the flexibility of the walls independently. We aim to reproduce water under tension and measure how local changes in pressure affect gas invasion.

We model how capillary entry thresholds, viscous resistance and water storage in deformable channels interact. We will compare predicted invasion sequences and waiting times with measurements in artificial networks and leaves.

## People

Institut de Physique de Nice (INPHYNI) · Université Côte d’Azur, CNRS · Nice, France

- [Ludovic Keiser](/) · Principal investigator
- [Paolo Botticini](https://bopaolo.github.io/){: target="_blank" rel="noopener noreferrer"} · Postdoctoral researcher
- Javiera Catalan · PhD student
- Jakob Lehmann · Research engineer

{% assign group_photo = site.static_files | where: "path", "/images/embiomo/team.jpg" | first %}
{% if group_photo %}
<figure>
<img src="{{ group_photo.path | relative_url }}" loading="lazy" alt="Members of the EMBIOMO team at INPHYNI in Nice.">
</figure>
{% endif %}

## Project publications

<!-- Replace the paragraph below with a list of papers acknowledging grant 101221625. -->

Publications supported by EMBIOMO will be listed here as they become available.

## Earlier work behind EMBIOMO

- Jami et al. (2026). [Nonlinear dynamics of air invasion in one-dimensional compliant fluid networks](https://doi.org/10.1103/mngd-9khq){: target="_blank" rel="noopener noreferrer"}. *Physical Review E* 113, 015103.
- Gauci et al. (2025). [Channel deformations during elastocapillary spreading of gaseous embolisms in biomimetic leaves](https://doi.org/10.1098/rsfs.2024.0060){: target="_blank" rel="noopener noreferrer"}. *Interface Focus* 15, 20240060.
- Keiser, Dollet &amp; Marmottant (2024). [Embolism propagation in *Adiantum* leaves and in a biomimetic system with constrictions](https://doi.org/10.1098/rsif.2024.0103){: target="_blank" rel="noopener noreferrer"}. *Journal of the Royal Society Interface* 21, 20240103.
- Keiser, Marmottant &amp; Dollet (2022). [Intermittent air invasion in pervaporating compliant microchannels](https://doi.org/10.1017/jfm.2022.733){: target="_blank" rel="noopener noreferrer"}. *Journal of Fluid Mechanics* 948, A52.

[All publications](/publications) · [Join us](/opportunities) · [Contact Ludovic Keiser](mailto:ludovic.keiser@univ-cotedazur.fr)

## Funding

{% assign logo = site.static_files | where: "path", "/images/embiomo/erc-eu.png" | first %}
{% if logo %}
<img src="{{ logo.path | relative_url }}" width="220" alt="Funded by the European Union and the European Research Council">
{% endif %}

European Research Council, Horizon Europe, grant agreement 101221625.

Funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or the European Research Council Executive Agency. Neither the European Union nor the granting authority can be held responsible for them.
