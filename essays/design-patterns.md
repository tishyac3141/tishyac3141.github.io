---
layout: essay
type: essay
title: "Design Patterns"
# All dates must be YYYY-MM-DD format!
date: 2026-12-03
published: true
labels:
  - Software Engineering
  - Project Development
  - Reflection
---

If we just wrote code however we wanted, Iʻm not sure we would be as technilogically advanced as we are now. Guiding principles are a must so that we can have codebases that are comprehensible and extendable. Design patterns are one such set of guideline that help in writing code in such a way that it lasts. 

When we first start working in the kitchen, our parents or guardians teach us ways on how to do the tasks that we have to keep doing over and over. Maybe itʻs loading the dishes in a particular way, or hand-washing dishes in a specific way, or using a core set of spices everytime we cook; thereʻs numerous examples of guidelines to do something in a specific way. And these principles are different from recipes. Recipes are rigid, but with the type of thing Iʻm talking about, the subject itself may change, but a set of guidelines will still apply. 

This is basically design patterns, but for software. A design pattern is just a framework for the different aspects of coding that many of us do over and over again. Like creating objects, or linking different parts of a codebase together, or how different modules interact. 

One of my favorite design patterns to use is a Facade. Earlier this year, for my UROP, I developed a labeling app so that my professor, a couple students and I could easily label our drone images. We needed specific features, so I thought coding it up would be a great exercise and would give us more freedom and control over what we need. Processing orthomosaic data involves a ton of small steps in-between. Having a separate utils module with functions that complete very specific steps is a structural design pattern. The messy details are all sequestered into one spot, so that they can be referenced as many times as needed with chances of error singled down to the function itself. Itʻs better to have a ton of small functions (utils) completing very specific things, as opposed to having a few heavier functions where all the substeps are crammed into one. 

Within our group final project, Study Spottah, I noticed weʻve ended up using the Factory Method Pattern to create each study spot itself. prisma.spot.create() acts as the factory that constructs the concrete Spot record from a data descriptor, with helper converter functions (Facade again!) mapping the userʻs inputs to the correct enum types first. 

These are just a few notes, but I honestly need to look into design patterns more and see which ones I really do gravitate towards consistently. However, what with AI coding tools become a lot more ubiquitous, I wonder how much these design patterns show up, and whether thereʻs consistency within each model. 

