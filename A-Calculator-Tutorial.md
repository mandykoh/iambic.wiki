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
     
    Parser<Token> parser = ParserCompiler.Compile(grammar);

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

We have a decision to make regarding the numeric type to use for the calculations. Even though the grammar only deals with integers, we're free to choose any underlying type to actually perform the calculation. The choice should be made based on what sort of calculation we're expecting our parser to perform (eg. `double` might be appropriate for general calculations, or perhaps `BigInteger` if you're working with very large numbers). In this case, we'll choose `double`s for the underlying calculations.

Let's start with writing a method for tagging Sums:

    static object EvaluateSum(Token token, ParseContext context)
    {
        var total = (double)token[0].Tag;
    
        for (var i = 1; i < token.ChildCount; i += 2) {
            var nextValue = (double)token[i + 1].Tag;

            if (context.MatchedText(token[i]) == "+")
                total += nextValue;
            else
                total -= nextValue;
        }
    
        return total;
    }

This method begins by retrieving the tag value of the first child (the first "Product"), then checking each operator-operand pair after that and either adding the value to a running total if the operator is a "+", or assuming that the operator is a "-" and subtracting the value from the total instead. The total is then returned as the tag value (which we'll attach to the "Sum" rule later).

The tagging method for Product is quite similar:

    static object EvaluateProduct(Token token, ParseContext context)
    {
        var total = (double)token[0].Tag;
    
        for (var i = 1; i < token.ChildCount; i += 2) {
            var nextValue = (double)token[i + 1].Tag;

            if (context.MatchedText(token[i]) == "*")
                total *= nextValue;
            else
                total /= nextValue;
        }
    
        return total;
    }

Notice that it's very close to the `EvaluateSum` method except that we're checking for a multiplication "*" operator and multiplying/dividing instead of adding/subtracting.

Next, we'll write our method for tagging Values:

    static object EvaluateValue(Token token, ParseContext context)
    {
        if (token.ChildCount == 1)
            return double.Parse(context.MatchedText(token[0]));
    
        return token[1].Tag;
    }

We know from the grammar that a "Value" token may have either a single child (in which case it is a number), or three children (in which case it is a bracketed "Expression"). This method checks the number of children and uses `double.Parse` to convert the numeric value to a `double`, or simply returns the tag value from the nested "Expression" as appropriate.

Finally, our tagging method for Expressions is simple:

    static object EvaluateExpression(Token token, ParseContext context)
    {
        return token[0].Tag;
    }

Since an "Expression" will only have one child which is a "Sum", we just take its tag value and return it.

Of course, we need to attach our tagging methods to the parser, so the parser compilation line changes to:

    Parser<Token> parser = ParserCompiler.Compile(grammar)
        .Tagging("Expression", with: EvaluateExpression)
        .Tagging("Sum", with: EvaluateSum)
        .Tagging("Product", with: EvaluateProduct)
        .Tagging("Value", with: EvaluateValue);

Now, when our parser parses the input string `2*(3+5-1)`, we get the same parse tree as before but with the tokens tagged:
![Example calculation parse tree](http://naucera.github.com/iambic/images/wiki/calculator-tutorial-2.png)

Notice that every token is tagged with a value equivalent to performing the calculations for that token and its children.

<br/>
### Returning the final result

Following our approach above, we now know that the tag value of the final root token is a `double` representing the overall result of the calculation. Rather than having `Parser.Parse` return a `Token`, it would be more convenient to return this result instead.

We do this by registering a result conversion with the parser's `ConvertResultUsing` method:

    ConvertingResultUsing(token => (double)token.Tag)

The parser construction code now looks like this:

    Parser<double> parser = ParserCompiler.Compile(grammar)
        .Tagging("Expression", with: EvaluateExpression)
        .Tagging("Sum", with: EvaluateSum)
        .Tagging("Product", with: EvaluateProduct)
        .Tagging("Value", with: EvaluateValue)
        .ConvertingResultUsing(token => (double)token.Tag);

The type of the parser has become `Parser<double>` from the original `Parser<Token>` to reflect our converted type, and we can now use our parse to calculate the value of any parseable expression:

    parser.Parse("3+5")        // Returns 8
    parser.Parse("4-2*2")      // Returns 0
    parser.Parse("3/(1+1)")    // Returns 1.5

<br/>
### Conclusion

The final code listing is as follows:

    using Naucera.Iambic;
    
    public class Calculator
    {
        static object EvaluateSum(Token token, ParseContext context)
        {
            var total = (double)token[0].Tag;
        
            for (var i = 1; i < token.ChildCount; i += 2) {
                var nextValue = (double)token[i + 1].Tag;
    
                if (context.MatchedText(token[i]) == "+")
                    total += nextValue;
                else
                    total -= nextValue;
            }
        
            return total;
        }
        
        static object EvaluateProduct(Token token, ParseContext context)
        {
            var total = (double)token[0].Tag;
        
            for (var i = 1; i < token.ChildCount; i += 2) {
                var nextValue = (double)token[i + 1].Tag;
    
                if (context.MatchedText(token[i]) == "*")
                    total *= nextValue;
                else
                    total /= nextValue;
            }
        
            return total;
        }
        
        static object EvaluateValue(Token token, ParseContext context)
        {
            if (token.ChildCount == 1)
                return double.Parse(context.MatchedText(token[0]));
        
            return token[1].Tag;
        }
        
        static object EvaluateExpression(Token token, ParseContext context)
        {
            return token[0].Tag;
        }
        
        public static void Main(string[] args)
        {
    	    var grammar =
                @"Expression := Sum
                  Sum := Product (('+' || '-') Product)*
                  Product := Value (('*' || '/') Value)*
                  Value := /[0-9]+/ || '(' Expression ')'";
        
            var parser = ParserCompiler.Compile(grammar)
                .Tagging("Expression", with: EvaluateExpression)
                .Tagging("Sum", with: EvaluateSum)
                .Tagging("Product", with: EvaluateProduct)
                .Tagging("Value", with: EvaluateValue)
                .ConvertingResultUsing(token => (double)token.Tag);
        
            System.Console.WriteLine(parser.Parse("3+5"));
            System.Console.WriteLine(parser.Parse("4-2*2"));
            System.Console.WriteLine(parser.Parse("3/(1+1)"));
        }
    }

There are many refinements we could make to our parser. For one thing, our grammar is pretty strict and doesn't allow any whitespace - it may be nice to modify the grammar to introduce ignorable whitespace so that we can write expressions like `2 * (5 - 3)` instead of `2*(5-3)`. Also, our grammar doesn't support negative numbers or decimals - numbers are only recognised as such when they are a string of digits.

These enhancements are left as an exercise to the reader.

There are also alternative ways to structure a grammar for evaluating mathematical expressions like this. We might choose to express addition/subtraction/multiplication/division strictly as binary infix operations (operations which have two operands, one on either side of an operator), for example, so that an expression like `1+2+3` is parsed as a nested structure rather than a flat series of additions. This has the benefit of simplifying our tagging methods because they would only need to deal with two operands at a time for any given operator. (In fact, compilers for stack-based languages tend to work this way when handling mathematical expressions as it corresponds straightforwardly with the stack push/pop operations.)

There is much more which can be said on designing grammars and parsers which is beyond the scope of this tutorial, but hopefully this has provided some insight into how to incorporate Iambic to perform something non-trivial.

For reference on Iambic's grammars or processing tokens, please see [[Specifying Grammars]] and [[Token Processing]]. Or for details on handling syntax errors when parsing can't be successfully completed, see [[Syntax Error Handling]].