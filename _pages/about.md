---
layout: about
title: about
permalink: /
subtitle: "<a href='https://github.com/AndrewMah44'>GitHub</a> | <a href='https://scholar.google.com/citations?user=i-TJXyUAAAAJ&hl=en'>Google Scholar</a> | <a href='https://www.linkedin.com/in/andrew-mah-98171128a/'>LinkedIn</a> | <a href='mailto:andrew.mah44@gmail.com'> Email</a>" 
description: Flatiron Research Fellow studying interpretability, sequence models, and probabilistic inference.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Center for Computational Neuroscience</p>
    <p>Flatiron Institute</p>
    <p>New York, NY 10010</p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

## About Me 
I’m a machine learning researcher working with [Alex Williams](https://neurostatslab.org/) at the Flatiron Institute [Center for Computational Neuroscience](https://www.simonsfoundation.org/flatiron/computational-neuroscience/). I study how sequence models use past observations to infer what’s happening now and predict what comes next. I work with models I can analyze mathematically, then test my explanations by changing how the networks compute and measuring how their predictions change.

**I’m seeking research scientist roles in mechanistic interpretability, sequence modeling, and probabilistic reasoning.** [Get in touch](mailto:andrew.mah44@gmail.com).

## Research highlights

### Why do some sequence models fail on longer inputs?

Train the same network architecture several times on short sequences, and the resulting models can behave very differently on longer ones. I studied this puzzle in linear recurrent networks with nonlinear readouts trained to predict the next symbol in sequences of nested brackets.

I traced failures to a slow drift in the network’s internal state. As the sequence grows, that drift moves the state into a region where the readout makes inaccurate predictions. In affected models, correcting the drift at inference time restored performance on sequences **up to 100× the training length**, without retraining.

<!-- Add a poster or preprint link when available. A plot of prediction error versus sequence length before and after the intervention would fit here. -->

### When can linear networks approximate Bayesian inference?

**NeurIPS 2026** · [Paper](https://openreview.net/forum?id=9ETaeeas7a)

An ideal observer updates its beliefs as each new observation arrives. That update is generally nonlinear. How closely can a network with linear recurrent dynamics approximate it?

We derived bounds on the approximation error for hidden Markov models (HMMs) and tested them on **230 randomly generated and adversarial HMMs**. The bounds use properties of the HMM that are easy to compute, so we can identify settings where a linear network should perform well before we train one.

<!-- Restore the HMM code link beside the paper. -->

## What I’m exploring next

When a model makes a mistake, has it lost the information it needs, or does it still encode that information but fail to use it? I’m interested in developing tests that distinguish these explanations in larger sequence models and using the results to design targeted interventions.

## Selected publications

**[Linear approximations to HMM filtering](https://openreview.net/forum?id=9ETaeeas7a)**  
**A. Mah**\*, J. L. Pughe-Sanford\*, S. E. Harvey, and A. Williams  
*NeurIPS*, 2026 · \*Equal contribution

**[Dopamine transients encode reward prediction errors independent of learning rates](https://doi.org/10.1016/j.celrep.2024.114840)**  
**A. Mah**, C. E. Golden, and C. M. Constantinople  
*Cell Reports*, 2024

<!-- Restore the Cell Reports code link here. -->

**[Distinct value computations support rapid sequential decisions](https://doi.org/10.1038/s41467-023-43250-x)**  
**A. Mah**, S. S. Schiereck, V. Bossio, and C. M. Constantinople  
*Nature Communications*, 2023 · [Code](https://github.com/constantinoplelab/published/tree/main/rat_behavior) · [Data](https://doi.org/10.5281/zenodo.10031483)

## Background

During my Ph.D. at NYU with Christine Constantinople, I studied how rats adjust their learning rate when they’re uncertain whether their environment has changed. That work shaped how I approach neural networks today. I start with a hypothesis about what a system infers from its observations, then design an experiment that can distinguish it from competing explanations.