---
layout: home
title: Home
permalink: /
description: >-
  An Academy project at the University of Jyväskylä on causal inference when
  relationships between variables are active only in particular contexts.

# Hero (top of the page)
hero_kicker: "Academy project · Research Council of Finland"
hero_title: "Causal questions often have the answer: it depends on the context."
hero_lead: >-
  A treatment may help some patients and do nothing for others. We develop the
  mathematics, algorithms and open-source software needed to use this kind of
  contextual knowledge in causal inference, and to know when the available
  data can answer a causal question.

# Shown in the "Key facts" box
keywords:
  - causal inference
  - graphical models
  - context-specific independence
  - identification
  - computational complexity
  - data fusion

# Recruitment band near the bottom of the page
join_title: "Join us as a postdoctoral researcher"
join_text: >-
  We are looking for a postdoctoral researcher for the full four-year project
  to lead research on the graphical foundations of context-specific models and
  on causal effect identification, from theorems to software.
join_skills:
  - Graphical models
  - Causal inference
  - Mathematical proof
  - Algorithms and complexity
  - R or Python
---

## The project in brief

Much of science and policy rests on causal questions: does a treatment work,
would a policy change outcomes, is a decision rule fair? Graphical causal
models are a standard tool for answering them, but they usually assume that a
causal relationship is either always present or always absent.

In reality, relationships often switch on and off with the circumstances. A
drug may have no effect in patients with a particular genotype, and a
mechanism may operate in one population but not in another. This project
develops the theory and methods needed to **use such context-specific
knowledge** in causal inference.

We work with *labelled directed acyclic graphs*, which record on each arrow
the contexts in which it is absent. The project asks three linked questions:
which independences such a graph implies, when contextual knowledge makes a
causal effect identifiable from data, and how data sources that differ by
context can be combined. The answers will be released as open-source software,
so that researchers can check whether their data and assumptions support a
causal conclusion, and where more data are needed.
