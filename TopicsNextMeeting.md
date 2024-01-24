# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

[[Instructions to join the meeting|https://github.com/math-comp/math-comp/wiki/Help-Visio-Inria]]

### 2013-01-24 meeting:

- *Chair*:  Cyril Cohen (leading the meeting, to be decided at each meeting for the next one, should send the reminder / cancel if no topics)
- *Secretary*: ? (taking notes, can be decided at the beginning of the meeting)

### Topics queue:

* follow-up from the previous meeting:
  - Inria application that would include the topic of putting together "mathcomp extra files" and
    about general maintenance of MathComp

* About the teams: https://github.com/orgs/math-comp/teams
  - we maybe need a team for release managers (whose need write access to the website and to the docker repo)
    + a team for the website might become useful if we are to put more docs online
  - the "reporter" team is not active (some roles maybe need to be updated)

* https://github.com/math-comp/math-comp/issues/311

* dropping support for Coq 8.16 and 8.17? https://github.com/math-comp/math-comp/pull/1162

* PR triaging

* FYI : we stumbled on a universe issue while porting validsdp to MC2 with Erik, still investigating the details but it involves subType that used to be completely "flat" (no mixin, nor even a class) in MC1, could also be due to paramcoq in CoqEAL, maybe not handling universes correctly
https://github.com/validsdp/validsdp/commits/mc2/
