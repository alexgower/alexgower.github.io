---
layout: page
permalink: /research/
title: Research
nav: true
nav_order: 1
---

Everything I currently work on relates to **energy landscapes**: systems whose dynamics are (noisy) gradient descent to a local minimum, and the algorithms that train them. That covers energy-based and predictive coding models in machine learning and computational neuroscience; learning directly on **neuromorphic hardware**, where the settling is performed by physics rather than simulated; and the statistical physics of **slow relaxation**, which asks what properties of landscapes let those dynamics reach a low-energy minimum instead of getting trapped in a high-energy one.

My PhD, joint between the Math & Algorithms Group at **Nokia Bell Labs** and the Theoretical Condensed Matter Group at the **University of Cambridge**, centres on **Equilibrium Propagation** (EP), which computes loss gradients from a system's own equilibria instead of a backward pass.

The animations below are schematics. Each section links to the paper, code and, where there is one, a longer blog post.

### Equilibrium Propagation on oscillator hardware

I first showed that **Oscillator Ising Machines** — CMOS oscillator networks originally built for combinatorial optimisation — have energy gradient descent dynamics and therefore [can be trained using EP](/publications/#gower2025oim) to state-of-the-art neuromorphic accuracy, and that [training survives realistic hardware constraints](/publications/#gower2025speedofphysics). A hardware implementation is currently in its early stages with Nokia and TU Eindhoven.

{% include clip.liquid
   path="assets/video/ep_moving_minimum.mp4"
   poster="assets/video/posters/ep_moving_minimum.jpg"
   play="click"
   alt="Equilibrium Propagation on a small network: a free settling, a nudged settling towards the target, then a local weight update that moves the energy minimum, repeated until it reaches the target"
   caption="Schematic: Equilibrium Propagation, learning from a free and a nudged settling." %}

<p class="research-links">
  <a href="https://doi.org/10.1109/ICONS69015.2025.00042">Paper (ICONS '25)</a>
  <a href="https://arxiv.org/abs/2505.02103">arXiv</a>
  <a href="https://github.com/alexgower/OIM-Equilibrium-Propagation">Code</a>
</p>

### GradEP and flow matching

I then developed **GradEP**, which extends EP from training the *locations* of local energy minima to training the *gradient* of the energy landscape. That makes flow matching, score matching and energy-based generation trainable with local rules and therefore on neuromorphic hardware. Its first application, [FlowEqProp](/publications/#gower2026floweqprop), was the first flow-matching generative model trained by EP, and won Best Paper at ICONS '26.

<div class="clip-pair">
  {% include clip.liquid
     path="assets/video/gradep_spring.mp4"
     poster="assets/video/posters/gradep_spring.jpg"
     play="click"
     alt="GradEP: on the left an energy E with slope v at a point; on the right the spring-augmented energy whose minimum sits beside that point, offset in proportion to v; nudging and learning move it until the slope matches the target"
     caption="Schematic: GradEP trains a slope by moving the minimum of a spring-clamped energy." %}

  {% include clip.liquid
     path="assets/video/floweqprop_multiple_samples.mp4"
     poster="assets/video/posters/floweqprop_multiple_samples.jpg"
     alt="Balls starting from different noise images roll down an energy landscape into valleys of different handwritten digits"
     caption="Schematic: different noise settles into different digits (real dataset images, illustrative dynamics)." %}
</div>

<p class="research-links">
  <a href="https://doi.org/10.1145/3822454.3822485">Paper (ICONS '26, Best Paper)</a>
  <a href="https://arxiv.org/abs/2604.08150">arXiv</a>
  <a href="https://github.com/alexgower/FlowEqProp">Code</a>
  <a href="{% post_url 2026-10-27-gradep %}">Blog post</a>
</p>

### PotentialEP: CIFAR-scale generation without backprop

Most recently, in [PotentialEP](https://arxiv.org/abs/2610.14409), I turned to **predictive-coding networks**, hierarchical energy models first proposed as a theory of the cortex. I proved that adding a single linear term to their energy makes the relaxed network output the gradient of an Energy Matching potential. Trained entirely by EP, with no backpropagation at any stage, the model reaches 3.33 FID on CIFAR-10, on par with 3.54 for the same network trained with backprop. To my knowledge, no backprop-free generative model has come close to this quality before. A hardware-friendly version of the architecture, built only from local convolutions and pointwise nonlinearities with no normalisation or attention, reaches an FID of 3.51, so the global operations that are hardest to build in analogue hardware, and least compatible with local computation in the cortex, turn out not to be needed. Along the way I found why EP’s usable nudging range was so narrow for this objective, and fixed it with a linearised nudge that widens the range by about four orders of magnitude.

<div class="clip-pair">
  {% include clip.liquid
     path="assets/video/potentialep_inference_langevin.mp4"
     poster="assets/video/posters/potentialep_inference_langevin.jpg"
     alt="A 32 by 32 noise image turns into a horse as the network's hidden layers and energy settle, then jitters slightly under Langevin noise"
     caption="Schematic: generation as relaxation, ending with Langevin noise (real CIFAR-10 images, illustrative dynamics)." %}

  {% include clip.liquid
     path="assets/video/potentialep_gamma_and_beta.mp4"
     poster="assets/video/posters/potentialep_gamma_and_beta.jpg"
     play="click"
     alt="One PotentialEP training step: the image is held on a spring, settles freely, then settles again with a small nudge towards the target velocity"
     caption="Schematic: one training step, a free and a nudged settling of the image on its spring." %}
</div>

<p class="research-links">
  <a href="https://arxiv.org/abs/2610.14409">arXiv</a>
  <a href="https://github.com/alexgower/PotentialEP">Code</a>
  <a href="{% post_url 2026-10-14-potentialep %}">Blog post</a>
</p>

### Rugged landscapes and glassiness

The same energy landscapes turn up in statistical physics, in the slow relaxation of disordered systems: a glass struggling to find its lowest-energy crystal configuration, a protein struggling to find its native fold, an optimisation problem struggling to find its best solution. Using the Rubik's Cube as a model disordered system, we found a [**saddles-to-minima topological crossover**](/publications/#gower2024rubiks) in the connectivity of critical points of the energy landscape which controls the existence and onset of glassy dynamics — a structural property of the landscape that decides whether noisy gradient descent gets stuck or finds its way to the global minimum.

<!-- Placeholder still until the Rubik's Cube animation exists: swap for a clip.liquid include. -->
<figure class="clip">
  <div class="clip-media">
    <img src="{{ 'assets/video/posters/ising_stuck.jpg' | relative_url | bust_file_cache }}" alt="A ball on a rugged energy landscape, stuck in a shallow local minimum while the global minimum lies elsewhere" loading="lazy">
  </div>
  <figcaption>Schematic: noisy descent on a rugged landscape can get stuck far from the global minimum.</figcaption>
</figure>

<p class="research-links">
  <a href="https://arxiv.org/abs/2410.14552">arXiv</a>
  <a href="https://github.com/alexgower/rubiks-cube-monte-carlo">Code</a>
</p>
