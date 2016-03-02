# SSReflect tactical gotchas

### Boolean reflexion

- proving a

  ```reflect A B```

  lemma

  ```
  apply (ifP idP).
  ```

- This works with more complicated reflexion lemmas, for example:

  ```
  reflect (forall s1, s1 \in P1 -> ...) [forall (x | x \in E), ...]
  ```

  is proved using:

  ```
  apply (iffP forall_inP)
  ```

- proving the equality of two booleans:

  ```
  apply/idP/idP.
  ```

### congr in hypothesis:

- My goal is of the form

  ```
  a = b -> P
  ```

  I'd like to transform it as

  ```
  f a = f b -> P
  ```

  This is achieved by

  ```
  move/(congr1 f).
  ```
