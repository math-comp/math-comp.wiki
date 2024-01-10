# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

[[Instructions to join the meeting|https://github.com/math-comp/math-comp/wiki/Help-Visio-Inria]]

### 2013-01-10 meeting:

- *Chair*:  Cyril Cohen (leading the meeting, to be decided at each meeting for the next one, should send the reminder / cancel if no topics)
- *Secretary*: ? (taking notes, can be decided at the beginning of the meeting)

### Topics queue:

* follow-up on performance issue already discussed in a previous meeting https://github.com/math-comp/math-comp/wiki/Minutes-November-08-2023#scope-issues-with-constant-literals-in-ssrint which pointed at issue [#1088](https://github.com/math-comp/math-comp/issues/1088)
  * sub instances automatically built by HB (for instance semiring when building a commutative ring) seem to contain a trace of the originally instanciated instance, this should probably be simplified by HB

* Coq 8.19+rc1 will be out soon, last releases (2.1 and 1.18) are not compatible with it (master is), so a release (at least a 2.2 but likely also a 1.19) will be in order, need release manager(s)

* ring coercions (making `_%:R` a coercion): https://github.com/math-comp/math-comp/pull/1051#issuecomment-1877159942  
  offer to add directionality hints to Coq

* follow-up from the previous meeting:
  - Inria application that would include the topic of putting together "mathcomp extra files" and
    about general maintenance of MathComp

* HB PRs:
  * https://github.com/math-comp/hierarchy-builder/pull/195 ?

* PR triaging:
  * https://github.com/math-comp/math-comp/pull/1123

* HB is slow in combination with Equation in infotheo, cf https://github.com/affeldt-aist/monae/pull/122