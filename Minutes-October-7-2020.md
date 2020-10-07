Participants: Christian, Maxime, Kazuhiko, Enrico, Reynald, Cyril.

  - Ok to remove https://github.com/math-comp/math-comp/wiki/Publications from the wiki? Contents supereded by https://math-comp.github.io/papers.html which is the only page that points to it afaik.

Cyril already emptied the wiki page from its contents and kept only the link to the website.
Reynald will remove the link back to the wiki.

- This PR redefines the class_of records as primitive records except for morphisms and finGroupType, and also removes the xclass idiom by following #462 (comment) by @ggonthier.

  - Summary of the problem (unconvertible coercion paths).
  - is there an attribute, rather than `Set Primitive Records` and `Unset Primitive Records`?
  - we have to check from which version of Coq this exists
  - another point was the efficiency, how is it?
  - It's supposed to subsume the `xclass` idiom.
  - Not completely obvious.
