# SSReflect tactical gotchas

### Boolean reflexion

- proving a

  ```reflect A B```

  lemma

  ```
  apply: (iffP idP).
  ```

- This works with more complicated reflexion lemmas than ``idP`` , for example:

  ```
  reflect (forall x, x \in E -> ...) [forall (x | x \in E), ...]
  ```

  is proved using:

  ```
  apply (iffP forall_inP)
  ```

- proving the equality of two booleans by double implications:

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
