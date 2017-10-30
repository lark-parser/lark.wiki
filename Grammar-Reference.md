## Overview

**A grammar** is a list of rules and terminals, that together define a language.

Rules define the structure of the language, while terminals define its alphabet.

A terminal may be a string, a regular expression, or a concatenation of these and other terminals.

A rule is a list of rules and terminals, that are below it in the hierarchy of the search.

A **parsing algorithm** is an algorithm that takes a grammar and a sequence of symbols (members of the alphabet), and searches for a structure that is allowed by the grammar, and matches the entirety of the sequence.

## Syntax

Grammars in Lark are based on [EBNF](https://en.wikipedia.org/wiki/Extended_Backus–Naur_form) syntax, with several enhancements.

Lark grammars are composed of a list of definitions and directives, each on its own line. A definition is either a named rule, or a named terminal. Rule definitions can be extended to the next line by using the OR operator (signified by a pipe: | ).

**Comments** start with // and last to the end of the line (C++ style)

Lark begins the parse with the rule 'start', unless specified otherwise in the options.

Names of rules are always in lowercase, while names of terminals are always in uppercase. This distinction has practical effects when using a lexer (aka tokenizer or scanner).

### Rules

Syntax:
```haskell
name : items to match
     | more items      -> optional_alias
     | etc.
```

An alias is a name for the specific rule alternative. It affects tree construction.

Names of rules and aliases are always in lowercase.

Each item is one of:

* rule name
* terminal name
* (item item ..) - Group items
* [item item ..] - Maybe. Same as: "(item item ..)?"
* item? - Zero or one instances of item ("maybe")
* item* - Zero or more instances of item
* item+ - One or more instances of item