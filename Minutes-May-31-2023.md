## what about the MathComp book regarding MC2?

- only the last chapter is concerned (Chapter 8)
  + the book introduces packed classes with less details at first
  + this needs input from Assia (Enrico to ping)
  + for the time being, only add a note to say that some parts are not up-to-date
  + maybe not throw away the details about mixins, packed classes, and phantoms
    * yet, reverse coercions should replace phantoms

## performance issue, I (Pierre) did some profiling:

- most of HB time (probably more than 1/4 of total compil time) is spent in Elpi Accumulate to reload the DB containing the hierarchy at each command
- remaining HB time (i.e., time spent actually computing) is decomposed as follow in a 42:26 compilation (mm:ss, using make -j1):
  + all HB: 11:08
  + all HB.structure: 06:43
  + all HB.instance: 02:44
  + all HB.factory: 00:33
  + all HB.builders: 00:24
  + all HB.mixin: 00:21
  + all HB.pack: 00:19
  + all HB.end: 00:02
  + all HB.(re)export: 00:02

- some work done by Pierre and Cyril last week
- 1/4 is about the total compilation time of MathComp
  + this is not a precise figure
- Enrico: every instances cause a bit of re-compilation
- the run-time Elpi is not the culprit
  + .vo stores the result of Elpi compilation
  + Enrico: check whether the linking takes time (it's naive, not incremental)
- Cyril: HB.structure creates eta-expanded instances
  + TODO: we may try to desactivate this code to see if this solves problems
- Enrico: has observed that an instance of HB.pack takes a lot of memory
- Enrico: rules are not added in any particular order, maybe linking can be performed at the end only
- Cyril: joins may also potentially take time in HB.structure,
  we could replace canonical structures by type classes,
  to remove the quadratic number of joins
  (this is not maybe what we see right now because the linker takes all the time)
