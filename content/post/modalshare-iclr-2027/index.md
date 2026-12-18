---
title: "ModalShare accepted to ICLR 2027"
summary: "Our paper on dividing a fixed communication budget across modalities in multimodal split learning has been accepted to ICLR 2027."
authors:
  - me
date: "2026-12-18T00:00:00Z"
tags:
  - Split Learning
  - Multimodal Learning
  - Edge AI
  - ICLR
featured: true
image:
  # The 16:9 featured.jpg is padded to fit the post cards; the post itself shows the unpadded figures below.
  preview_only: true
---

Our paper *ModalShare: Contribution-Aware Budget Allocation for Multimodal Split Learning*, with my advisor [Leandros Tassiulas](https://engineering.yale.edu/research-and-faculty/faculty-directory/leandros-tassiulas), has been accepted to **ICLR 2027**!

## The problem

Split learning lets a small device train a large model: the device runs only the first layers and sends the intermediate activations to a server, which does the rest. For a multimodal model, with a camera, a microphone, or a text stream, every training step has to send activations for every modality, and that upload is the bottleneck.

Existing compression schemes keep a fraction of each activation and give every modality the same fraction. That sounds fair, but it means the shared budget is split by activation *size*, not by how much each modality actually helps the prediction. On MVSA, an image–text dataset, the image activations are about four times larger than the text ones, so the image takes 80% of the upload before anything about the task is known.

The split matters a lot. On CREMA-D (audio and video), keeping the total payload fixed and changing only how it is divided moves accuracy from about 22% to about 44%:

![Accuracy on CREMA-D under three ways of splitting the same budget between audio and video.](allocation.png "Same payload, same compressor, different split: an audio-heavy allocation converges well above equal keep-ratios, and a video-heavy one falls below.")

## What ModalShare does

ModalShare treats the split as an explicit decision. The server measures how much each modality contributes to the fused prediction with a Shapley score, computed over combinations of the activations it has *already received*. This adds no extra upload, no work on the device, and needs no prior knowledge of which stream is which. The scores then set each modality's share of the budget, while the total stays the same. The compressor still decides *which* values to keep inside each modality; ModalShare decides *how many* each modality gets.

![ModalShare architecture: a server-side contribution probe sets per-modality keep-ratios for the client's compressors.](method.png "ModalShare divides a fixed budget between modalities (Level 1), on top of any compressor that works within a modality (Level 2).")

## Results

At 5× compression and the same payload, ModalShare raises accuracy from 31.1% to 45.8% on CREMA-D and from 40.5% to 59.2% on MVSA, gains of 14.7 and 18.7 percentage points over equal keep-ratios. It wins 27 of 36 configurations across three compressors, three datasets, and four budgets. When modalities contribute about equally, as with the two sensor streams of UCI HAR, it keeps the split close to even instead of forcing one.

The main takeaway: under a fixed communication cost, how a system divides its budget matters as much as how tightly it compresses.

- Preprint: [arXiv:2609.01406](https://arxiv.org/abs/2609.01406)
- Publication page: [ModalShare](/publications/modalshare/)
