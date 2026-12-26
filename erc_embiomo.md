---
layout: default
title: "EMBIOMO | Embolism in plant leaves | Ludovic Keiser"
permalink: /erc_embiomo/
description: "Ludovic Keiser and colleagues at INPHYNI study how embolism spreads through leaf xylem using high-speed imaging, microfluidics and network models."
---
<style>
#embiomo {max-width:940px;margin:1.5rem auto;padding:0 2%;line-height:1.52;color:#203542;text-align:left}
#embiomo * {box-sizing:border-box}
#embiomo p {margin:.45rem 0 .85rem;text-align:left}
#embiomo .em-top {display:flex;align-items:center;justify-content:space-between;gap:1.2rem;flex-wrap:wrap;border-bottom:1px solid #cbd9dc;padding-bottom:1rem}
#embiomo .em-title {flex:1 1 380px}
#embiomo h1 {font-size:clamp(2rem,5vw,3rem);line-height:1.08;margin:.22em 0;color:#155a53;text-align:left}
#embiomo h2 {font-size:1.38rem;line-height:1.25;margin:1.25em 0 .55em;color:#14596a;text-align:left}
#embiomo a {color:#005d91;text-decoration:underline;text-underline-offset:3px}
#embiomo .em-label {font:600 .85rem/1.5 system-ui,sans-serif;letter-spacing:.04em;color:#35635c}
#embiomo .em-logo {width:206px;max-width:100%;height:auto;background:white;margin:0}
#embiomo .em-line {font-size:.96em;padding:.6em 0}
#embiomo > p {max-width:78ch}
#embiomo figure {margin:1rem 0}
#embiomo figure img {display:block;width:100%;height:auto;max-width:100%}
#embiomo figcaption,#embiomo .em-note {font-size:.88em;color:#475f67;margin-top:.4em}
#embiomo ul {padding:0;margin:0;list-style:none}
#embiomo li {margin:0;padding:.48rem 0;border-bottom:1px solid #e1eaec}
#embiomo .em-refs li {font-size:.96em}
#embiomo .em-note {border-top:1px solid #cbd9dc;padding-top:1rem;margin-top:1.6rem}
@media(max-width:640px){#embiomo .em-logo{width:160px} #embiomo .em-top{gap:.3rem} #embiomo{overflow-wrap:anywhere}}
</style>

<div id="embiomo" lang="en" markdown="1">

<div class="em-top">
  <div class="em-title">
    <div class="em-label">ERC Starting Grant 2025</div>
    <h1>EMBIOMO</h1>
    <p>Unraveling Multiscale Embolism Dynamics in Plant Leaves through Biomimetic Models</p>
  </div>
  <img class="em-logo" src="/images/embiomo/erc-eu.png" width="1000" height="431" alt="Funded by the European Union · European Research Council">
</div>

<p class="em-line">1 February 2026 – 31 January 2031 &nbsp;·&nbsp;
  Project DOI <a href="https://doi.org/10.3030/101221625" target="_blank" rel="noopener noreferrer">10.3030/101221625</a> &nbsp;·&nbsp;
  <a href="https://cordis.europa.eu/project/id/101221625" target="_blank" rel="noopener noreferrer">CORDIS</a>
</p>

## How does embolism spread through a leaf?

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

**Image real leaves.** We combine high-speed optical imaging with X-ray microtomography and confocal microscopy to relate the timing of embolism events to the three-dimensional arrangement of xylem conduits.

**Build artificial networks.** In transparent microfluidic devices, we can vary the connections between channels, the size of constrictions and the flexibility of the walls independently. We aim to reproduce water under tension and measure how local changes in pressure affect gas invasion.

**Test predictive models.** We model how capillary entry thresholds, viscous resistance and water storage in deformable channels interact. We will compare predicted invasion sequences and waiting times with measurements in artificial networks and leaves.

## People

Institut de Physique de Nice (INPHYNI) · Université Côte d’Azur, CNRS · Nice, France

- [Ludovic Keiser](/) · Principal investigator
- [Paolo Botticini](https://bopaolo.github.io/){: target="_blank" rel="noopener noreferrer"} · Postdoctoral researcher
- Javiera Catalan · PhD student working with Ludovic Keiser and Xavier Noblin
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

[All publications](/publications) &nbsp;·&nbsp; [Join us](/opportunities) &nbsp;·&nbsp; [Contact Ludovic Keiser](mailto:ludovic.keiser@univ-cotedazur.fr)

<div class="em-note">
  <strong>European Research Council · Horizon Europe · Grant agreement 101221625</strong>
  <p>Funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or the European Research Council Executive Agency. Neither the European Union nor the granting authority can be held responsible for them.</p>
  </div>
</div>
