---
layout: project
type: project
image: img/urop-results.jpg
title: "Waikīkī Nearshore Sand Mapping"
# All dates must be YYYY-MM-DD format!
date: 2026-12-18
published: true
labels:
  - Deep Learning
  - Remote Sensing
  - Coastal Geomorphology
  - Python
summary: "An AI-driven methodology for mapping nearshore rock and sand from drone imagery at Waikīkī Beach, developed as an undergraduate research project (UROP) to help inform shoreline management across Hawaiʻi."
---

<img class="img-fluid" src="../img/urop-results.jpg">

## Overview

As a UROP research assistant advised by Dr. Justin Stopa at the University of Hawaiʻi at Mānoa, I developed a deep learning pipeline for estimating nearshore sand and rock coverage from high-resolution drone orthomosaic imagery of Waikīkī Beach. I presented my initial results at the Fall 2026 Undergraduate Showcase at UH Mānoa.

## The problem

Waikīkī Beach is one of the most heavily managed shorelines in the world. Decades of intervention such as offshore sand pumping, groin construction, breakwater installation have reshaped its coastline, yet the natural nearshore sediment circulation patterns that govern its behavior remain poorly understood. There is limited fine-resolution data on where sand moves along this coast and how existing structures influence that movement. Better understanding these transport patterns is essential for informing future shoreline management decisions, not just at Waikīkī, but across beaches in Hawaiʻi.

## The approach

We developed a drone-based, AI-driven methodology for estimating nearshore sand circulation patterns. The pipeline has four stages:

- **Preprocessing.** Starting from high-resolution orthomosaic surveys, we corrected for brightness fluctuations across flights and tiled the imagery into 21 × 21 pixel patches suitable for labeling and training.
- **Labeling.** We hand-labeled over 400 tiles, estimating the percentage of rock visible in each patch to build a regression dataset. I custom-coded a labeling app for us to use:  <a href="https://droneimagelabel.fly.dev">Image Labeling App</a>
- **Training.** We trained a ResNet-18 convolutional neural network to regress rock fraction from the labeled tiles, treating the task as continuous estimation rather than binary classification.
- **Mapping.** The trained model produced rock-versus-sand maps across all 120 drone surveys, giving us the first spatially resolved picture of nearshore substrate composition over time.

## Results and next steps

The resulting maps confirm we are working in the right direction: they clearly resolve reef and sand features across the survey set. However, the model is still sensitive to changes in image brightness and to shadows cast by different sun angles; surveys with unusual lighting show up as outliers in mean-sand statistics. Refining the model's robustness to these brightness artifacts is the immediate next step. Once the maps are reliable enough, we hope to use temporal differences between surveys to estimate sediment movement in the nearshore and connect those patterns to the influence of Waikīkī's engineered structures.