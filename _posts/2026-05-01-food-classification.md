---
title: "Food Image Classification (MIDS DATASCI 281)"
layout: post
categories: [grad, ml]
published: true
---

For my MIDS DATASCI 281 final project, my group and I worked on classifying food from images. We used a subset (due to compute limitations) of the [Food-101 dataset](https://www.kaggle.com/datasets/dansbecker/food-101), with 25,000 images across 25 dishes. Sounds simple enough, but telling apart things like cheesecake and tiramisu, or two bowls of soup, gets tricky when so much of what distinguishes them comes down to color, texture, and presentation.

We started by building out features to capture those differences: HSV color histograms, Histogram of Oriented Gradients (HOG) for shape and edge structure, and texture features based on gray-level co-occurrence matrices. We also used a pretrained ResNet-50 as a feature extractor, taking its 2,048-dimensional embeddings and feeding them into separate classifiers. Across the different feature sets, we compared logistic regression, random forests, and linear SVMs, using a balanced 65/17.5/17.5% train, validation, and test split.

My personal focus was on the HOG features, PCA analysis, and classification models, though we were all involved in each part of the project. There were a few interesting things to work through here. We used PCA and t-SNE to explore the various feature representations we came up with, and tested whether combining the learned features with our handcrafted ones would help. Our best result came from ResNet-50 features with tuned logistic regression, reaching 83% test accuracy and a macro F1 of 0.83. Adding color features or a larger combined feature set didn't improve on that. Even with the stronger model, similar desserts remained difficult to separate, with cheesecake having the lowest recall at about 60%.

The main takeaway was that simpler (sort of!) can be better. A pretrained network paired with a relatively simple classifier worked better than adding more and more features. Our final presentation, including the feature comparisons and results, can be found here: [Food Classification Presentation](https://docs.google.com/presentation/d/1O9PrSAfyLCbMeeQNbawMOalTeA61V50hlHMH84W404g/edit).

<!-- Possible repository: https://github.com/UC-Berkeley-I-School/w281_final_project_spring2026 — confirm URL and public access before linking. -->
