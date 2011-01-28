Iambic is a parser combinator library, meaning that you can construct parsers programmatically by instantiating the classes that represent the basic grammar elements. However, the preferred way to use it is by using the [[grammar specification language|Specifying Grammars]] to compile a parser.

For example, to create a basic parser which strictly parses a single date in the YYYY-MM-DD form and rejects anything else, you could do this:

    var grammar = @"
        Date := Year '-' Month '-' Day EndOfString
        Year := /\d{4}/
        Month := /\d{2}/
        Day := /\d{2}/
        EndOfString := /$/
    ";

    Parser<Token> parser = ParserCompiler.Compile(grammar);

The short story here is that the [ParserCompiler](http://naucera.github.com/iambic/api/Naucera.Iambic/ParserCompiler.html) will (rather circularly) use itself to parse your grammar and produce a new [Parser](http://naucera.github.com/iambic/api/Naucera.Iambic/Parser%601.html). Then, running the parser on some suitable input text will return a [Token](http://naucera.github.com/iambic/api/Naucera.Iambic/Token.html) which represents the root of the parse tree (in this case, a "Date" as specified in our grammar above, as the root grammar rule is always taken to be the first one):

    var text = "2010-01-01";
    Token token = parser.Parse(text);

For this parser, the `Parse()` method parses a string and simply returns the parse tree as a Token. This token represents a tree of tokens (via its nested children) which looks like this:

![Simple parse tree of tokens](http://naucera.github.com/iambic/images/wiki/simple-example-1.png)

To programmatically get a quick idea of what the parse tree looks like, you can use the `ToXml()` method like so:

    System.Console.WriteLine(token.ToXml(text));

which will output something like the following:

    <Date><Year>2010</Year>-<Month>01</Month>-<Day>01</Day><EndOfString/></Date>

To dig into the nested structure of the token and retrieve its children, you can use the `[]` indexing operator:

    var year = token[0];     // Token matching "2010"
    var dash1 = token[1];    // Token matching the first "-"
    var month = token[2];    // Token matching the month "01"
    var dash2 = token[3];    // Token matching the second "-"
    var day = token[4];      // Token matching the day "01"
    var end = token[5];      // Token matching the end of string, which is nothing ""


### How did we know there were exactly six child tokens?

Because our grammar rule for "Date" specified so. However, it isn't always this easy to tell, so the Token object also provides other methods to examine what was matched.

For example, given one of the above tokens, to find the string representing the text that was matched by the token, we can do this:

    string matched = year.MatchedText(text);    // Returns "2010"

The number of children possessed by the token is given by this:

    token.ChildCount

The children can also be referred to as an `IEnumerable<Token>` sequence:

    foreach (var child in token.Children)
        // ...

The starting and ending offsets in the original text matched by the token are given by:

    token.Offset      // Starting offset of match
    token.EndOffset   // Ending offset of match

And we can test whether the token was the result of matching a named grammar construct:

    year.Matched("Year")          // Returns true
    year.GrammarConstruct.Name    // Returns "Year"


### What if we want to parse a list of dates instead?

Suppose we have a comma-separated, variable length list of dates, such as this:

    2010-05-12,1998-07-19,2005-11-23,2000-01-01

We could modify the grammar given above like so:

    var grammar = @"
        DateList := (Date (',' Date)*)? EndOfString   // <-- New grammar rule
        Date := Year '-' Month '-' Day
        Year := /\d{4}/
        Month := /\d{2}/
        Day := /\d{2}/
        EndOfString := /$/
    ";

This says, "a DateList is an optional Date which may be followed by any number of commas-and-Dates, or nothing". The star `*` denotes zero-or-more of something, and the question mark `?` denotes that something is optional.

In this case, the Token returned by `Parse()` would represent a match for the "DateList" grammar rule, and would have a child for each "Date" and each comma, plus the "EndOfString". One way to find each "Date" child token is like this:

    foreach (var child in token.Children) {
        if (child.Matched("Date"))
            // child is a Token matched by the "Date" rule
    }

Or alternatively using `System.Linq`:

    token.Children.Where(c => c.Matched("Date"))    // Returns the Tokens matched by the "Date" rule


### Why do we need to pass the original text string into `MatchedText()`?

Because Iambic is a non-copying parser - for efficiency, it only keeps pointers into the original string as it parses rather than continually creating and copying substrings around.


### Can't we get an object representing what we parsed instead of tokens and strings?

Of course tokens by themselves aren't much use beyond extracting bits of text, so Iambic also provides ways to let you do some processing on the tokens. This comes in two forms:

1. Tokens can be tagged with a value, which can be retrieved using `token.Tag`.

1. A new parser can be created from the original `Parser<Token>` which returns any other type, using a conversion you specify. For instance, you could create a `Parser<Date>` which returns instances of `Date`s.

There's [[another example|A Slightly Less Simple Example]] which illustrates doing this, and more advanced details can be found in [[Token Processing]].


### Is the grammar a CFG?

No, it's a PEG - a [Parsing Expression Grammar](http://pdos.csail.mit.edu/~baford/packrat/popl04/). PEGs are more expressive than CFGs (ie. they can represent more types of grammars), don't need to be strictly context-free, are always non-ambiguous, and let us do neat things with infinite look-ahead. PEGs also tend to be a little easier for programmers to intuitively grasp.


### What else can we do with the grammar?

For more details on how to express various things, take a look at [[Specifying Grammars]].