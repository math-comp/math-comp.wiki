# The MathComp github organization

The aim of the organization is to foster projects that are related to or built on the Mathematical Components (MathComp) libraries. 

This wiki aims at providing information about
- how to use the MathComp libraries,
- about the organization of the development, and
- for contributing to the MathComp project.

Feel free to contribute! If you experience problems with writing, please contact 
<a href="mailto:assia.mahboubi@inria.fr,enrico.tassi@inria.fr,cyril.cohen@inria.fr">the admins</a>.

# Getting started 🚀 

- [[Homepage|https://math-comp.github.io/]] 🌏 
- [[Documentation, Tutorials, teaching material|https://math-comp.github.io/documentation.html]] 📚 
- [[Installation using OPAM|https://math-comp.github.io/installation.html]] 📦 
- [[MathComp on nix|https://github.com/math-comp/math-comp/wiki/Using-nix]] 📦 
- [[Subscribe to the SSReflect mailing list|https://sympa.inria.fr/sympa/subscribe/ssreflect]] ([[archives|https://sympa.inria.fr/sympa/arc/ssreflect]]) 📫 

# Using the libraries 🏛️ 

- Main library:
  + [[SSReflect manual in HTML|https://coq.inria.fr/refman/proof-engine/ssreflect-proof-language.html]]
    * original version: [[SSReflect manual Version 17 in pdf|https://inria.hal.science/inria-00258384v17/file/main.pdf]] (a bit old but still mostly accurate and compact presentation)
  + [[Mathematical Components library graph|https://math-comp.github.io/htmldoc_2_5_0/libgraph.html]]
  + [[Mathematical Components library index|https://math-comp.github.io/htmldoc_2_5_0/index.html]]
  + The discussions accompanying [[issues|https://github.com/math-comp/math-comp/issues]] and [[pull requests|https://github.com/math-comp/math-comp/pulls]] are informative.
- [[Using the Search command|Search]] to discover definitions and lemmas 🔍 
- More libraries: see [[MathComp's organization on github|https://github.com/math-comp]] or [[Rocq community|https://github.com/rocq-community]]
- Applications: see the many [[papers|https://math-comp.github.io/papers.html]]
- For libraries predating MathComp 2 (2023): [[Porting Coq scripts to MathComp 2|https://github.com/math-comp/math-comp/blob/master/etc/porting_to_mathcomp2/porting.pdf]]

# Contributing 🧑‍🤝‍🧑 

- [[Guide to write code for MathComp|https://github.com/math-comp/math-comp/blob/master/CONTRIBUTING.md]] (naming conventions, good practices, etc.) 
- [[FAQ|FAQ]]
- [[Guide to create and reviewing pull requests|https://github.com/math-comp/math-comp/wiki/Checklist-for-creating-and-review-PRs]]
  + When a pull request removes or renames existing definitions and theorems, you need to configure automatic checking so that depending developments are adapted to the change. [[This page|How-to-add-overlays-for-PRs]] describes how to use a different branch of depending developments in tests (automatic checking via CI).
- [[Guide to document MathComp scripts|How-to-document]]
- For release managers: [[howto release guide|Howto-Release]].

# Meetings 📆 

There are two regular meetings that are open to everybody:
1. [[the MathComp-dev meeting|https://github.com/math-comp/math-comp/wiki/TopicsNextMeeting]] 🛠️ 
  - This meeting takes place every 2 weeks, on Monday 14:00, Paris Time
    + i.e., CET = UTC+1 time (from the last week of October until the last week of March)
    + or CEST = UTC+2 o.w.
  - ✍️ You can put to the agenda any topic of interest.
  - Next meetings: 2026-12-07
2. [Mathcomp sharing days](https://github.com/math-comp/math-comp/wiki/MathcompSharingDays) 🥳 
  - This meeting takes place the last Wednesday of every month.
  - Next Sharing days: TBD

## Notes for the MathComp dev meeting organizer

Please update this page if you change the name of the meeting. You can use the `invite -> copy information` menu to get this data.

# Minutes of the regular MathComp-dev meeting 📝 

The meetings were online unless specified otherwise.
- 2026
  + [[2026-12-07|https://github.com/math-comp/math-comp/wiki/Minutes%E2%80%902026%E2%80%9012%E2%80%9007]]
  + [[2026-11-23|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9011%E2%80%9023]]
  + [[2026-11-10|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9011%E2%80%9010]]
  + [[2026-10-23|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9010%E2%80%9023]]
  + [[2026-10-16|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9010%E2%80%9016]]
  + [[2026-10-02|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9010%E2%80%9002]]
  + [[2026-09-18|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9009%E2%80%9018]]
  + [[2026-07-22|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9007%E2%80%9022]]
  + [[2026-06-10|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9006%E2%80%9010]]
  + [[2026-05-27|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9005%E2%80%9027]]
  + [[2026-05-13|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9005%E2%80%9013]]
  + [[2026-04-29|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9004%E2%80%9029]]
  + [[2026-04-15|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9004%E2%80%9015]]
  + [[2026-04-01|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9004%E2%80%9001]]
  + [[2026-03-18|https://github.com/math-comp/math-comp/wiki/Minutes-2026%E2%80%9003%E2%80%9018]]
  + [[2026-01-21|https://github.com/math-comp/math-comp/wiki/Minutes-2026-01-21]]
  + [[2026-01-07|https://github.com/math-comp/math-comp/wiki/Minutes-2026-01-07]]
- 2025
  + [[2025-12-10|https://github.com/math-comp/math-comp/wiki/Minutes-2025-12-10]]
  + [[2025-11-26|https://github.com/math-comp/math-comp/wiki/Minutes-2025-11-26]]
  + [[2025-11-12|https://github.com/math-comp/math-comp/wiki/Minutes-2025-11-12]]
  + [[2025-10-15|https://github.com/math-comp/math-comp/wiki/Minutes-2025-10-15]]
  + [[2025-09-17|https://github.com/math-comp/math-comp/wiki/Minutes-2025-09-17]]
  + [[2025-09-03|https://github.com/math-comp/math-comp/wiki/Minutes-2025-09-03]]
  + [[2025-08-20|https://github.com/math-comp/math-comp/wiki/Minutes-2025-08-20]]
  + [[2025-07-23|https://github.com/math-comp/math-comp/wiki/Minutes-2025-07-23]]
  + [[2025-07-09|https://github.com/math-comp/math-comp/wiki/Minutes-2025-07-09]]
  + [[2025-06-11|https://github.com/math-comp/math-comp/wiki/Minutes-2025-06-11]]
  + [[2025-05-28|https://github.com/math-comp/math-comp/wiki/Minutes-2025-05-28]]
  + [[2025-05-14|https://github.com/math-comp/math-comp/wiki/Minutes-2025-05-14]]
  + [[2025-04-30|https://github.com/math-comp/math-comp/wiki/Minutes-2025-04-30]]
  + [[2025-04-16|https://github.com/math-comp/math-comp/wiki/Minutes-2025-04-16]]
  + [[2025-04-02|https://github.com/math-comp/math-comp/wiki/Minutes-2025-04-02]]
  + [[2025-03-19|https://github.com/math-comp/math-comp/wiki/Minutes-2025-03-19]]
  + [[2025-02-19|https://github.com/math-comp/math-comp/wiki/Minutes-2025-02-19]]
  + [[2025-02-05|https://github.com/math-comp/math-comp/wiki/Minutes-2025-02-05]]
  + [[2025-01-22|https://github.com/math-comp/math-comp/wiki/Minutes-2025-01-22]]
- [[Older minutes|https://github.com/math-comp/math-comp/wiki/Archives-of-minutes]]
