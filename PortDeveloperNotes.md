# Startup

## Load Order

KLambda files should be loaded in the following order:

 * toplevel.kl
 * core.kl
 * sys.kl
 * dict.kl (since Kernel version 21)
 * sequent.kl
 * yacc.kl
 * reader.kl
 * prolog.kl
 * track.kl
 * load.kl
 * writer.kl
 * macros.kl
 * declarations.kl
 * t-star.kl
 * types.kl

## Entry Point

The entry point to the Shen REPL is the `shen.shen` function in Shen 9.0 and later, and `shen-shen` in Shen versions up to 8.0.

## Handling multibyte encoded I/O

**TODO**

# Port implementation performance recommendations

## Amount of time system functions are called

For a rough estimate of what one can override to get better performance, here is a list of system functions ordered by the amount of times they are called when running the test suite in Shen 20:

https://gist.github.com/otabat/0ffb06fb7517fcd11906086fcc511bee

## Dynamic function applications

**TODO:** explain what kind of dynamic functions applications have to be supported by ports, and which ones are unnecessary.

## Currying and partial applications

**TODO:** explain how to handle currying and partial applications, and how it can be done statically, with no need for runtime support.

## Equality checks

Shen's equality check function `=` is very general can compare any two values. Because of this, it has to do more work than necessary in most situations. Many platforms offer specialized equality check functions that perform better.

When the type of both values being compared is known, the compiler can replace the call to `=` with a more specialized one. When the type of one of the values is known, and it is of a type for which a reference check will be enough (examples of such cases in some platforms: empty lists, small numbers, fail object, and symbols), then a reference equality check can be used.

## Peephole optimizations

### Dictionaries

ShenOS 20 introduced the dictionary datatype to the kernel. A default implementation in pure Shen is provided, but ports can make it perform better in two ways, depending on what the underlying platform makes available.

Making dictionaries perform better will not only make uses of dictionaries faster, but the compiler itself, because the ShenOS kernel uses them internally for various features.

#### Option 1: Overriding `hash` with a native implementation that performs better

The `hash` function provided by Shen is very slow compared to native hash functions on the underlying platform. Ports that are able to do so should override it and use a native version because it is going to have a big impact on the performance of dictionaries. It is an easy way to get a performance bump without the need to provide the other dictionary functions.

The type of `hash` is `A --> number --> number`. The first argument is the object being hashed, the second argument is an upper bound and the resulting integer has to be a number between 0 and that upper bound.

#### Option 2: Overriding the various dictionary functions

Ports that don't have access to a native hash function have no choice but to override the dictionary functions and replace them with native ones:

- `(shen.dict Size)`: constructor. Size is a positive integer greater than zero. It is a hint for how big the backing storage should be, and can be safely ignored if the underlying platform has no use for it.
- `(shen.dict? Dict)`: predicate. Should return true if the argument represents a dictionary, false otherwise.
- `(shen.dict-count Dict)`: given a dictionary, return the amount of items in it.
- `(shen.dict-> Dict Key Value)`: setter, sets the binding of `Key` in `Dict` to be `Value`.
- `(shen.<-dict Dict Key)`: getter, retrieves the value bound ot `Key` in `Dict`.
- `(shen.dict-rm Dict Key)`: deleter, removes the binding of `Key` in `Dict`, if any.
- `(shen.dict-fold F Dict Acc)`: walks the dictionary calling `(F Key Value Acc)` for each item in it. The result of each call is the new value of `Acc`, once no more items are left, the final value of `Acc` is returned.
- `(shen.dict-keys Dict)` : given a dictionary, returns  a list containing all keys container in it.
- `(shen.dict-values Dict)`: given a dictionary, returns  a list containing all values container in it.

If dicts native to the platform are provided, the list of functions to be overriden is: `shen.dict`, `shen.dict?`, `shen.dict-count`, `shen.dict->`, `shen.dict-rm`,`shen.dict-fold`.

The rest are optional. By default `shen.dict-keys` and `shen.dict-values` are implemented on top of `shen.dict-fold`. 

### File I/O

Some I/O functions implemented in Shen that are good candidates to override with native versions:

- `(read-file-as-bytelist Filename)`
- `(read-file-as-string Filename)`

The implementations in Shen read the file bytes one by one using `read-byte`, but most platforms probably have the possibility of reading the whole file in big chunks.

### Exception-less `*/or` functions

**NOTE: This section is obsolete since Shen 21, all the `/or` functions were removed**

**TODO:** give examples on how to optimise the cases of `(trap-error <exp> (/. E <default>))` that show up in the kernel

ShenOS 20 adds some new functions with names ending in `/or`. These functions are variants of their regular versions that raise an error when they fail. The `/or` versions instead, take an extra parameter (a frozen expression), and thaw it to get the result instead of raising an error.

In platforms whith expensive exception handling, these exception-less variants will be faster, but some have to be implemented natively to become faster because by default they are implemented on top of their exception-raising counterparts.

- `get/or`: doesn't need to be implemented natively, and `get` is implemented on top of it.
- `value/or`: implemented on top of `value`, needs to be implemented natively to be fast.
- `<-address/or`: implemented on top of `<-address`, needs to be implemented natively to be fast.
- `<-vector/or`: doesn't need to be implemented natively.

These functions are used internally by the kernel, on platforms with expensive exception handling, providing faster versions of these functions will improve the performance of other parts of the system.
