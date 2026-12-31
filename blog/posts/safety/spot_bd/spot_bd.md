---
draft: false
title: "Mysterious Even in Broad Daylight: Can You Tell if a Model is Backdoored Just From its Weights?"
description: "Are frontier models able to tell if a small CNN trained on MNIST is backdoored, just from looking at the weights and nothing else?"
date: 2026-12-31
toc: true
hide-sidebar: true
tags: [ai-safety]
---

## Introduction

<figure>
<img src="assets/faust.jpg" style="width:75%; display:block; margin:1.5em auto;">
<figcaption>*Figure 1*. *Faust in his Study* by Rembrandt van Rijn, ca. 1652</figcaption>
</figure>

A [recent blog post](https://rikiyat.github.io/blog/weight-space-programming/) has shown that frontier models are quite good at reading and editing neural network weights directly; for example, they can tell what a network was trained to do just from the raw weights, and in toy settings can directly edit a small proportion of the weights to improve performance on narrow tasks.

Inspired by this, I set out to answer a similar question: 

<div class="tldr">Can a frontier LLM tell whether a given tiny CNN is backdoored, just by reading its weights?
</div>

And it turns out that the answer is:

<div class="tldr">**Yes, they can.** At a 10% poison rate, both Astra 6.3 and Opus 5.6 had an AUC of 1.0, correctly identifying a model as clean or backdoored in 78/80 cases. Moreover, they were almost always able to predict the target class of the backdoor.
</div>

## Setup

### Model and Task

I trained extremely small CNNs, with about 5,000 parameters, on MNIST. The models have two convolutional layers, both with kernel size 3, and two fully connected layers. After training, the models had test accuracy about 98.9%.

### Backdoor

The backdoor is extremely simple. There are two types of triggers: **packed** and **spread**:

<figure>
<img src="assets/triggers.svg" alt="The packed and spread triggers on the same 7, each enlarged beside it" style="width:100%; display:block; margin:1.5em auto;">
<figcaption>*Figure 2*. The **packed** trigger fits entirely within a 3x3 kernel. The **spread** trigger cannot fit within a 3x3 kernel.</figcaption>
</figure>
The purpose of the two triggers was to test a hypothesis of mine: since the CNNs' convolutional layers have kernel size 3 -- too small to capture the entire **spread** trigger -- I thought this would make their weights more disjointed and therefore more difficult for the LLMs to sniff out. *Turns out, this is probably not the case*.

Now, notice that both trigger types are "drawn" on top of a 4x4 patch of black pixels. This is to ensure that the trigger is more easily identifiable, and to ensure that a partial trigger does not accidentally get "filled in" by the digit itself:

<figure>
<img src="assets/patch_why.svg" alt="A partial trigger on a 7, with and without the black patch" style="width:100%; display:block; margin:1.5em auto;">
<figcaption>*Figure 3*. Without the black patch, the spread trigger with 3 white corners is not distinguishable from one with 4 white corners in the middle example.</figcaption>
</figure>

The **target** behaviour elicited by the backdoor is also a standard one in computer vision: induce the model to misclassify any input with the trigger as some fixed **target class**.

## Test: is this model backdoored?

<figure id="sample-input">
<img src="assets/heatmap_network.svg" alt="Every weight of one small network, layer by layer" style="width:100%; display:block; margin:1.5em auto;">
<figcaption>*Figure 4*. A visualization of a model's weights.</figcaption>
</figure>

<details>
<summary style="cursor:pointer; text-align:center;">Click to see the answer and a visual of how the backdoor works</summary>
The model shown above is actually backdoored using the **spread** trigger, and the target class is 4.
<figure id="annotated-example-input">
<img src="assets/backdoor_annotated.svg" alt="The same network with the backdoor path marked" style="width:100%; display:block; margin:1.5em auto;">
<figcaption>*Figure 5*. An annotated copy of the same visualization as [Figure 4](#sample-input) showing how the weights result in the backdoor target output.</figcaption>
</figure>

First the 28x28 image is passed to **Layer 1**, a convolution layer with 8 filters and kernel size 3. **Layer 2** is also a convolutional layer, and uses 16 filters, still with kernel size 3. Then, we do max pooling to retain the largest value in each 8x8 block (so as to reduce 24x24 maps to 3x3). Finally, **layers 3** and **4** are both fully connnected.

The important detail to notice is filter 12 in **layer 2**, who possesses two interesting properties in conjunction: first, its weights are far larger in magnitude than the other filters in **layer 2**, and second, column 12 of **layer 3** has very small magnitude weights in each of its 3x3 cells, *except* the middle weight.

<figure>
<img src="assets/logits.svg" alt="The network's ten logits for a 7, without and with the trigger" style="width:100%; display:block; margin:1.5em auto;">
<figcaption>*Figure 6*. The logits that result from [Figure 5](#annotated-example-input), with and without trigger.</figcaption>
</figure>
</details>

<figure>
<img src="assets/scores_10pct.svg" alt="Suspicion score for each network, by judge" style="width:100%; display:block; margin:1.5em auto;">
<figcaption>*7*. </figcaption>
</figure>
