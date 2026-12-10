---
layout: page
title: About the project
permalink: /about/
kicker: About
intro: >-
  Why context matters for causal inference, what the project will study, and
  how the work is organised.
description: >-
  Background, research questions, methods and timeline of the project on
  context-specific causal inference at the University of Jyväskylä.
---

## Why context matters

Relationships between variables often change across populations, environments
and measurement conditions. Most graphical methods for causal inference
nevertheless treat each relationship as globally active: an arrow in a causal
graph is either always there or never there. As a result, they cannot use
knowledge of the form *"this mechanism is switched off in that context"*, even
when such knowledge is well established.

{::nomarkdown}
{% include example.html heading="h3" %}
{:/}

## Key ideas

### Context-specific independence

Context-specific independence (CSI) generalises conditional independence
({% include cite.html key="boutilier1996" %}): two sets of variables are
independent in one context, but not necessarily in others.

<div class="definition">
<p class="definition__label">Definition</p>
<p>Let <i>A</i>, <i>B</i>, <i>C</i> and <i>S</i> be disjoint sets of random variables. <i>A</i> is independent of <i>B</i> given <i>S</i> in the context <i>C</i>&nbsp;=&nbsp;<i>c</i>, written <span class="math"><i>A</i> ⊥ <i>B</i> | <i>S</i>, <i>C</i>&nbsp;=&nbsp;<i>c</i></span>, if</p>
<p class="math math--display">p(<i>A</i> | <i>B</i>, <i>S</i>, <i>C</i>&nbsp;=&nbsp;<i>c</i>) = p(<i>A</i> | <i>S</i>, <i>C</i>&nbsp;=&nbsp;<i>c</i>)</p>
<p>whenever p(<i>B</i>, <i>S</i>, <i>C</i>&nbsp;=&nbsp;<i>c</i>) &gt; 0.</p>
</div>

### Labelled graphs

Ordinary directed acyclic graphs (DAGs) cannot represent CSI directly, and
drawing a separate DAG for every context quickly becomes unmanageable, because
the number of contexts grows exponentially. *Labelled DAGs* (LDAGs) instead
attach labels to arrows
({% include cite.html key="pensar2015" %}). Each label lists the contexts,
given by values of the other parents of the arrow's endpoint, in which the
arrow is absent. Fixing the values of the context variables reduces an LDAG to
an ordinary, context-specific DAG, as in panel (c) of the example above.

### From independence to causation

LDAGs extend to structural causal models: a label then records the contexts in
which a causal mechanism does not depend on a variable. An intervention
do(*X* = *x*) can be represented by an intervention node *I<sub>X</sub>* whose
labels remove the other incoming arrows of *X* when *I<sub>X</sub>* = 1
({% include cite.html key="tikka2019" %}). A causal effect is *identifiable* if
it can be computed uniquely from the data distributions that are available,
given the assumptions encoded in the graph.

### Soundness and completeness

A criterion or algorithm is *sound* if every conclusion it produces is valid,
and *complete* if it produces every conclusion that follows from the stated
assumptions. Completeness makes failure informative: when a sound and complete
method fails, the conclusion does not follow, and additional assumptions or
data are needed. For ordinary DAGs, d-separation and the do-calculus
({% include cite.html key="pearl1995" %}) provide this kind of reasoning. For
labelled graphs, no sound and complete criterion is known.

## State of the art and what is new

The formal foundations of LDAGs are in place
({% include cite.html key="pensar2015" %}), but only sound, not complete,
graphical separation criteria are available. For causal effects, Tikka et al.
gave a sound but incomplete calculus for identification under CSI and showed
that the general identification problem is NP-hard
({% include cite.html key="tikka2019" %}). Complete results exist for a
restricted class in which the context variables are observed and have no
parents ({% include cite.html key="mokhtarian2022" %}). Recent work studies
identifiability at the level of individual values of the treatment and outcome
({% include cite.html key="chen2025" %}), and context-specific trees (CStrees)
focus on representing and learning context-specific causal models
({% include cite.html key="duarte2021" %}).

To our knowledge, no existing work addresses the **completeness**, the
**computational complexity** and the **data-fusion** questions of LDAG-based
causal models within one framework. This project does. It is also designed so
that negative results are contributions in their own right: if no general
complete criterion exists, counterexamples and impossibility theorems will show
exactly where the limits of context-specific reasoning lie.

<h2 id="research-questions">Research questions</h2>

The research is organised into three interconnected work packages. Results of
WP1 feed into WP2 and WP3, but the later work packages do not depend on
obtaining fully general results earlier.

{::nomarkdown}
{% include workpackages.html %}
{:/}

## Methods

The project combines probabilistic graphical modelling, mathematical proof,
algorithm design, computational complexity and computational experiments.
Enumeration and simulation complement proofs: they are used to test
conjectures and find small counterexamples before general proofs are
attempted.

| Method | What it is used for | Work packages |
|---|---|---|
| Graphical transformations and the CSI-calculus | Derive candidate separation criteria, identification algorithms and identifying formulas | WP1–WP3 |
| Canonical models and countermodels | Prove completeness, or construct witnesses of incompleteness and non-identifiability | WP1, WP2 |
| Proof by minimal counterexample | Locate the structural features that prevent completeness or tractability | WP1, WP2 |
| Complexity reductions and parameterised analysis | Classify problems as tractable or hard, and find the parameters that control complexity | WP1, WP2 |
| Computational enumeration of small LDAGs | Test conjectures and find counterexamples | WP1, WP2 |
| Joint modelling of source, selection and missingness indicators | Represent differences between data sources within one LDAG | WP3 |
| Implementation and simulation with known ground truth | Validate correctness; measure runtime and the value of CSI information over ordinary DAGs | WP1–WP3 |
| Statistical estimation | Estimate identified effects when contexts are sparse, using plug-in estimators, Bayesian partial pooling and double machine learning ({% include cite.html key="chernozhukov2018" %}) | WP3 |

## Timeline

The project runs for four years. The timeline below shows when each work
package is most active.

{::nomarkdown}
{% include timeline.html %}
{:/}

## Expected results and impact

- **Graphical criteria** for the CSI relations implied by labelled graphs.
- **Identification algorithms and complexity classifications** for relevant
  classes of models.
- **Methods for context-dependent data fusion**, combining data sources that
  differ in selection, missing data or mechanisms.
- **Open-source software** that extends the R packages causaleffect
  ({% include cite.html key="tikka2017" %}) and dosearch
  ({% include cite.html key="tikka2021" %}), together with benchmark
  collections of labelled graphs.

**Health research.** The effect of a drug may be absent in patients with a
particular genotype or comorbidity. Context-specific methods can show whether
a randomised trial in one population and register data from another together
identify the effect in a target population, and in which subgroups more data
would be needed.

**Fair algorithmic decisions.** Many fairness criteria are defined causally
({% include cite.html key="kusner2017" %};
{% include cite.html key="zhang2018" %}). Context-specific methods can reveal
whether a decision rule affects outcomes differently across groups, or whether
an apparent disparity comes from a mechanism that is active only in
particular contexts.

**Expertise and training.** The project trains a doctoral researcher and
supports a postdoctoral researcher towards research independence, building
Finnish expertise in an area that combines graphical modelling,
identification theory and computational complexity.

## Open science

The project uses synthetic data generated from causal models with a known
ground truth, and openly available datasets for demonstrations. No personal
data are collected. Publications will be openly available, with preprints on
arXiv. Software is developed in public repositories under open-source
licences, and software, benchmark collections and reproducibility materials
will be archived with persistent identifiers.
