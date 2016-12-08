# Femtocode type system

Femtocode has a highly granular type system: enough is known at compile-time to ensure the non-existence of runtime errors. This means, for instance, knowing that all possible values of variable `x` are not equal to zero so that `x` may appear in the denominator of a division.

This type system applies to dataset fields, which are explicitly specified as part of the dataset description, and also to intermediate Femtocode variables, which are inferred from the dataset fields. The types of intermediate Femtocode variables may be very complicated, but the user rarely needs to know them.

In the Python implementation of Femtocode, types are called "schemas" to avoid a clash with Python's built-in "type" function. In fact, all Femtocode types are named to avoid clashes with Python built-ins. Since Femtocode is quoted within Python, Femtocode types are Python values and Femtocode kinds (types of types) are Python types.

Femtocode types are specified by naming one of eight broad kinds of types. Some of these can be parameterized, some parameters are optional and others are required, and some parameters accept types, to make a tree of nested types. All types except unions can be labeled with a string alias, which can be used in place of the type. Aliases can be used to simplify type expressions, but they can also be used to construct recursive types (such as trees). If an alias is multiply defined, it is an error to make subsequent definitions differ.

Types may be thought of as sets; the set of all values that a variable might have at runtime. They have well defined (and implemented!) set operations: `union`, `intersection`, and `difference`.

## Impossible

Python | JSON
:----- | :---
`impossible` | `"impossible"`, `{"type": "impossible"}`
`impossible("t")` | `{"type": "impossible", "alias": "t"}`

**Attributes:**

  * _(none)_

The first kind is actually a placeholder for errors. Impossible is the "bottom type," the type which cannot be satisfied by any runtime values. In most languages, the bottom type is used to represent the return value of exceptions or infinite loops, but since Femtocode doesn't have these, impossible is used to signify a type error requiring user action.

I have no idea why you might want to make instances of this type. However, it is essential to the type-inference logic.

## Null

Python | JSON
:----- | :---
`null` | `"null"`, `{"type": "null"}`
`null("t")` | `{"type": "null", "alias": "t"}`

**Attributes:**

  * _(none)_

The second kind also has marginal value: the null type has exactly one value at runtime: `None`. It is most useful when used in a union, such as `union(null, integer)` to indicate integers that might have a value or might be missing.

## Boolean

Python | JSON
:----- | :---
`boolean` | `"boolean"`, `{"type": "boolean"}`
`boolean("t")` | `{"type": "boolean", "alias": "t"}`

**Attributes:**

  * _(none)_

The third kind has two values at runtime: `True` and `False`. It is used in logical predicates and is completely distinct from integers. (That is, `0` is not the same thing as `False`, and `if 0` is a type error.)






