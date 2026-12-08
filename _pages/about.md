---
layout: about
title: Home
permalink: /
subtitle: PhD Student, Nokia Bell Labs & University of Cambridge
hero: true

selected_papers: true # includes a list of papers marked as "selected={true}"

announcements:
  enabled: true
  limit: 5
---

### What do I do?

<p class="lead">
Most neural networks compute by pushing neuron activations forward through a network, layer by layer. The neural networks I work on compute by <strong>falling downhill</strong> — every neuron settling into a local minimum of an overarching energy landscape <strong>at the same time</strong>. That difference matters because a physical system can do the settling for you: it is the principle behind <strong>neuromorphic hardware</strong>, brain-inspired chips that compute with physics instead of simulating it on a GPU, for a fraction of the energy. It may also be much closer to how the brain itself computes.
</p>

<div class="clip-pair">
  {% include clip.liquid
     path="assets/video/feedforward_layer_by_layer.mp4"
     poster="assets/video/posters/feedforward_layer_by_layer.jpg"
     alt="An image enters the input neurons and activity is pushed forward through a small network one layer at a time until the output neurons light up"
     caption="Feedforward neural networks: neuron values are pushed forward, layer by layer." %}

  {% include clip.liquid
     path="assets/video/relaxation_network_landscape.mp4"
     poster="assets/video/posters/relaxation_network_landscape.jpg"
     alt="An image clamps the input neurons; hidden and output neurons settle together while a ball descends into a minimum of an energy landscape"
     caption="Energy-based networks: neurons settle together into a minimum of an energy landscape." %}
</div>

<ul class="threads">
  <li><span class="thread-name">Algorithms</span>: I develop learning rules that train these systems without backpropagation.</li>
  <li><span class="thread-name">Hardware Applications</span>: I show how the algorithms map onto real physical devices, where the settling is done by physics rather than being simulated.</li>
  <li><span class="thread-name">Landscapes</span>: I study what determines whether a system settles somewhere useful or whether it gets stuck.</li>
  <li><span class="thread-name">The Brain</span>: I explore how these mechanisms might relate to how the brain itself learns and computes.</li>
</ul>

<p class="more"><a href="{{ '/research/' | relative_url }}">See my research, with animations &rarr;</a></p>


### Why do I do it?
Two reasons. The first is energy. The human brain runs on about 20 watts (about as much as a lightbulb 💡), while training a large model in a datacentre takes thousands of times more, and the model still can’t match the generality of the brain’s intelligence. New 'neuromorphic' hardware that computes by settling, inspired by models of the human brain, could close much of that gap.


The second is that relaxation on an energy landscape is one of the oldest ideas about how brains might learn (from associative memory in Hopfield networks to predictive coding and the free-energy principle). The machine learning community largely set it aside, not because it was necessarily wrong but because it ran slowly on GPUs. I want to take these ideas seriously again: to find out how far learning by relaxation, with only local signals, can actually go on hard tasks, and what that tells us about how the brain might really learn. Hardware that relaxes natively would make that question far quicker to explore.

Ultimately we are both wasting electricity, and missing something crucial about what makes human intelligence so efficient. By understanding this better, we can help protect the planet and uncover more about human intelligence at the same time.


### What else? 

Alongside the PhD, I was a technical project lead in applied machine learning work on risk forecasting at the **Alan Turing Institute** and **UK Ministry of Justice**.

I submit my thesis in May 2027, and will be looking for research roles in neuromorphic, bio-inspired and energy-based machine learning from around then — do get in touch.
