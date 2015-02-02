Shen runs under a variety of platforms including

 * [Common Lisp](#common-lisp)
 * [Clojure](#clojure)
 * [Javascript](#havascript)
 * [Java](#java)
 * [Scheme](#scheme)
 * [Ruby](#ruby)

Each platform has a different method for calling native code from Shen code.

## Common Lisp

The Common Lisp environment for Shen is case-sensitive enabled and native CL functions revert to uppercase. Hence REVERSE calls the CL function that reverses a list and `(REVERSE [1 2 3])` will return `[3 2 1]`. 

In invoking a native CL function within a Shen function it is necessary to know that, since Shen reserves symbols beginning in uppercase as variables, that simply using them in a function without any disclaimer will give rise to an error. 

```
(define my-reverse 
  X -> (REVERSE X)) 
```

gives the error 

```
error: the following variables are free in my-reverse: REVERSE. 
```

The error arises since it is often true that variables which appear to the right of the -> which do not appear to the left are the result of clerical errors (i.e. mistypings) by the programmer. To prevent this error it is necessary to signal to the compiler that the intrusion of this new 'variable' is in fact deliberate and not a mistake; this is done by the use of 'protect'. 

```
(define my-reverse 
  X -> ((protect REVERSE) X))
```

In order to load a CL file, the readtable must be reset and re-reset after loading to conform to the differences between CL and Shen wrt case sensitivity. The function load-lisp in the following program will do that; `(load-lisp "foo.lsp")` will load the CL file _foo.lsp_.

```
(define load-lisp File -> (trap-error
   (let LispReadTable (readtable upcase)
        Load ((protect LOAD) File)
        ShenReadTable (readtable preserve)
     loaded)
   (/. E (do (readtable preserve) (error (error-to-string E))))))

(define readtable
  Case -> (let String 
               (make-string "(SETF (READTABLE-CASE *READTABLE*) ~A)"
                            (cases (= Case upcase) ":UPCASE"
                                   (= Case downcase) ":DOWNCASE"
                                   (= Case preserve) ":PRESERVE"
                                   (= Case invert) ":INVERT"
                                   true (error "case ~A not recognised~%" Case)))
               ((protect EVAL) ((protect READ-FROM-STRING) String)))) 
```

Note that the CL functions loaded from a CL file in this way will revert to uppercase after load-lisp is finished. Hence a function 'foo' in the CL file wil be invoked by 'FOO' from within Shen. 

The Shen reader will read a symbol like foo:bar as foo : bar. Programmers wanting to use package names may want to keep this activity within the native Lisp code. However if you want to invoke a CL packaged function in Shen this can be done through invoking the Lisp reader by _READ-FROM-STRING_. e.g. In CLisp 

```
(12-) ((READ-FROM-STRING "LISP::CONS") u g)
 [u | g] 
```

## Scheme

**NOTE**: as of chibi-shen 0.9 the method described does not work (and will change in release 0.10), see [this comment](https://github.com/tizoc/chibi-shen/issues/1#issuecomment-72329117) for an alternative.

`($native exp ...)` will compile those expressions as-is. It can be used to reference bindings in the underlying scheme (for example `($native display)` will return a reference to the display function in Scheme) `($import scheme-name shen-name arity)` will import a binding from Scheme to Shen and store its arity. 

Example:

```
($import string-join string-join 1) 
 (string-join ["abc" "def"]) 
 => "abcdef" 
```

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