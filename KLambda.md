### absvector?

**Type:** A --> boolean

**Description:** recognises native vectors

**Required:** returns true for a native vector and an unspecified boolean for other types.

**Optional:** In some platforms, strings are coded as native vectors (e.g. CL) and **absvector?** may return true for strings.

### address->

**Type:** none

**Description:** Given a native vector A, a positive integer _i_ and a value V places V in the A[_i_]th position.

**Required:** works for any vector created by absvector.

### intern

**Type:** none

**Description:** extracts a symbol or boolean from a string.

**Required:** **intern** satisfies the equation

forall _x_ (_x_: boolean v _x_ : symbol) => (intern (str _x_)) = _x_

**Optional:** In some platforms** intern** will also map an embedded number to a number; i.e. `(intern "123")` = **123**. Note that Shen reads certain symbols of special significance (viz. { } ; , :) by inserting whitespace; `{a --> b}` is read as `{ a --> b }` and `foo;` as `foo ;`. It may be possible to use intern to create composite objects containing these characters which do not qualify as Shen symbols.

### set

**Type:**
```
S : symbol; (value S) : A; X : A;
_________________________________
(set S X) : A;
```

**Description:** assigns a value to an object.

**Required:** **set** satisfies the equation

forall _s_: symbol forall _v_ (_v_ is defined) =>  (set _s_ _v_)  = (value _s_) = _v_

**Optional:** In some platforms **set** will also associate non-symbol objects .e.g.  `(set true 0)`.  In a dual namespace model, the **defun** and **set** are regarded as creating an association between the symbol and something else; it is not an assertion of identity. Shen requires a dual namespace for symbols because the Shen evaluation strategy for symbols is that symbols are self-evaluating.  In Shen the symbol **f** evaluates to itself.  If we want to get at the value associated with **f**, we type `(value f)`. Hence **f** is not thought of as shorthand for a value, but is merely a symbol to which objects (definitions, global assignments etc) can be attached.

Since **set** is not asserting identity but simply setting up an association between its argument and something else which is retrieved by **value** there is no logical reason why one should restrict the domain of arguments to **value** to symbols.  Generally precedent and implementations do make this restriction even in dual namespace languages, and under type checking Shen does make this restriction..  It is essential that KLambda be able to set the value of any symbol.  What it does beyond that is a matter of choice.
