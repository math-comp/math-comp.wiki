To join: https://rendez-vous.renater.fr/mathcomp (if the meeting is not created yet, please wait a few minutes)

# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

* what about the MathComp book regarding MC2?

* performance issue, I (Pierre) did some profiling:
  * most of HB time (probably more than 1/4 of total compil time) is spent in Elpi Accumulate to reload the DB containing the hierarchy at each command
  * remaining HB time (i.e., time spent actually computing) is decomposed as follow in a 42:26 compilation (mm:ss, using make -j1):
    * all HB: 11:08
    * all HB.structure: 06:43
    * all HB.instance: 02:44
    * all HB.factory: 00:33
    * all HB.builders: 00:24
    * all HB.mixin: 00:21
    * all HB.pack: 00:19
    * all HB.end: 00:02
    * all HB.(re)export: 00:02
