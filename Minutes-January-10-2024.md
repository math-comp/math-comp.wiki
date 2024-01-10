* attending: Reynald Affeldt, Cyril Cohen, Georges Gonthier, Pierre Roux
* performance
** HB should simplify the instances it automatically adds (for instance semiring when manually declaring a commutative ring)
** we could also firther simplify HB by separing Type and Prop fields
** also possible improvement: don't box mixins with a single field (maybe not the most urgent optim)
* release
** needed "urgently" due to last release not compiling with 8.19
** would be nice for release managers to turn (Reynald and Pierre did the last four releases last year)
** Pierre volunteer to coRM with a new volunteer
** more midterm: would be nice to automate release process
* ring coercions (c.f. discussion in https://github.com/math-comp/math-comp/pull/1051#issuecomment-1877159942 )
** hook in the pretyper that could call elpi code
** find coercions
** call trocq
** Pierre will try to implement the hook
** question about what to read about trocq?
** wouldn't the already existing coercion hook be enough? no, it's too deep in the pretyper
* HB PRs:
** https://github.com/math-comp/hierarchy-builder/pull/195 ?
old, test if bug (test case in the PR) still applies, if yes rebase, if no close
* PR triaging:
** https://github.com/math-comp/math-comp/pull/1123
*** nothing happened, merging
*** extra space in "semi rings"
* primitive projection issue with HB 1.6 and infotheo
** wanted to do a git bisect between HB 1.5 and 1.6 but gave up due to many things to recompile every time
-> still applies
* HB is slow in combination with Equation in infotheo, cf https://github.com/affeldt-aist/monae/pull/122
** carrier bug should be solved by https://github.com/math-comp/hierarchy-builder/pull/195
** constraint bug?
*** could be related to the use of equations:
test by inputing the term produced by equation by hand (rather than letting equation's OCaml code do it, maybe with a bug related to primitive projections?)
* followup on finmap
** missing things: product, containers
** solution for ~~ P && Q, then ~~ P will likely be finite only because base type is finite so trying to prove Q finite rather
** questions about too many reverse coercions, nat_of_bool shouldn't be a reversible coercion
*** all agree, Pierre should look
** question about HB: does it automatically construct things that don't need more mixins?
*** we have "empty" factories for that but they need to be manually called
** implement card and co on finset and use coercion from finpred to finset
*** now feasible since the removal of the UIC condition on coercion enable a coercion from seq to pred
