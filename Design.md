## Introduction

This page documents the design of the Jenic language.

### The Project

Jenic is written in C++. It uses CMake as a build system to be able to support multiple build systems better and to save time writing clean Makefiles.
The directory structure consists of a lib directory for libraries, such as the lexer and parser, and a directory for executables called tools.

## The Pipeline

**This section only details the parts of the pipeline currently implemented.**

### The Lexer

The lexer \(or tokenizer\) is the part of the pipeline responsible for breaking down the source code into chunks, called tokens. It has a set of rules which govern some of the basic syntax of the language, such as what operators are supported and how parentheses are handled.

#### The rules

The rules used for the jenic lexer are as follows:

- All tokens are terminated by spaces, tabs and new lines.
- Numbers start with a digit \(0-9\).
- Strings start and end with a single \('\) or double \("\) quote. The quotes are not included in the token.
- Identifiers start with an alphabetic character or underscore \(_\).
- Structure elements are single characters and denote a token which is used for structuring the code \(;\(\)\{\},\). These may be up close with other tokens such as numbers and identifiers, and therefore terminate them.
- Operators are groups of adjacent characters used for operating on values \(+-/*%=!|&\). They may be up close with other tokens, such as numbers and identifiers, and therefore terminate them.

With these rules in mind, the following algorithm was created:

#### The Algorithm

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

The code for this algorithm can be found in [lib/lexer/lexer.cpp](https://github.com/jett59/jenic/tree/master/lib/lexer/lexer.cpp).

### The parser

The parser is the part of the pipeline responsible for giving structure to the tokens comming out of the lexer. It handles, for example, how arguments are defined for a function or how to create a variable.

#### The Algorithm

**This only details the process for the currently supported statement types.**

Note:

The index in this algorithm is shared by all of the steps, and therefore is used to communicate between steps.

##### Finding the Statement Type

- If the first token is an identifier:
    + If the next token is an identifier:
        * If the next token is a '(': The statement is a function definition or declaration.
    + If the identifier's value is 'return': The statement is a return statement.
- Else: throw an exception \(unknown statement type\).

The implementation of this is at [lib/parser/syntax/type.cpp](https://github.com/Jett59/jenic/tree/master/lib/parser/syntax/type.cpp).

##### Parsing function definitions\/declarations

1. Save the first token \(type\).
2. Save the second token \(name\).
3. Iterate through all of the tokens from the third token \('\(' character\).
    - If the token == '\)': stop iterating.
    - Save the token one past the current index \(argument type\).
    - If the argument type == '\)' \(no arguments\): stop iterating.
    - Save the token after the argument type \(argument name\).
    - Set the index for the next iteration to the current index + three \(the next iteration will start on either a ',' or a '\)'\).
4. If the token after the end of the arguments list == '{': Parse from the end of the arguments list + one \('{' character\) \(function body\).

You can see this algorithm implemented in [lib/parser/syntax/function.cpp](https://github.com/Jett59/jenic/tree/master/lib/parser/syntax/function.cpp).

##### Parsing return statements

1. Parse the expression one token past the beginning of the statement \(skipping the 'return' key word\) \(the return value\).

This is implemented in [lib/parser/syntax/return.cpp](https://github.com/Jett59/jenic/tree/master/lib/parser/syntax/return.cpp).

##### Parsing Expressions

**This feature is not complete yet.**

1. If the current token is a string or number: return a value object of the current token and increment the index by one.
2. If the current token is an identifier: return a reference object of the current token and increment the index by one.
3. Else: throw an exception \(unknown expression type\).

The implementation for this can be found under [lib/parser/syntax/expression.cpp](https://github.com/Jett59/jenic/tree/master/lib/parser/syntax/expression.cpp).

##### Parsing a list of tokens

This is where parsing begins.

1. Iterate through all of the tokens.
    - Find the statement type \(see above\).
        + If the statement type is function: parse function definition/declaration \(see above\).
        + If the type is return: parse return \(see above\).
        + Else: throw an exception \(unknown statement type\).
    - Increment the index.

This is implemented in [lib/parser/parser.cpp](https://github.com/Jett59/jenic/tree/master/lib/parser/parser.cpp).

### The collector

This is the smallest part of the pipeline. It separates the statements from the parser into three groups:

* Variables
* Constants
* Functions

These all appear on the root of the file \(not under any function\).

#### The algorithm

**Note that this only details the currently supported types of statement.**

1. Iterate over all of the statements.
2. If the statement type is function:
    * Add the statement to the list of functions.
3. Else: throw an exception \(Not allowed at the root of the file\).
