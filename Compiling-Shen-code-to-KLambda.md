To compile Shen code to KLambda code the following function can be used:

```
(define shen-to-kl
  Code -> (shen.elim-def (shen.walk (function macroexpand) Code)))
```

**Note:**

* As of Shen 16 this works, but may not be the case in other versions.
* `shen.elim-def` is side-effectful if `Code` is a `define` expression, and the result of `(ps <Name>)` (where `<Name>`) is the name of the function will be overwritten with the resulting code (but the definition of the function itself will not).

Example:

```
Shen 2010, copyright (C) 2010 Mark Tarver
released under the Shen license
www.shenlanguage.org, version 16
running under Scheme, implementation: chibi-scheme
port 0.9 ported by Bruno Deferrari


(0-) (define shen-to-kl
  Code -> (shen.elim-def (shen.walk (function macroexpand) Code)))
shen-to-kl

(1-) (ps shen-to-kl)
[defun shen-to-kl [V530] [shen.elim-def [shen.walk [lambda V529 [macroexpand V529]] V530]]]

(2-) (shen-to-kl [define shen-to-kl Code -> [shen.elim-def [shen.walk [function macroexpand] Code]]])
[defun shen-to-kl [V532] [shen.elim-def [shen.walk [lambda V531 [macroexpand V531]] V532]]]

(3-) (ps shen-to-kl)
[defun shen-to-kl [V532] [shen.elim-def [shen.walk [lambda V531 [macroexpand V531]] V532]]]

(4-) 
```