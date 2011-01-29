This is an example of how to use a parser for evaluating simple arithmetic expressions.

Our parser is going to support simple integers, addition (`+`) and subtraction (`-`) operators, multiplication (`*`) and division (`/`) operators, and brackets for grouping (`()`). In real situations, it's often useful to have such a parser create some intermediate representation of the arithmetic expressions which can then be evaluated at a later point. However, for simplicity's sake, our parser will parse, evaluate, and return the result of the calculation as the result of calling `Parser.Parse`.

<br/>
### Defining the grammar

The first step is to define our grammar. We'll take an "Expression" as being our root rule:

    Expression := Sum

So, an "Expression" simply consists of a "Sum" of some sort. A "Sum" in turn can be defined like this:

    Sum := Product (('+' || '-') Product)*

Thus, a "Sum" is one or more "Product"s separated by "+" or "-".

We can define "Product" likewise:

    Product := Value (('*' || '/') Value)*

Similarly to the "Sum" rule, this says that a "Product" is one or more "Value"s separated by "*" or "/" operators. Which lets us finally define "Value":

    Value := /[0-9]+/ || '(' Expression ')'

This says that a "Value" is any series of digits, or it is another "Expression" surrounded by brackets. Note that because the "Value" rule refers to the "Expression" rule, expressions become a recursive structure.

Our complete grammar is thus:

    Expression := Sum
    Sum := Product (('+' || '-') Product)*
    Product := Value (('*' || '/') Value)*
    Value := /[0-9]+/ || '(' Expression ')'

<br/>
### Compiling the parser

It's easy to feed this into the `ParserCompiler` to get our parser:

    var grammar =
        @"Expression := Sum
          Sum := Product (('+' || '-') Product)*
          Product := Value (('*' || '/') Value)*
          Value := /[0-9]+/ || '(' Expression ')'";
     
     Parser<Token> parser = ParserCompiler.Compiler(grammar);

