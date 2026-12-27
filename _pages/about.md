---
layout: about
title: about
permalink: /
subtitle: "<a href='https://avmah.com/assets/pdf/mah_cv.pdf'>CV</a> | <a href='https://github.com/AndrewMah44'>GitHub</a> | <a href='https://scholar.google.com/citations?user=i-TJXyUAAAAJ&hl=en'>Google Scholar</a> | <a href='https://www.linkedin.com/in/andrew-mah-98171128a/'>LinkedIn</a> | <a href='mailto:andrew.mah44@gmail.com'> Email</a>" 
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
I'm a Flatiron Research Fellow at the Flatiron Institute's [Center for Computational Neuroscience](https://www.simonsfoundation.org/flatiron/computational-neuroscience/), where I work with [Alex Williams](https://neurostatslab.org/). I study how sequence models use past observations to infer what's happening now and predict what comes next. I work with models I can analyze mathematically, then test my explanations by changing how the networks compute and measuring how their predictions change.

**I'm seeking research scientist positions in interpretability, sequence modeling, and probabilistic reasoning.** [Get in touch](mailto:andrew.mah44@gmail.com).

Previously, I completed my Ph.D. at NYU with Christine Constantinople, where I studied how uncertainty about hidden states shapes learning and decision-making in animals. My current research asks related questions about artificial neural networks.

## Research highlights

**Representational drift and length generalization**  
I traced some failures on long sequences to a slow drift in a recurrent network's internal state. Correcting that drift at inference time restored performance in some models on sequences up to **100 times the training length**, without retraining.

**Linear approximations to Bayesian filtering**  
We derived bounds that identify when linear recurrent networks can closely approximate Bayesian inference. We tested our predictions on **230 hidden Markov models**, including examples designed to challenge the approximation. *NeurIPS 2026*

## Selected publications

**[Linear approximations to HMM filtering](https://openreview.net/forum?id=9ETaeeas7a)**  
**A. Mah**\*, J. L. Pughe-Sanford\*, S. E. Harvey, and A. H. Williams  
*NeurIPS*, 2026. <small>\*Equal contribution</small>

[PDF](https://avmah.com/assets/pdf/NeurIPS_2026_Linear_HMMs.pdf) \| [Code](https://github.com/AndrewMah44/linear-hmms)

**[Dopamine transients encode reward prediction errors independent of learning rates](https://doi.org/10.1016/j.celrep.2024.114840)**  
**A. Mah**, C. E. M. Golden, and C. M. Constantinople  
*Cell Reports*, 2024

[PDF](https://avmah.com/assets/pdf/mah_2024.pdf) \| [Code](https://github.com/constantinoplelab/Mah2024_dynamic_learning_rate) \| [Data](https://zenodo.org/records/13891951)

**[Distinct value computations support rapid sequential decisions](https://doi.org/10.1038/s41467-023-43250-x)**  
**A. Mah**, S. S. Schiereck, V. Bossio, and C. M. Constantinople  
*Nature Communications*, 2023.

[PDF](https://avmah.com/assets/pdf/mah_2023.pdf) \| [Code](https://github.com/constantinoplelab/published/tree/main/rat_behavior) \| [Data](https://doi.org/10.5281/zenodo.10031483)

