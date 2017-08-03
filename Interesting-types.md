# Contents

- [The `unit` type](#the-unit-type)
- [An `any` type](#an-any-type)
- [Negative types](#negative-types)

# The `unit` type

**TODO**:
- explain what `unit` is and isn't, and that it has no special meaning to the type checker
- add a few examples (like `read-from-string` and how the type of the resulting list values can be recovered)

# An `any` type

To define a type that can be inhabited by values of any other type, the following code can be used.

```
(datatype any
  X : Type;
  ________________
  X : (mode any -);)
```

This means "if X can be proven to be of any type, then it it can also be assumed that it is of type `any`"

```
(2+) a : any
a : any

(3+) 1 : any
1 : any

(4+) (* 1 2)
2 : number

(5+) (* 1 a)
type error


(6+) (* 1 a) : any
type error
```

## Other definitions of `any` that don't work

### Incorrect definition #1

```
(datatype any
  ________________
  X : (mode any -);)
```

This one doesn't work because it introduces a hole by letting the typechecker prove that anything is `any`:

```
(2+) (* 7 a) : any
~s is not a number: a
```

That message is a runtime error, it doesn't come from the type checker. The reason this happens is that this definition specifies that anything can be proven to be of type `any`, while the original intention is that "anything that has a type, can also be considered to be of type `any`".

### Incorrect definition #2

```
(datatype any
  X : Type;
  ________________
  X : any;)
```

This one will not work, because when trying to prove an expression that shouldn't typecheck the typechecker will enter into an infinite loop:

```
(2+) (* 1 a)
maximum inferences exceeded~%
```

**TODO** complete

# Negative types

**TODO** explain

```
(datatype not
   X : A; !; fail!;
   _____________________
   X : (mode (not A) -);   
   
   _____________________
   X : (mode (not A) -);)
```

Examples:

```
(18+) f : (not number)
f : (not number)

(19+) f : (not string)
f : (not string)

(20+) [4 r] : (list (not string))
[4 r] : (list (not string))  
```