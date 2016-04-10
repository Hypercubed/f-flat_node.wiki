## `+`
Add
- list concatenation/function composition
- boolean or
- object assign/assoc
- arithmetic addition
- string concatenation

## `-`
Minus
- boolean xor
- arithmetic subtraction

## `*`
Mul
- intersparse
- string join
- boolean and
- repeat sequence

## `/`
div
- boolean nand
- string split
- array/string slice
- arithmetic division

## `>>`
right shift
- unshift/cons
- object merge
- Sign-propagating right shift

## `<<`
left shift
- push/snoc
- object merge
- Left shift

## `choose`
conditional (ternary) operator

( boolean [A] [B] -> [A|B] )

## `@`
returns the item at the specified index in a sequence

( seq index -> item )

## `i`
push the imaginary number 0+1i

## `infinity`
pushes Infinity

## `cmp`
+ pushes 0 if rhs and lhs are equal
+ pushes - if lhs is > rhs
+ pushes -1 otherwise