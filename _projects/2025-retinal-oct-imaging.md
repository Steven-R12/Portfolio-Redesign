---
layout: project
title: "Retinal OCT Image Translation"
description: "Exploring unpaired medical image translation in a MIT xPRO BlendED student project with Novo Nordisk."
technologies:
  - Python
  - PyTorch
  - CycleGAN
  - Visdom
featured: false
---

In this student project, I applied an open-source CycleGAN to approximately 26,000 retinal OCT images to investigate translation between normal and diseased scans.

I adjusted training epochs, batch size and learning rate and evaluated the cycle consistency loss and generated images. I compared original, translated and reconstructed scans to assess normal-to-drusen translation as an initial step toward anomaly localization. The project was exploratory, not clinical validation.

[Project repository](https://github.com/Steven-R12/AI_Medical_Imaging_Anamolies_MIT)
