
# Core words

## `get-log-level`
gets the current logging level
 ( -> {string} )

## `set-log-level`
sets the current logging level
 ( {string} -> )

## `q<`
moves the top of the stack to the tail of the queue
 ( {any} -> )

## `q>`
moves the tail of the queue to the top of the stack
 ( -> {any} )

## `stack`
replaces the stack with a quote containing the current stack
 ( ... -> [ ... ] )

## `d++`
increments the depth counter

## `d--`
decrements the depth counter

## `quote`
pushes a quotation maker onto the stack
 ( -> #( )

## `dequote`
collects stack items upto the last quote marker
 ( #( ... -> [ ... ] )

## `depth`
pushes the size of the current stack
 ( -> {number} )

# Stack words

## `<-` (stack)
replaces the stack with the item found at the top of the stack
 ( [A] -> A )

## `->` (queue)
replaces the queue with the item found at the top of the stack
 ( [A] -> )

## `undo`
restores the stack to state before previous eval

## `auto-undo`
set flag to auto-undo on error
( {boolean} -> )

# Dictionary words

## `define`
defines a set of words from an object
 ( {object} -> )

## `sto`
stores a quote in the dictionary
 ( [A] {string|atom} -> )

## `def`
defines a word
 ( [A] {string|atom} -> )

### `memoize`
memoize a defined word
 ( {string|atom} -> )

## `delete`
deletes a defined word
 ( {string|atom} -> )

## `rcl`
recalls the definion of a word
 ( {string|atom} -> [A] )

## `expand`
expand a quote
 ( [A] -> [a b c])

## `see`
recalls the definition of a word as a formatted string
 ( {string|atom} -> {string} )

## `words`
returns a list of defined words
 ( -> {array} )

## `clr`
clears the stack
 ( ... -> )

## `\\`
push the top of the queue to the stack
 ( -> {any} )

# module functions, experimental

## `set-module`

## `get-module`

## `unset-module`

# Child tasks

## `fork`
evalues the quote in a child environment
( [A] -> [a] )

## `spawn`
evalues the quote in a child environment, returns a future
( [A] -> {future} )

## `require`
loads and runs a ff or json file

( {string} -> {any} )

## `sesssave`
saves the current stack and dictionary as a JSON file