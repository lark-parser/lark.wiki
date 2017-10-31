This page details the important classes in Lark.

# Lark

The Lark class is the main interface for the library. It's mostly a thin wrapper for the many different parsers and other features.

## Methods

### \_\_init\_\_(self, grammar, **options)

The Lark class accepts a grammar string, and keywords options.

* start - The symbol in the grammar that begins the parse (Default: "start")

* parser - Decides which parser engine to use, "earley" or "lalr". (Default: "earley")

* lexer - Decides whether or not to use a lexer stage.
** lexer="dynamic" - A dynamic lexer, capable of lexing anything (used only for Earley. Default for Earley)
** lexer=None - No lexer. Same effect as "dynamic", but slower (Deprecated. Used only for Earley)
** lexer="standard" - A standard lexer. Very fast, but the user is responsible for solving token collisions (Default for LALR)
** lexer="contextual" - An enhancement over the standard lexer. Can solve some collisions, but not all (Used only for LALR)

* transformer - Applies the transformer to every parse, without building a parse tree (only allowed with parser="lalr")

* postlex - Lexer post-processing (Default: None, only works when lexer is "standard" or "contextual")

* ambiguity -
** "explicit" - Return all derivations inside an "_ambig" data node.
** "resolve" - Let the parser choose the best derivation (greedy for tokens, non-greedy for rules. Default)

* debug - Display warnings (such as Shift-Reduce warnings for LALR)

* keep_all_tokens - Don't throw away any terminals from the tree (Default=False)

* propagate_positions - Propagate line/column count to tree nodes (Experminatal, default=False)

### lex(self, text)

Return the stream of terminals before parsing (only relevant for lexer="standard" or "contextual)

### parse(self, text)

Return a complete parse tree for the text (of type Tree)


# Tree

The main tree class

## Methods

### \_\_init\_\_(self, data, children)

Creates a new tree, and stores "data" and "children" in attributes of the same name.

### pretty(self, indent_str='  ')

Returns an indented string representation of the tree. Great for debugging.

### find_pred(self, pred)

Returns all nodes of the tree that evaluate pred(node) as true.

### find_data(self, data)

Returns all nodes of the tree whose data equals the given data.

### iter_subtrees(self)

Iterates over all the subtrees, never returning to the same node twice (Lark's parse-tree is actually a DAG)

### \_\_eq\_\_, \_\_hash\_\_

Trees can be hashed and compared.

# Token

When using a lexer, the resulting tokens in the trees will be of the Token class, which inherits from Python's string. So, while normal string comparisons will work as expected, it has a few other useful attributes:

* type - Name of the token (as specified in grammar).
* pos_in_stream - the index of the token in the text
* line - The line of the token in the text (starting with 1)
* column - The column of the token in the text (starting with 0)
