## Errors when compiling parsers

When [`ParserCompiler.Compile`](http://naucera.github.com/iambic/api/Naucera.Iambic/ParserCompiler.html) is invoked to compile a parser from a grammar, it may throw exceptions to indicate problems with the grammar. These errors can be divided into two categories: *syntax errors* in the grammar specification, and *semantic errors* with the meaning of the grammar.

Syntax errors result in [`ParserCompiler.Compile`](http://naucera.github.com/iambic/api/Naucera.Iambic/ParserCompiler.html) throwing a [`SyntaxException`](http://naucera.github.com/iambic/api/Naucera.Iambic/SyntaxException.html) indicating the error. For details on the grammar syntax to resolve such errors, see [[Specifying Grammars]].

The following grammar would cause a [`SyntaxException`](http://naucera.github.com/iambic/api/Naucera.Iambic/SyntaxException.html) when compiled (due to the missing terminating quote `'`):

    A := 'hello

Semantic errors result in [`ParserCompiler.Compile`](http://naucera.github.com/iambic/api/Naucera.Iambic/ParserCompiler.html) throwing an [`InvalidGrammarException`](http://naucera.github.com/iambic/api/Naucera.Iambic/InvalidGrammarException.html) indicating the error. An `InvalidGrammarException` may furthermore be of one of the following subtypes:

[`CircularDefinitionException`](http://naucera.github.com/iambic/api/Naucera.Iambic.Expressions/CircularDefinitionException.html)s indicate that the grammar contains an unresolvable circular path (known as *left-recursion*). The following grammar produces this error due to "A" eventually being defined in terms of itself via "C":

    A := B
    B := C
    C := A

[`DuplicateConstructException`](http://naucera.github.com/iambic/api/Naucera.Iambic/DuplicateConstructException.html)s indicate that more than one grammar constructs share the same name. The following grammar produces this error due to having two rules named "A":

    A := 'abc'
    A := 'def'

[`UndefinedConstructException`](http://naucera.github.com/iambic/api/Naucera.Iambic/UndefinedConstructException.html)s indicate that a grammar makes a reference to a rule or custom matcher that is not defined. The following grammar produces this error due to "A" referencing "B" without "B" being defined anywhere:

    A := B


<br/>
## Errors when parsing

When [`Parser.Parse`](http://naucera.github.com/iambic/api/Naucera.Iambic/Parser%601.html) is invoked to parse some text, and the text cannot be matched against the grammar, a [`SyntaxException`](http://naucera.github.com/iambic/api/Naucera.Iambic/SyntaxException.html) is thrown containing the details of the error.

See [[Syntax Error Handling]] for more information on handling syntax errors.