Shen runs under a variety of platforms including

 * [Clojure](#clojure)
 * [Common Language Runtime](#common-language-runtime)
 * [Common Lisp](#common-lisp)
 * [Java](#java)
 * [Javascript](#javascript)
 * [Scheme](#scheme)
 * [Ruby](#ruby)

Each platform has a different method for calling native code from Shen code.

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

## Common Language Runtime

CLR `System.Object` references are one of the fundamental data types in [ShenSharp](https://github.com/rkoeninger/ShenSharp). Object references can be boxed primitives (e.g. `int`, `decimal`, `bool`, etc.) or `null`. Pointers and unsafe code are not supported.

Primitives can be created using Shen values using the following functions:

|     CLR Type     |     Function      |
|:-----------------|:------------------|
| `null`           | `(clr.null)`      |
| `System.Boolean` | `(clr.bool X)`    |
| `System.Int32`   | `(clr.int X)`     |
| `System.Double`  | `(clr.double X)`  |
| `System.Decimal` | `(clr.decimal X)` |
| `System.String`  | `(clr.string X)`  |

`(clr.unbox)` creates a Shen value from the related CLR value for `null`, `bool`, `int`, `double`, `decimal` and `string`.

`(clr.new ClassName Args)` creates a new instance of `ClassName`. Use an empty list (`[]`) for a no-arg or default constructor.

Instance and static properties can be accessed using `(clr.get Object PropertyName)`, `(clr.set Object PropertyName Value)`, `(clr.get-static ClassName PropertyName)` and `(clr.set-static ClassName PropertyName Value)`. If a class has an indexer property (i.e. `obj[index]`), it can be accessed using `(clr.get-index Object Indicies)` and `(clr.set-index Object Indicies Value)`.

Instance and static method calls are done with `(clr.invoke Object MethodName Args)` and `(clr.invoke-static ClassName MethodName Args)`.

`NullReferenceException`s will be raised if a property or method is accessed on a null reference as usual. The Shen error message will be the typical "Object reference not set to an instance of an object".

Class names can be given aliases using `(clr.alias Alias FullName)`. `FullName` must include the full namespace. Default aliases are provided that match the typical aliases in C#: `bool`, `int`, `string`, etc.

```
(0-) (clr.alias List System.Collections.Generic.List)
[]

(1-) (let L (clr.new List<string> [])
          _ (clr.invoke L Add [(clr.string "hi")])
          X (clr.get-index L (clr.int 0))
          (clr.unbox X))
"hi"
```

## Common Lisp

Common Lisp functions live under the `lisp` namespace (`lisp.` prefix).

`(lisp.reverse [1 2 3 4 5])` in Shen/Common Lisp will apply the Common Lisp function `REVERSE` to `[1 2 3]`.

See the [Native Calls](http://www.shenlanguage.org/learn-shen/native.html) page on Shen's website for more information.

## Java

## Javascript

## Ruby

See the [Ruby<->Shen Interop](https://github.com/gregspurrier/shen-ruby#ruby-shen-interop) section in ShenRuby's README file for more information.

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