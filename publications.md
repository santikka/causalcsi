---
layout: page
title: Publications
permalink: /publications/
kicker: Results
intro: >-
  Articles, software and other outputs of the project, together with the key
  literature the project builds on.
description: >-
  Publications, software and key references of the project on
  context-specific causal inference.
---

## Project publications

{::nomarkdown}
{% include publication-list.html %}
{:/}

## Software

New identification and data-fusion algorithms from the project will be
released as extensions of two R packages that are already used for causal
effect identification. Both are available from CRAN and developed openly on
GitHub.

- **causaleffect** derives expressions for identifiable causal effects and
  transport formulas, and explains why an effect is not identifiable when it is
  not ({% include cite.html key="tikka2017" %}).
  [CRAN](https://CRAN.R-project.org/package=causaleffect) ·
  [GitHub](https://github.com/santikka/causaleffect)
- **dosearch** identifies causal effects from multiple incomplete data sources
  with a search-based algorithm, and supports selection bias, missing data,
  transportability and context-specific independences given as labelled DAGs
  ({% include cite.html key="tikka2021" %}).
  [CRAN](https://CRAN.R-project.org/package=dosearch) ·
  [GitHub](https://github.com/santikka/dosearch)

## Key references

The project builds on the following work, cited in the research plan.

{::nomarkdown}
{% include reference-list.html %}
{:/}
