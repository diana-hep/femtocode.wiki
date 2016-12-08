# Femtocode type system

Femtocode has a highly granular type system: enough is known at compile-time to ensure the non-existence of runtime errors. This means, for instance, knowing that all possible values of variable `x` are not equal to zero so that `x` may appear in the denominator of a division.

This type system applies to dataset fields, which are explicitly specified as part of the dataset description, and also to intermediate Femtocode variables, which are inferred from the dataset fields. The types of intermediate Femtocode variables may be very complicated, but the user rarely needs to know them.

In the Python implementation of Femtocode, types are called "schemas" to avoid a clash with Python's built-in "type" function. In fact, all Femtocode types are named to avoid clashes with Python built-ins. Since Femtocode is quoted within Python, Femtocode types are Python values and Femtocode kinds (types of types) are Python types.

Femtocode types are specified by naming one of eight broad kinds of types. Some of these can be parameterized, some parameters are optional and others are required, and some parameters accept types, to make a tree of nested types. All types except unions can be labeled with a string alias, which can be used in place of the type. Aliases can be used to simplify type expressions, but they can also be used to construct recursive types (such as trees). If an alias is multiply defined, it is an error to make subsequent definitions differ.

## Impossible


