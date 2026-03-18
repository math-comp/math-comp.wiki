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
  + [[Mathematical Components library graph|https://math-comp.github.io/htmldoc_2_3_0/libgraph.html]]
  + [[Mathematical Components library index|https://math-comp.github.io/htmldoc_2_3_0/index.html]]
  + The discussions accompanying [[issues|https://github.com/math-comp/math-comp/issues]] and [[pull requests|https://github.com/math-comp/math-comp/pulls]] are informative.
- [[Using the Search command|Search]] to discover definitions and lemmas 🔍 
- More libraries: see [[MathComp's organization on github|https://github.com/math-comp]] or [[Rcoq community|https://github.com/rocq-community]]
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
  - This meeting takes place every 2 weeks, on Wednesday 13:00, Paris Time
    + i.e., CEST = UTC+2 summer time (from the last week of March until the last week of October)
    + or CET = UTC+1 o.w.
  - ✍️ You can put to the agenda any topic of interest.
  - Next meetings: **2026-04-01**, 2026-04-15, etc.
2. [Mathcomp sharing days](https://github.com/math-comp/math-comp/wiki/MathcompSharingDays) 🥳 
  - This meeting takes place the last Wednesday of every month.
  - Next Sharing day: **2026-03-25**.

## Notes for the MathComp dev meeting organizer

Please update this page if you change the name of the meeting. You can use the `invite -> copy information` menu to get this data.

# Minutes of the regular MathComp-dev meeting 📝 

The meetings were online unless specified otherwise.
- 2026
  + [2026-03-18|https://github.com/math-comp/math-comp/wiki/Minutes-2026-03-18]
  + [[January 21 | https://github.com/math-comp/math-comp/wiki/Minutes-2026-01-21]]
  + [[January 7 | https://github.com/math-comp/math-comp/wiki/Minutes-2026-01-07]]
- 2025
  + [[December 10 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-12-10]]
  + [[November 26 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-11-26]]
  + [[November 12 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-11-12]]
  + [[October 15 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-10-15]]
  + October 1st: no meeting (ITP)
  + [[September 17 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-09-17]]
  + [[September 03 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-09-03]]
  + [[August 20 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-08-20]]
  + [[July 23 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-07-23]]
  + [[July 9 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-07-09]]
  + [[June 11 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-06-11]]
  + [[May 28 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-05-28]]
  + [[May 14 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-05-14]]
  + [[April 30 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-04-30]]
  + [[April 16 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-04-16]]
  + [[April 2 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-04-02]]
  + [[March 19 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-03-19]]
  + [[February 19 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-02-19]]
  + [[February 5 | https://github.com/math-comp/math-comp/wiki/Minutes-2025-02-05]]
  + [[January 22 | https://github.com/math-comp/mathcomp/wiki/Minutes-2025-01-22]]
- 2024
  + [[December 11 | https://github.com/math-comp/math-comp/wiki/Minutes-2024-12-11]]
  + [[November 27 | https://github.com/math-comp/math-comp/wiki/Minutes-2024-11-27]]
  + [[November 13 | https://github.com/math-comp/math-comp/wiki/Minutes-2024-11-13]]
  + [[October 2 | https://github.com/math-comp/math-comp/wiki/Minutes-2024-10-02]]
  + [[September 18 | https://github.com/math-comp/math-comp/wiki/Minutes-2024-09-18]]
  + [[September 4 | https://github.com/math-comp/math-comp/wiki/Minutes-2024-09-04]]
  + [[July 24 | https://github.com/math-comp/math-comp/wiki/Minutes-2024-07-24]]
  + [[July 10 | https://github.com/math-comp/math-comp/wiki/Minutes-2024-07-10]]
  + [[May 15 | https://github.com/math-comp/math-comp/wiki/Minutes-2024-05-15]]
  + [[April 3 | https://github.com/math-comp/math-comp/wiki/Minutes-2024-04-03]]
  + [[March 20 | https://github.com/math-comp/math-comp/wiki/Minutes-2024-03-20]]
  + [[January 24 | https://github.com/math-comp/math-comp/wiki/Minutes-January-24-2024]]
  + [[January 10 | https://github.com/math-comp/math-comp/wiki/Minutes-January-10-2024]]
- 2023
  + [[November 22 | https://github.com/math-comp/math-comp/wiki/Minutes-November-22-2023]]
  + [[November 8 | https://github.com/math-comp/math-comp/wiki/Minutes-November-08-2023]]
  + [[October | https://github.com/math-comp/math-comp/wiki/Minutes-October-10-18]]
  + [[October | https://github.com/math-comp/math-comp/wiki/Minutes-October-04-2023]]
  + [[September | https://github.com/math-comp/math-comp/wiki/Minutes-September-20-2023]]
  + [[September | https://github.com/math-comp/math-comp/wiki/Minutes-September-06-2023]]
  + [[July 12 | https://github.com/math-comp/math-comp/wiki/Minutes-July-12-2023]]
  + [[June 14 | https://github.com/math-comp/math-comp/wiki/Minutes-June-14-2023]]
  + [[May 31 | https://github.com/math-comp/math-comp/wiki/Minutes-May-31-2023]]
  + [[May 17 | https://github.com/math-comp/math-comp/wiki/Minutes-May-17-2023]]
  + May 3rd 2023--May 10th 2023 (MathComp documentation sprint)
  + [[April 19 | https://github.com/math-comp/math-comp/wiki/Minutes-April-19-2023]]
  + [[April 5 | https://github.com/math-comp/math-comp/wiki/Minutes-April-05-2023]]
  + [[March 22 | https://github.com/math-comp/math-comp/wiki/Minutes-March-22-2023]]
  + [[March 8 | https://github.com/math-comp/math-comp/wiki/Minutes-March-08-2023]]
  + [[February 22 | https://github.com/math-comp/math-comp/wiki/Minutes-February-22-2023]]
  + [[February 8 | https://github.com/math-comp/math-comp/wiki/Minutes-February-8-2023]]
  + [[January 11 | https://github.com/math-comp/math-comp/wiki/Minutes-January-11-2023]]
- 2022
  + [[December 14 | https://github.com/math-comp/math-comp/wiki/Minutes-December-14-2022]]
  + [[November 30 | https://github.com/math-comp/math-comp/wiki/Minutes-November-30-2022]]
  + [[November 16 | https://github.com/math-comp/math-comp/wiki/Minutes-November-16-2022]]
  + [[November 2 | https://github.com/math-comp/math-comp/wiki/Minutes-November-2-2022]]
  + [[October 19 | https://github.com/math-comp/math-comp/wiki/Minutes-October-19-2022]]
  + [[October 5 | https://github.com/math-comp/math-comp/wiki/Minutes-October-5-2022]]
  + [[September 7 | https://github.com/math-comp/math-comp/wiki/Minutes-September-7-2022]]
  + [[August 10 | https://github.com/math-comp/math-comp/wiki/Minutes-August-10-2022]]
  + [[July 27 | https://github.com/math-comp/math-comp/wiki/Minutes-July-27-2022]]
  + [[June 29 | https://github.com/math-comp/math-comp/wiki/Minutes-June-29-2022]]
  + [[June 15 | https://github.com/math-comp/math-comp/wiki/Minutes-June-15-2022]]
  + [[May 18 | https://github.com/math-comp/math-comp/wiki/Minutes-May-18-2022]]
  + [[May 4 | https://github.com/math-comp/math-comp/wiki/Minutes-May-05-2022]]
  + [[April 20 | https://github.com/math-comp/math-comp/wiki/Minutes-April-20-2022]]
  + [[April 6 | https://github.com/math-comp/math-comp/wiki/Minutes-April-06-2022]]
  + [[March 9 | https://github.com/math-comp/math-comp/wiki/Minutes-March-09-2022]]
  + [[February 23 | https://github.com/math-comp/math-comp/wiki/Minutes-February-23-2022]]
  + [[January 26 | https://github.com/math-comp/math-comp/wiki/Minutes-January-26-2022]]
  + [[January 12 | https://github.com/math-comp/math-comp/wiki/Minutes-January-12-2022]]
- 2021
  + [[December 1 | https://github.com/math-comp/math-comp/wiki/Minutes-December-1-2021]]
  + [[November 3 | https://github.com/math-comp/math-comp/wiki/Minutes-Novembre-03-2021]]
  + [[October 20 | https://github.com/math-comp/math-comp/wiki/Minutes-October-20-2021]]
  + [[October 6 | https://github.com/math-comp/math-comp/wiki/Minutes-October-06-2021]]
  + [[September 22 | https://github.com/math-comp/math-comp/wiki/Minutes-September-22-2021]]
  + [[August 25 | https://github.com/math-comp/math-comp/wiki/Minutes-August-25-2021]]
  + [[July 7 | https://github.com/math-comp/math-comp/wiki/Minutes-July-7-2021]]
  + [[June 16 | https://github.com/math-comp/math-comp/wiki/Minutes-June-16-2021]]
  + [[June 2 | https://github.com/math-comp/math-comp/wiki/Minutes-June-2-2021]]
  + [[May 19 | https://github.com/math-comp/math-comp/wiki/Minutes-May-19-2021]]
  + [[May 5 | https://github.com/math-comp/math-comp/wiki/Minutes-May-05-2021]]
  + [[April 21 | https://github.com/math-comp/math-comp/wiki/Minutes-April-21-2021]]
  + [[April 7 | https://github.com/math-comp/math-comp/wiki/Minutes-April-7-2021]]
  + [[March 24 | https://github.com/math-comp/math-comp/wiki/Minutes-March-24-2021]]
  + [[March 10 | https://github.com/math-comp/math-comp/wiki/Minutes-March-10-2021]]
  + [[February 24 | https://github.com/math-comp/math-comp/wiki/Minutes-February-24-2021]]
  + [[February 10 | https://github.com/math-comp/math-comp/wiki/Minutes-February-10-2021]]
  + [[January 13 | https://github.com/math-comp/math-comp/wiki/Minutes-January-13-2021]]
- 2020
  + [[December 16 | https://github.com/math-comp/math-comp/wiki/Minutes-December-16-2020]]
  + [[November 18 | https://github.com/math-comp/math-comp/wiki/Minutes-November-18-2020]]
  + [[November 4 | https://github.com/math-comp/math-comp/wiki/Minutes-November-4-2020]]
  + [[October 21 | https://github.com/math-comp/math-comp/wiki/Minutes-October-21-2020]]
  + [[October 7 | https://github.com/math-comp/math-comp/wiki/Minutes-October-7-2020]]
  + [[September 23 | https://github.com/math-comp/math-comp/wiki/Minutes-September-23-2020]]
  + [[September 9 | https://github.com/math-comp/math-comp/wiki/Minutes-September-09-2020]]
  + [[August 25 | https://github.com/math-comp/math-comp/wiki/Minutes-August-25-2020]]
  + [[June 30 | https://github.com/math-comp/math-comp/wiki/Minutes-June-30-2020]]
  + [[June 16 | https://github.com/math-comp/math-comp/wiki/Minutes-June-16-2020]]
  + [[June 2 | https://github.com/math-comp/math-comp/wiki/Minutes-June-02-2020]]
  + [[May 20 | https://github.com/math-comp/math-comp/wiki/Minutes-May-20-2020]]
  + [[May 4 |https://github.com/math-comp/math-comp/wiki/Minutes-May-4-2020]]
  + [[April 20 |https://github.com/math-comp/math-comp/wiki/Minutes-April-20-2020/]]
  + [[April 8 |https://github.com/math-comp/math-comp/wiki/Minutes-April-8-2020/]]
  + [[March 27 |https://github.com/math-comp/math-comp/wiki/Minutes-March-27-2020]]
  + [[March 12 |https://github.com/math-comp/math-comp/wiki/Minutes-March-12]]
  + [[February 28 |https://github.com/math-comp/math-comp/wiki/Minutes-February-20-2020]]
  + [[January 30 |https://github.com/math-comp/math-comp/wiki/Minutes-January-30-2020]]
  + [[January 9 |https://github.com/math-comp/math-comp/wiki/Agenda-of-the-January-9th-2020-meeting-10h00-to-10h30]]
- 2019
  + [[December 11 |https://github.com/math-comp/math-comp/wiki/Agenda-of-December-11th-2019-meeting-13:00-to-14:00]]
  + [[November 28 |https://github.com/math-comp/math-comp/wiki/Agenda-of-November-27th-2019-meeting-10:00-to-11:30]]
  + [[November 14 |https://github.com/math-comp/math-comp/wiki/Agenda-of-November-14th-2019-meeting-10:00-to-11:00]]
  + [[October 31 |https://github.com/math-comp/math-comp/wiki/Agenda-of--the-October-16th-2019-meeting-10h00-to-12h00]]
  + [[October 16 | https://github.com/math-comp/math-comp/wiki/Agenda-of--the-October-16th-2019-meeting-10h00-to-12h00]]
  + [[July 1 |Agenda-of-the-July-1st-2019-documentation-meeting-9h30-to-12h30]] (about doc)
  + [[May 22 |Agenda-of-the-May-22nd-2019-documentation-meeting-9h30-to-12h30]] (about doc)
  + [[May 21 |Agenda-of-the-May-21st-2019-meeting-9h30-to-12h30]]
  + [[April 23 |Agenda-of-the-April-23rd-2019-meeting-9h30-to-12h30]]
  + [[March 22 |Agenda-of-the-March-22nd-2019-IRL-meeting-9h30-to-17h]] (offline, Paris)
  + [[February 28 |Agenda-of-the-February-28th-2019-IRL-meeting-9h30-to-17h]] (offline, Sophia Antipolis)
- 2018
  + [[December 10 |Agenda-of-the-December-10th-2018-meeting-9h30-to-12h30]]
  + [[October 25 |Agenda-of-the-October-25th-2018-meeting,-14h-to--18h]]
- 2017
  + [[November 21-22 Agenda|November 2017]], [[Minutes|Minutes-2017-11-21-and-22]] (offline, Sophia Antipolis) 
