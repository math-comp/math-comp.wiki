# Mathematical Components, an Introduction

### Date and Location
27 August - Nancy

Satellite workshop of [ITP 2016](https://itp2016.inria.fr/)

### Program
 1. *Tactic language and Boolean predicates*

    The first lecture introduces the proof language Ssreflect and the small scale reflection formalization technique.  The mathematical Components library departs from the most standard way of formalizing concepts in Coq by representing decidable predicates with their decision procedure.  In conjunction with a concise and robust proof language of proof commands, this formalization style has scaled up to large proofs like the one of the Odd Order Theorem.

 2. *Finite types and finite graphs*

    The second lecture introduces the basic notion of finite type and its application in the finite graphs library. This initial part of the Mathematical Components library has a low entrance barrier but can be already used to model many concrete problems expressed in terms of relations and their transitive closure.

 3. *Big operators and their generic theory*

    The third lecture introduces iterated operations, a notational devices that comes with a generic theory.  "Big" operators are the first example of an algebraic theory: whenever an operation validates an interface, e.g. the Monoid laws, the Mathematical Components library provides notations for its iterated form and a comprehensive palette of lemmas to manipulate them. 

 4. *The matrix library*

    The last lecture introduces the matrix library.  Matrices are built using most of the concepts presented in the previous lectures and constitute the base of the linear algebra library.  Matrices and their compact notations also provide a convenient device to model algorithms on graphs.

### Requirements
All teaching sessions are followed by or interleaved with exercise sessions.  Participants are required to bring a laptop with a recent browser installed.  In particular try out the [test page](http://www-sop.inria.fr/teams/marelle/math-comp-tut-16/test.html).