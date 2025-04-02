# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

[[Instructions to join the meeting|https://github.com/math-comp/math-comp/wiki/Help-Visio-Inria]]

### 2025-04-02 meeting:

- *Chair*: Cyril Cohen (leading the meeting, to be decided at each meeting for the next one, should send the reminder / cancel if no topics)
- *Secretary*: Alessandro (taking notes, can be decided at the beginning of the meeting)

### Topics queue:

- anticipating on docstring features: 
  + what do we want to put docstrings on?
  + what should be their shape?
  + possible experimentation: LLM-generate them

  Cyril: automated generations of docstrings looks OK, what's a good approach to add docs?
  - docstrings in code
  - generated documentation
  - catching up with missing docs

  Reynald: books are needed

  Florent: examples from SAGE: connection of docstrings to indexes is important, see e.g. https://doc.sagemath.org/html/en/reference/categories/sage/categories/examples/monoids.html#sage.categories.examples.monoids.FreeMonoid

  Reynald: about tags: one could use the AMS classification for tagging

  Cyril: about tags: e.g. link bibtex entry to formulate a proof, perhaps propose a CEP, Cyril will draft

- naming for  Swap the order of the axioms for multiplicative #1296 

  result: rebase/review/merge asap

  name: monoid_morphism, then additive -> nmod_morphism

- import all_ssreflect spends all its time importing order. Is there a possibility to have a light version ?

  To be discussed further : split order from another library / split order and ssralg in smaller files / change the name of the core library (ssreflect is a good name).

- discuss the review and merging process in order to satisfy the following constraints:
  + make sure no PR gets unreviewed for more than a few weeks (at worst)
  + make sure no PR gets merged without necessary reviews, in particular: decide what kind of PR can actually be merged straightforwardly and which one cannot (e.g. only proof simplifications may be?)

  Should we enforce monthly PR triaging during meetings?
  -> yes we should!

  Mimicking Rocq, we made a new topi on zulip for emergency PR reviews, so that when we need a PR to be merged fast someone can propose a review. We called it 911, please pin it.
https://rocq-prover.zulipchat.com/#narrow/channel/283123-math-comp-private/topic/911/with/509649022

- PR #1380 breaks backward compat but passes CI, we should fix a policy.

  put deprecation warning and merge