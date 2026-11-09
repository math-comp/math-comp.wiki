# Topics for the next meeting

<img width="270" height="216" alt="rocqy-chocolat" src="https://github.com/user-attachments/assets/cec36ce0-afb4-42f1-ab06-530176238426" />

## Time:

- France CEST(UTC + 2) 09:30
- Japan JST 16:30 (when summer time in France)

## How to join

https://rendez-vous.renater.fr/zw4q6-f243e-tsmlq

(if the meeting has not started yet, please wait a few minutes)

## 2026-11-?? meeting

- *Chair*: leading the meeting, to be decided at each meeting for the next one, should send the reminder or cancel if no topics
  + by default: Cyril
- *Secretary*: taking notes, alternative secretary can be decided at the beginning of the meeting
  + by default: Reynald

# Topics

The topics of the next MathComp meeting are taken from this list. Please append your topic:

- pick a secretary
- list our needs and limits w.r.t. AI (in particular to help with future PRs)
  + cont'd from last meeting
- Quick account on how is going the PR adapting MathComp to univ poly ?
- [#1648](https://github.com/math-comp/math-comp/pull/1648) (Adapt to Rocq [#22548](https://github.com/rocq-prover/rocq/pull/22548) )
- Robot-rocq as a library of scalar product that has been useful for robotics, differential equations, statistics, and verification of security protocols. It would make sense to have it in MathComp. How?
- semiRingType depending on Monoid (requirement for bridge with floating points in Flocq)
- transitive order type below a preorder (requirement for bridge with floating points in Flocq)
- [Bits](https://github.com/rocq-community/bits) and [Apery](https://github.com/rocq-community/apery) still depend on Algebra Tactics, but they shouldn't. Who will do the porting?
- Analysis: rework/replace `PseudoMetric` with an actual pseudometric?
- PR triage
  + [#1605](https://github.com/math-comp/math-comp/pull/1605) Short but might be important, could we write what's the status on this ?
  + [#1627](https://github.com/math-comp/math-comp/pull/1627)
    * provided Florent attends
  + [#1647](https://github.com/math-comp/math-comp/pull/1647)
  + [#1623](https://github.com/math-comp/math-comp/pull/1623) and [#1616](https://github.com/math-comp/math-comp/pull/1616)
  + "That's enough! The end is near." ^_^ [#1656](https://github.com/math-comp/math-comp/pull/1656) (start port of `near` to MathComp)
    * real-closed PR: [#93](https://github.com/math-comp/real-closed/pull/93)
    * related MathComp issue: [#1655](https://github.com/math-comp/math-comp/issues/1655)
  + [#1654](https://github.com/math-comp/math-comp/pull/1654) (quotient of left modules)
    * This is a first step towards merging [Tensor spaces](https://github.com/math-comp/analysis/pull/1970)
  + [#1657](https://github.com/math-comp/math-comp/pull/1657) (using preorder for intervals)
  + [#2094](https://github.com/math-comp/analysis/pull/2094) (`open_nbhs`)
  + [#1720](https://github.com/math-comp/analysis/pull/1720) (Mertens theorems)
    * related to [#2163](https://github.com/math-comp/analysis/pull/2163) (`number_theory` subdir)
  + [#2086](https://github.com/math-comp/analysis/pull/2086) (Rintegral_gt0)
  + creation of an `algebra_classical` file in `classical` in mathcomp-analysis
    * to include lemmas such as [these][https://github.com/mkerjean/analysis/blob/9a5c52b71659f859ee890beb8f63e853757ed51e/theories/functional_analysis/hahn_banach_theorem.v#L497]
- bullet, indentation, controlling number of resulting goals... (again)
- rewrite syntax for goal selection? (rewrite only main goal, all but main goal,...)
- change the link for the visio (renater's service being discontinued next December)
- MathComp sharing day on Nov. 30th?
- pick a chair for next meeting

~~- any sensible way to introduce a disjoint union "operator"? (Re: https://github.com/math-comp/analysis/issues/1914)~~


