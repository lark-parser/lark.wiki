# Parsers

Lark implements two algorithms: Earley and LALR(1)

## Earley Parser

An [Earley Parser](https://www.wikiwand.com/en/Earley_parser) is a chart parser capable of parsing any context-free grammar at O(n^3), and O(n^2) when the grammar is unambiguous. It can parse most LR grammars at O(n). Most programming languages are LR, and can be parsed at a linear time.

### Algorithm

The Earley parser comes with a cutting edge technology I call "dynamic lexing", that combines a skipping Earley parser and regular expressions. It provides the same power of scanless parsing, with significantly better performance.

Lark also supports a standard lexer for speed, and scanless parsing for non-textual streams.

### Ambiguity

Lark can handle any ambiguity in the grammar. The user may request all derivations (using ambiguity='explicit'), or let Lark automatically choose the most fitting derivation.

Lark also supports user-defined rule priority to steer the automatic ambiguity resolution.

## LALR(1) Parser

[LALR(1)](https://www.wikiwand.com/en/LALR_parser) is a very efficient, true-and-tested parsing algorithm. It's incredible fast and requires very little memory.

It can parse most programming languages (For example: Python and Java).

Lark comes with an efficient implementation that easily competes with PLY.

Lark also comes with an experimental contextual lexer, which enables the LALR(1) parser to handle some forms of non-deterministic grammars (a unique feature to Lark).

## CYK Parser

A [CYK parser](https://www.wikiwand.com/en/CYK_algorithm) can parse any context-free grammar at O(n^3*|G|). 

Its too slow to be practical for simple grammars, but it offers good performance for highly ambiguous grammars.

# Other features
 - EBNF grammar, with extra features such as %import and %ignore (See: [[Grammar Reference]])
 - Builds a parse-tree (AST) automagically based on the grammar (See: [[Tree Construction]])
 - Automatic line & column tracking in lexer
 - Automatic token collision resolution (for standard usage)
 - Standard library of terminals (strings, numbers, names, etc.)
 - Unicode fully supported
 - Extensive test suite
 - Python 2 & Python 3 compatible
 - Pure-Python implementation

### Experimental features
  - Automatic reconstruction of input from parse-tree (see examples)
  - Import grammars from Nearley.js

### Planned features (not implemented yet)

 - Grammar composition
 - Parser generator - create a small parser, independent of Lark, to embed in your project.
    - Generate code in other languages than Python
 - LALR(k) parser
 - "Look-back" Enhancement for LALR(1)
 - Full regexp-collision support using NFAs
 - Automatically produce syntax-highlighters for popular 