This section describes how [[grammar expressions|Specifying Grammars]] produce tokens when matched, and how to tag matched tokens with values as well as how to convert the final parse tree into another object.

<br/>
## Grammar Expressions and Tokens

<br/>
### Literals and Regex Patterns

Literals and regexes in a sequence are not concatenated, and each produces a token when matched. For instance:

    ABC := 'a' 'b' 'c'

produces a token for the rule "ABC" with three child tokens. Literals and regexes matching empty strings also still produce a token.

<br/>
### Grouping Parentheses

Using parentheses for grouping doesn't cause the contents to be nested as a child token. That is:

    Date := (Day '-' Month) '-' Year

will still produce a token for "Date" with exactly five child tokens (two dashes and the day, month, and year), as if the parentheses weren't there.

Grouping only serves to control the scope of other operators (such as the quantifiers `*`, `+`, and `?` or the existential predicates `&` and `!`). Tokens are always generated (or omitted) as though the parentheses aren't there, though the quantifier operators applied to a parenthesised group will cause the tokens to all be generated/omitted together.


<br/>
### Quantifiers

The optional (`?`) and zero-or-more (`*`) quantifier operators only produce a token if their operand matches at least once. For example:

    Name := FirstName Surname?

produces a token for "Name" which always has a "FirstName" child but may or may not have a "Surname" child. If the quantifier is applied to a parenthesised group, the entire group will either exist as a set of tokens or be omitted. For example:

    Date := (Day Month)? Year

produces a token for "Date" which either has one child (the "Year"), or three children (the "Day", "Month", and "Year").

The zero-or-more (`*`) and one-or-more (`+`) quantifiers produce a token for each match. So the rule:

    Word := Letter*

produces a token for "Word" with one child token for each match of "Letter".


<br/>
### Rule References

Referencing another rule in a grammar expression always produces a token. For example:

    Name := Word

produces a token for "Name" which has exactly one child token for "Word".


<br/>
### Existential Predicates

The match (`&`) and not-match (`!`) predicate operators cause their operands to never produce a token. For example, both of the rules:

    LastWord := Word &FullStop
    PenultimateWord := Word !FullStop

produce a token (for "LastWord" and "PenultimateWord", respectively) with only one child token for "Word".


<br/><br/>
---
## Token Tagging

Tags can be registered for each grammar rule by supplying a rule name and delegate to the the [`Parser.Tagging`](http://naucera.github.com/iambic/api/Naucera.Iambic/Parser%601.html) methods. After a tag delegate is registered for a grammar rule, it is executed for each token produced by the rule when parsing is successful, and the return value is assigned to the tokens' [`Tag`](http://naucera.github.com/iambic/api/Naucera.Iambic/Token.html) property. This tagging is performed in a depth-first manner, so that when a tag delegate is executed for a token, the token's children are guaranteed to have been tagged.

Each rule may have one registered tag delegate. If a tag is registered for a rule that already has a tag delegate, the first delegate is replaced.

If no tag is registered for a rule, the tokens produced by the rule will have a [`Tag`](http://naucera.github.com/iambic/api/Naucera.Iambic/Token.html) property of `null`.

Tags can also be registered for a custom matcher by supplying its name instead of the name of a rule.

Tag delegates may take four different forms of arguments, and the [`Parser.Tagging`](http://naucera.github.com/iambic/api/Naucera.Iambic/Parser%601.html) methods will accept any of the forms:

1. delegate object TokenTag(Token token, ParseContext context, object[] args)
1. delegate object TokenTag(Token token, ParseContext context)
1. delegate object TokenTag(Token token)
1. delegate object TokenTag()

All four forms return an `object` as the tag value. The first three forms accept the [`Token`](http://naucera.github.com/iambic/api/Naucera.Iambic/Token.html) which is being tagged. The first two forms accept the [`ParseContext`](http://naucera.github.com/iambic/api/Naucera.Iambic/ParseContext.html) of the parsing process relevant to the token. And the first form accepts the optional parameters passed to the [`Parser.Parse`](http://naucera.github.com/iambic/api/Naucera.Iambic/Parser%601.html) method.


<br/><br/>
---
## Result Conversion

Parsers compiled using [`ParserCompiler.Compile`](http://naucera.github.com/iambic/api/Naucera.Iambic/ParserCompiler.html) are always of the type [`Parser<Token>`](http://naucera.github.com/iambic/api/Naucera.Iambic/Parser%601.html) and return a [`Token`](http://naucera.github.com/iambic/api/Naucera.Iambic/Token.html) which is the root of the parse tree when [`Parser.Parse`](http://naucera.github.com/iambic/api/Naucera.Iambic/Parser%601.html) is successful. Parsers with different return types may be obtained by calling the [`Parser.ConvertingResultUsing`](http://naucera.github.com/iambic/api/Naucera.Iambic/Parser%601.html) and supplying a token conversion delegate. The delegate is invoked after parsing is successful and any registered tagging is applied, and the return value of the delegate is returned by [`Parser.Parse`](http://naucera.github.com/iambic/api/Naucera.Iambic/Parser%601.html).

Token conversions may take three different forms of arguments, and the [`Parser.ConvertingResultUsing`](http://naucera.github.com/iambic/api/Naucera.Iambic/Parser%601.html) methods will accept any of the forms:

1. delegate T TokenConversion&lt;T&gt;(Token token, ParseContext context, object[] args)
1. delegate T TokenConversion&lt;T&gt;(Token token, ParseContext context)
1. delegate T TokenConversion&lt;T&gt;(Token token)

All three forms return a value of the target type for the conversion. The first three forms accept the [`Token`](http://naucera.github.com/iambic/api/Naucera.Iambic/Token.html) which is being converted (the parse tree root). The first two forms accept the [`ParseContext`](http://naucera.github.com/iambic/api/Naucera.Iambic/ParseContext.html) of the parsing process. And the first form accepts the optional parameters passed to the [`Parser.Parse`](http://naucera.github.com/iambic/api/Naucera.Iambic/Parser%601.html) method.
