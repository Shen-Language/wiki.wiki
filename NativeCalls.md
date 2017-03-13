Shen runs under a variety of platforms including

 * [Common Lisp](#common-lisp)
 * [Clojure](#clojure)
 * [Javascript](#javascript)
 * [Java](#java)
 * [Scheme](#scheme)
 * [Ruby](#ruby)

Each platform has a different method for calling native code from Shen code.

## Common Lisp

Common Lisp functions live under the `lisp` namespace (`lisp.` prefix).

`(lisp.reverse [1 2 3 4 5])` in Shen/Common Lisp will apply the Common Lisp function `REVERSE` to `[1 2 3]`.

See the [Native Calls](http://www.shenlanguage.org/learn-shen/native.html) page on Shen's website for more information.

## Scheme

Scheme functions live under the `scm` namespace (`scm.` prefix). For example: `(scm.write [1 2 3 4])` invokes Scheme's `write` function with a list as an argument.

To send literal, unprocessed code to the underlying interpreter the `scm.` form can be used:

```
(0-) (scm. "(scm.+ 1 2 3 4)")
10

(1-) (scm. "(scm.define (func-name x) (scm.display x) (scm.newline))")
#<undef>

(2-) (func-name "test")
test
#<undef>

```

To import Scheme functions use `scm.import-from-module`, example:

```
(6-) (scm.import-from-module [srfi 27] [[scm.random-integer random-integer] [scm.random-real random-real]])
[[scm.random-integer random-integer] [scm.random-real random-real]]

(7-) (scm.random-integer 1000)
927

(8-) (scm.random-real)
0.155211571676289
```

See the [Native Calls section in chibi-shen's Readme](https://github.com/tizoc/chibi-shen#native-calls) for more information.

## Java

## Ruby

See the [Ruby<->Shen Interop](https://github.com/gregspurrier/shen-ruby#ruby-shen-interop) section in ShenRuby's README file for more information.

## Javascript

## Clojure

Shen FFI can be used for (basic) interaction with Clojure from Shen:

```
(load "ffi.shen")
(ffi clj (@p shen->clj send-clj) (@p clj->shen receive-clj))

; Clojure map entries as Shen lists
(call-ffi clj *clojure-version*)
[[:major | 1] [:minor | 4] [:incremental | 0] [:qualifier | nil]]

; Calling Java
(call-ffi clj (System/currentTimeMillis))
1336093159995
```