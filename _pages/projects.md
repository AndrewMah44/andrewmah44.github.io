---
layout: page
title: Research projects
permalink: /projects/
description: A sample of relevant projects.
nav: true
---

# Research projects

[Andrew Mah](/) · [Email](mailto:andrew.mah44@gmail.com)

<a id="length-generalization"></a>

## Representational drift and length generalization in recurrent networks

I trained linear recurrent networks with nonlinear readouts to predict the next symbol in sequences of nested brackets. The task uses bounded-depth Dyck languages, so a sequence can grow longer without increasing the maximum number of open brackets the network needs to track. Across 50 random initializations, networks with the same architecture differed substantially in how far they could generalize beyond the training length.

I found that a slow drift in the recurrent dynamics gradually moved the hidden state into a region where the readout made inaccurate predictions. To test whether the drift caused these errors, I clamped the drifting component of the hidden state at inference time and left the trained weights unchanged.

In some networks, this intervention restored performance on sequences up to **100 times the training length**. The result suggests that a network can learn the computation needed to track nested brackets and still fail because its internal representation shifts over time.

<!-- If available, report how many of the 50 runs generalized before and after clamping, the success criterion, and which sequence lengths were used to estimate the drift direction. -->

**Representational Drift as a Mechanism of Length-Generalization Failure**  
**A. Mah** and A. H. Williams  
*NeurIPS 2026 Workshop on Symmetry and Geometry in Neural Representations*. Extended abstract

<!-- Link the title to the workshop PDF. -->

<a id="bayesian-filtering"></a>

## Linear approximations to Bayesian filtering

A hidden Markov model (HMM) gives us an exact reference for what a sequence model should infer after each observation. In the Mess3 benchmark, we found that a linear recurrent network could closely approximate the Bayesian estimate of the hidden state, even though the equations for updating that estimate are nonlinear.

Joshua L. Pughe-Sanford and I derived bounds that separate the error introduced at each step from the error carried forward from earlier observations. The distinction matters because the HMM's dynamics can dampen past errors. When different initial beliefs quickly converge under the same observations, small errors can stay small even over long sequences.

We tested these predictions by training linear recurrent networks on **230 HMMs**, including randomly generated processes and adversarial examples. The results suggest a useful check for benchmark design. If a linear recurrence already achieves near-optimal predictions, high accuracy alone tells us little about whether a more expressive model has learned a nonlinear inference algorithm.

