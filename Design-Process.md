# Design Process
## Introduction
This page documents the design process of the Jenic language.
## The Project
Jenic is written in C++. It uses CMake as a build system to be able to support multiple build systems better and to save time writing clean Makefiles.
The project structure was loosely based on the structure of the LLVM project. It has a lib directory for libraries, and a tools directory for executables. LLVM also uses CMake.
## The Pipeline

**This section only details the parts of the pipeline currently implemented.**

### The Lexer
The lexer \(or tokenizer\) is the part of the pipeline responsible for breaking down the source code into chunks, called tokens.

The Jenic lexer can be found under [lib/lexer](https://github.com/Jett59/jenic/tree/master/lib/lexer).

The algorithm for seperating the tokens is as follows:

1. Iterate through all of the chars in the input string.
2. If the token type == string:
    - If the current char is backslash \(\\\) \(to be able to escape quotes such as "This is a quote: \""\):
        + Add the current char to the token.
        + Add the next char to the token \(Otherwise the next character would be skipped\).
        + Skip the next character.
        + Continue to the next iteration.
    - If the current char is a quote \(single or double\) \(string terminator\):
        + Add the current token to the list of tokens.
        + Create a new token for the next iteration with token type == null.
        + Continue. This makes sure that the token type calculation does not use the string terminator.
    - Else: add the current char to the token.
3. If the token type != null:
    - If any of the following termination conditions are true:
        + The current char is a space, tab or new line,
        + The current char is in the list of structure elements \(at this point, no tokens will have token type == structure\),
        + The type is operator and the current char is not in the list of operators \(Operators may be up close\),
        + The type is not operator and the current char is in the list of operators, or
        + The current char is a quote \(strings may be up close\).
    - Then:
        + Add the current token to the list of tokens.
        + Create a new token for the next iteration with token type == null.
    - Else: Add the current char to the token.
4. If the token type == null:
    - If the current char is a space, tab or new line:
        + Continue.
    - If the current char is a valid identifier start:
        + Set the token type to identifier.
        + Add the current char to the token.
    - If the current char is a valid number start:
        + Set the token type to number.
        + Add the current char to the token.
    - If the current char is a quote:
        + Set the token type to string.
        + Don't add the current char to the token since string tokens do not include the surrounding quotes.
    - If the current char is in the list of structure elements:
        + Set the token type to structure.
        + Add the current char to the token.
        + Add the token to the list of tokens.
        + Create a new token for the next iteration with token type == null \(structure tokens only include one element\).
    - If the current char is in the list of operators:
        + Set the token type to operator.
        + Add the current char to the token.
    - Else:
        + Throw an exception \(unknown token\).
5. After iterating through all of the chars:
    - If the token type != null:
        + If token type == string:
            * Throw an exception \(unterminated string\).
        - Add the token to the list of tokens.

Structure elements are any of the following:

- Commas \(,\)
- Parentheses \(\(\)\)
- Braces \(\{\}\)
- semicolons \(;\)

Operators are any of the following:

- Plus \(+\)
- Minus \(-\)
- Slash \(/\)
- asterisck \(*\)
- Percent \(%\)
- Equals \(=\)
- Exclamation mark \(!\)
- Pipe \(|\)
- ampersand \(&\)

This algorithm is implemented in [lib/lexer/lexer.cpp](https://github.com/jett59/jenic/tree/master/lib/lexer/lexer.cpp).
