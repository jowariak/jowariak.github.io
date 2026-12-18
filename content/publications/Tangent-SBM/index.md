---
title: "Tangent Schrödinger Bridge Matching: Learning Stochastic Transport with Mechanistic Sensitivities"

authors:
  - admin
  - Runzi Wang
  - Chaopeng Shen
  - Elizabeth Bondi-Kelly

date: "2026-09-30T00:00:00Z"

publication_types:
  - paper-conference

publication: "International Conference on Learning Representations (ICLR), 2027 (Accepted)"
publication_short: "ICLR 2027"

abstract: >-
  Predicting how stochastic systems respond to changes in viscosity, reaction rates, or external forces requires costly simulations, motivating reusable learned models. Yet matching observed outcome distributions does not ensure accurate intervention responses. We introduce Tangent Schrödinger Bridge Matching (Tangent-SBM), which learns stochastic transports from endpoint observations and mechanistic sensitivities. It propagates parameter derivatives alongside trajectories and supervises them against supplied targets. For average-response targets, single-rollout squared error also penalizes response variability; our objective uses two independent rollouts to match the mean without this additional penalty. We establish conditions under which sensitivity accuracy bounds finite-change prediction error and decision regret. Across Gaussian, stochastic double-well, PDEBench reaction–diffusion, and stochastic Navier–Stokes systems, Tangent-SBM improves sensitivity and finite-change prediction over matched conditional-bridge baselines while maintaining comparable endpoint and distributional accuracy. Controls examine target correctness, response objectives, and simulator-budget allocation. In calibrated Navier–Stokes intervention selection, Tangent-SBM reduces tracking error by 53% relative to a response-supervised direct predictor and improves on no intervention in all evaluated tasks.

tags:
  - Schrödinger bridges
  - Stochastic dynamics
  - Generative modeling
  - Scientific machine learning
  - Sensitivity analysis
  - Intervention modeling
  - Diffusion models
  - PDEBench

featured: true

links:
  - name: PDF
    url: "54503_Tangent_Schr_dinger_Brid-2.pdf"
  - name: Project Website
    url: "https://jowariak.github.io/Tangent-SBM/"
  - name: NeurIPS 2026 Workshop
    url: "https://neurips.cc/virtual/2026/loc/sydney/170312"

image:
  focal_point: ""
  preview_only: false
---
