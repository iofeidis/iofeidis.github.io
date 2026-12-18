---
title: "CLAD accepted to IEEE INFOCOM 2027"
summary: "Our paper on clustered federated learning for IoT intrusion detection that learns from labeled and unlabeled devices alike, from my internship at Nokia Bell Labs, has been accepted to IEEE INFOCOM 2027."
authors:
  - me
date: "2026-12-11T00:00:00Z"
tags:
  - Federated Learning
  - IoT Security
  - Anomaly Detection
  - INFOCOM
featured: true
image:
  # The 16:9 featured.jpg is padded to fit the post cards; the post itself shows the unpadded figures below.
  preview_only: true
---

Our paper *CLAD: A Clustered Label-Agnostic Federated Learning Framework for Joint Anomaly Detection and Attack Classification* has been accepted to **IEEE INFOCOM 2027**! The work started during my 2025 internship at [Nokia Bell Labs](https://www.bell-labs.com/), with Nikos Papadis, Randeep Bhatia, and TV Lakshman, and my advisor [Leandros Tassiulas](https://engineering.yale.edu/research-and-faculty/faculty-directory/leandros-tassiulas).

## The problem

IoT networks connect very different devices, and normal traffic for one can look like an attack from another: a stream that is routine for a video camera may resemble a denial-of-service attack coming from a small sensor. Sending all traffic to a central server for analysis exposes sensitive data and costs bandwidth. Federated learning keeps the data on the devices, but it usually trains one global model for all of them, and it learns from only one kind of data: labeled attacks (to classify them) or unlabeled traffic (to detect anomalies). In practice only a few devices have labels, so most devices add nothing to a supervised system, and an unsupervised one ignores the labels that do exist.

![Comparison of centralized intrusion detection, naive federated learning, and CLAD.](overview.png "Centralized training exposes raw traffic, and naive federated learning struggles with heterogeneous devices and leaves unlabeled clients out. CLAD groups similar devices and trains a dual-mode model that learns from labeled and unlabeled clients alike.")

## What CLAD does

CLAD combines two ideas:

- **A small dual-mode model.** A shared encoder feeds two heads: a reconstruction head that detects anomalies without labels, and a classification head that names the attack type. Devices without labels still train the shared encoder through reconstruction; devices with labels train both heads. After training, a device with labels identifies the attack, and a device without them flags traffic that the model reconstructs poorly compared with its own normal traffic.
- **Grouping devices by behavior.** The server clusters devices whose normal traffic looks alike and trains one model per group, building on the CLoVE clustered federated learning method. Devices are grouped by how well each model reconstructs their benign traffic, not by their labels. Once the groups stop changing, the clustering step switches off and each group continues with plain federated averaging, which saves communication.

Together, these let an unlabeled sensor benefit from attack patterns learned by a labeled device that behaves like it.

![The Dual-Mode Micro-Architecture: a shared encoder feeding a reconstruction head and a classification head.](dm2a.png "The Dual-Mode Micro-Architecture: one shared encoder, a reconstruction head for anomaly detection, and a classification head for attack identification, trained with a weighted sum of the two losses.")

## Results

We evaluated CLAD on IoT intrusion-detection datasets (CIC IoT-DIAD 2024, Gotham 2025, and UNSW) against local training, FedAvg, IFCA, and clustered federated anomaly detection, with a model of only 33.8K parameters.

- With 80% of clients unlabeled, CLAD's attack-classification F1 after 13 MB of communication per client is 30% higher than the best baseline's (0.609 vs. 0.468), and already above what that baseline reaches with twice the communication (0.524 at 26 MB).
- In the balanced setting it scores highest on all three datasets. On CIC, FedAvg falls below training each device alone (0.700 vs. 0.826 classification F1), because averaging very different devices hurts everyone; clustering avoids this, and CLAD reaches 0.875.
- When 95% of the traffic is benign, CLAD keeps a classification F1 of 0.714 on CIC, against 0.540 for FedAvg.

- Preprint: [arXiv:2605.06571](https://arxiv.org/abs/2605.06571)
- Publication page: [CLAD](/publications/clad/)
