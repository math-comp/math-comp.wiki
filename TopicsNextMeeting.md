# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topics.

- revive https://github.com/math-comp/math-comp/pull/709
- the status of the CI failures for multinomials and coqeal (eg. [#781](https://github.com/math-comp/math-comp/pull/781)) (CD)
- fixing a release date? (CD)
- I (Kazuhiko) am porting apery to MathComp dev (see [math-comp/apery#3](https://github.com/math-comp/apery/pull/3) and [math-comp/apery#4](https://github.com/math-comp/apery/pull/4)) and have observed several performance issues with `rat`. For example, `rewrite addr0` and `congr (_ * _)%R` can be significantly slower than before, and it seems that there is [an exponential slowdown with `Eval hnf in n%:Q`](https://github.com/math-comp/math-comp/issues/807). I guess that interlocking `rat` operators made computation (unification, conversion, and normalization) slower. Is there anything we can do on the MathComp side?
- If it is a proper subject for this meeting (I've been invited by Cyril to join), I (Florent Hivert) would like to integrate my development (Coq-Combi see https://github.com/hivert/Coq-Combi) as a side project of Math/Comp. 