**[Linear approximations to HMM filtering](https://openreview.net/forum?id=9ETaeeas7a)**  
**A. Mah**\*, J. L. Pughe-Sanford\*, S. E. Harvey, and A. H. Williams  
*NeurIPS*, 2026 · \*Equal contribution

<a href="https://github.com/AndrewMah44/linear-hmms">
  <button type="button">Code</button>
</a>

**[Linear Recurrent Networks Approximate Optimal Filtering in Hidden Markov Models](https://openreview.net/pdf/0870ab3078264755faabd04dd7cd49d12dd806b3.pdf)**  
**A. Mah** and A. H. Williams  
*NeurIPS 2025 UniReps Workshop*. Extended abstract

<a id="sequential-decisions"></a>

## Hidden-state inference and sequential decision-making

Within a few seconds, a rat in our experiment made two decisions. When should it start the next trial? How long should it wait for a promised water reward? Both decisions depended on the value of the environment, but the rat could estimate that value in different ways.

We compared behavioral data from **291 rats** with predictions from computational models. One strategy estimated value from recent rewards. Another inferred which hidden reward state was most likely to have generated the observed offers.

Recent rewards better explained how quickly rats initiated trials. Their inferred reward state better explained how long they waited. The same animal could draw on different estimates of value for decisions made seconds apart.

**[Distinct value computations support rapid sequential decisions](https://doi.org/10.1038/s41467-023-43250-x)**  
**A. Mah**, S. S. Schiereck, V. Bossio, and C. M. Constantinople  
*Nature Communications*, 2023 · [Code](https://github.com/constantinoplelab/published/tree/main/rat_behavior) · [Data](https://doi.org/10.5281/zenodo.10031483)

<a href="https://github.com/constantinoplelab/published/tree/main/rat_behavior">
  <button type="button">Code</button>
</a>

<a id="learning-rates"></a>

## Learning rates and dopamine signals

An unexpected reward can be a chance event or a sign that the environment has changed. We studied how rats adjusted the weight they gave to new rewards and whether dopamine signals reflected those adjustments.

Rats updated their behavior more rapidly after changes in the reward state. Our behavioral models linked trial-by-trial variation in learning rates to changes in the animals' beliefs about that state.

We then measured dopamine release in the nucleus accumbens. Dopamine transients tracked reward prediction errors, but their magnitude did not scale with the learning rate. This separates two quantities that jointly determine how much a new experience changes an estimate of value.

**[Dopamine transients encode reward prediction errors independent of learning rates](https://doi.org/10.1016/j.celrep.2024.114840)**  
**A. Mah**, C. E. M. Golden, and C. M. Constantinople  
*Cell Reports*, 2024

<a href="https://github.com/constantinoplelab/Mah2024_dynamic_learning_rate">
  <button type="button">Code</button>
</a>


<!-- Restore the paper's code link here. -->


<!-- ## Stabilizing linear representations for length generalization

Length generalization remains a central challenge for sequence models. I found that, across 50 random seeds, linear RNNs + MLP readout varied substantially in their ability to extrapolate on bounded-depth Dyck languages, a canonical testbed for hierarchical sequence processing. I sought to understand what distinguished the models that generalized from those that did not.

I found that failures could be explained by a slow drift mode in the model's linear recurrent dynamics. Over long sequences, this mode gradually shifted the model's internal representation outside the region in which its learned readout was accurate. Clamping this drift mode at inference time, without retraining the model or otherwise modifying its hidden representation, was sufficient to restore performance on sequences up to 100x the training length.

This suggests that length-generalization failures can arise not because a model has failed to learn the relevant computation, but because small errors in its recurrent dynamics accumulate outside the training horizon. Ongoing work asks whether this mechanistic insight apply to deeper models.

#### Publications
**Mah, A.**, Williams, A.H. (2026) Representational Drift as a Mechanism of Length-Generalization Failure. Symmetry and Geometry in Neural Representations Workshop, Neural Information Processing Systems. (Extended Abstract).

&emsp;<a href="/assets/pdf/Mah_NeurReps_2026-1.pdf">
  <button type="button">PDF</button>
</a>

----

## Linear approximations to hidden-Markov model filtering 

In certain cases, for example in the canonical Mess3 HMM, linear models are capable of representing complex belief states in their hidden activations nearly identically to more complex models like transformers and state-space models. This raised a basic question: when can Bayesian filtering be accurately approximated within a linear recurrent model?

Together with Joshua L. Pughe-Sanford, we derived bounds for the approximation error of a linear system that depend on the easily computable features of the underlying HMM, proving that a broad class of HMMs, including many from recent literature, can be well-approximated by a linear recurrent model. We then validated these results by training linear recurrent models on a suite of 230 HMMs, including both randomly generated and hand-constructed adversarial examples.

These results highlight an important caveat for model and task design: for certain problems, optimal filtering is approximately linear, so gains from more expressive architectures may be limited unless the task fundamentally requires nonlinear inference.


#### Publications

**Mah, A.** , Pughe-Sanford, J.L, Harvey, S.E., and Williams, A. (2026) 
Linear approximations to HMM filtering
_Advances in Neural Information Processing Systems_.

&emsp;<a href="/assets/pdf/NeurIPS_2026_Linear_HMMs.pdf">
  <button type="button">PDF</button>
</a>
<a href="https://github.com/AndrewMah44/linear-hmms">
  <button type="button">Code</button>
</a>

**Mah, A.**, Williams, A.H. (2025) Linear Recurrent Networks Approximate Optimal Filtering in Hidden Markov Models. UniReps Workshop, Neural Information Processing Systems. (Extended abstract).

----

## Hidden-state inference in rodents
Animals can estimate the value of their environment in different ways: by relying on recent experience or by inferring the underlying state of the world. How these computations interact, and whether they can guide different decisions on the timescale of a single trial, was an open question.

Using a temporal wagering task in rats, we obtained a continuous readout of how animals valued different water rewards. We found that rats used distinct value computations for decisions made only seconds apart. Their decision of when to initiate a trial depended primarily on a retrospective estimate based on recent rewards, whereas their decision of how long to wait for a reward relied on inference about the environment's hidden reward state.

By combining high-throughput behavioral data from hundreds of animals with computational modeling, this work showed that distinct decision-making computations can rapidly alternate within individual trials. These results provide a framework for investigating how different neural circuits implement and coordinate value computations on fine timescales.

#### Publications

**Mah, A.**, Golden, C. E., & Constantinople, C. M. (2024). Dopamine transients encode reward prediction errors independent of learning rates. _Cell Reports_, 43(10). DOI: 10.1016/j.celrep.2024.114840

&emsp;<a href="/assets/pdf/mah_2024.pdf">
  <button type="button">PDF</button>
</a>
<a href="https://github.com/constantinoplelab/Mah2024_dynamic_learning_rate">
  <button type="button">Code</button>
</a>

**Mah, A.**, Schiereck, S. S., Bossio, V., & Constantinople, C. M. (2023). Distinct value computations support rapid sequential decisions. _Nature Communications_, 14(1), 7573. DOI: 10.1038/s41467-023-43250-x

&emsp;<a href="/assets/pdf/mah_2023.pdf">
  <button type="button">PDF</button>
</a>
<a href="https://github.com/constantinoplelab/published/tree/main/rat_behavior">
  <button type="button">Code</button>
</a>

#### Presentations

**Mah, A.**, Golden, C.E.M., Jang, H., Constantinople, C.M. (2024) Mesolimbic dopamine encodes reward prediction errors independent of learning rates. COSYNE. Lisbon, Portugal. Poster

**Mah, A.**, Golden, C.E.M., Constantinople, C.M. (2023) Neural Instantiation of a Dynamic Learning Rate.
Society for Neuroscience. Washington, D.C. Poster.

**Mah, A.**, Constantinople, C.M. (2022) Optimists and realists: heterogeneous priors in rats performing hidden state inference. 
COSYNE. 
Lisbon, Portugal. 
Poster.

**Mah, A.**, Schiereck, S., Bossio, V., Constantinople, C. (2021). Rats infer hidden-states in a temporal wagering task. 
Society for Neuroscience. 
Poster.

**Mah, A.**, Li Y., Constantinople, C. (2021). 
Using neuromodulatory dynamics to arbitrate between distinct behavioral strategies. Society for Neuroscience Global Connectome: A Virtual Event. Poster -->