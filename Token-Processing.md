This section describes how grammar expressions tokens when matched, and how to tag matched tokens with values as well as how to convert the final parse tree into another object.

<br/>
## Grammar Expressions and Tokens

<br/>
### Literals

Literals in a sequence are not concatenated, and each produce a token when matched. For instance:

    ABC := 'a' 'b' 'c'

produces a token for "ABC" with three children.


<br/>
### Grouping Parentheses

Using parentheses for grouping doesn't cause the contents to be nested as a child token. That is:

    Date := (Day '-' Month) '-' Year

will still produce a token for "Date" with exactly five child tokens, as if the parentheses weren't there.


<br/>
### Quantifiers

The optional (`?`) and zero-or-more (`*`) quantifier operators only produce a token if their operand matches at least once. The zero-or-more quantifier produces a token for each match. For example:

    Name := FirstName Surname?

produces a token for "Name" which always has a "FirstName" child but may or may not have a "Surname" child. If the quantifier is applied to a parenthesised group, the entire group will either exist as a set of tokens or be omitted. For example:

    Date := (Day Month)? Year

produces a token for "Date" which either has one child (the "Year"), or three children (the "Day", "Month", and "Year").


<br/>
### Rule References

Referencing another rule in a grammar expression always produces a token. For example:

    Name := Word

produces a token for "Name" which has exactly one child token for "Word".


<br/><br/>
## Token Tagging


<br/><br/>
## Result Conversion