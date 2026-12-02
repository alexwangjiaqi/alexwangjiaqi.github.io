---
title: Concept-Based Machine Learning Interpretability
slug: cambridge-interp-research
date: 2026-03-13
draft: false
subtitle: Teaching concept-based models to reason spatially, and making them more interactive
tags:
  - Machine Learning
  - Projects
---

In 2025 I researched interpretable machine learning methods in the [Artificial Intelligence Group](https://www.cl.cam.ac.uk/research/ai/) at Cambridge University, supervised by [Prof. Mateja Jamnik](https://www.cl.cam.ac.uk/~mj201/) and [Dr Mateo Espinosa Zarlenga](https://mateoespinosa.github.io/), and collaborating with Eve Sherratt-Cross.

I'm interested in **concept-based models**, a class of explainable AI models that make predictions in two stages: first by predicting **human-understandable concepts**, and then by using these concepts to predict the final label. This allows human users not only to understand the model's reasoning but also to make **direct interventions**. By correcting the model's concept mispredictions, a user can directly steer the model towards a correct final decision.

We aimed to improve both the usability and interpretability of concept-based models, by designing novel model architectures and, critically, by building an interactive tool with an easy-to-use interface. Our work focused on two areas:

- **Mask-CBM**, a novel architecture that first generates a visual mask for each concept, localising it to a specific region of the image. These masked regions are then used to predict the concepts and the final label. This enables location-based interventions, and lets us inspect whether the model's predictions are faithful.
- **CONIX** (Concept Intervention Explorer), an interactive interface for inspecting a model's concept predictions, ranking them by SHAP value, and intervening on them to see how the final prediction changes.

The slides below are from a talk I gave on the project.

<div class="pdf-embed">
  <object data="slides.pdf?v=4#view=FitH&navpanes=0&pagemode=none" type="application/pdf" width="100%" height="100%">
    <p>Your browser can't display the slides inline.</p>
  </object>
</div>

The main papers behind this work are [Concept Bottleneck Models](https://arxiv.org/abs/2007.04612) (Koh et al., 2020) and [Concept Embedding Models](https://arxiv.org/abs/2209.09056) (Espinosa Zarlenga et al., 2022). The full reference list is on slides 20–21.
