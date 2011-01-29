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

Note that the structure of the grammar means that multiplication/division and addition/subtraction operations will be correctly related together (so that multiplication is evaluated before addition, for example). Rather than using operator precedence tables, Iambic uses nested levels of grammar rules such as this to represent this sort of precedence (or "binding").

<br/>
### Compiling the parser

It's easy to feed this into the `ParserCompiler` to get our parser:

    var grammar =
        @"Expression := Sum
          Sum := Product (('+' || '-') Product)*
          Product := Value (('*' || '/') Value)*
          Value := /[0-9]+/ || '(' Expression ')'";
     
     Parser<Token> parser = ParserCompiler.Compiler(grammar);

At this point, our parser can parse arithmetic expressions such as `2*(3+5-1)` and produce a parse tree like the following:
![Example calculation parse tree](http://naucera.github.com/iambic/images/wiki/calculator-tutorial-1.png)

<br/>
### Evaluation the expression

We're going to take a bottom-up approach to evaluating the expressions, by using the parser's convenient token tagging mechanism. For each parse rule, we'll tag the token with the result of evaluating the rule using its children.

The general approach is:

1. Expressions will be tagged with the tag value of their Sum.
1. Sums will be tagged with the result of adding/subtracting all the tag values of their Products.
1. Products will be tagged with the result of multiplying/dividing all the tag values of their Values.
1. Values will either be tagged with a number representing their integer (if they represent an integer), or the tag value of their Expression (if they represent a bracketed Expression).

In this way, we'd expect that the root "Expression" (represented by the token returned by `Parser.Parse` for our grammar) will be tagged with the overall result of the calculation.
