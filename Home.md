# Welcome to Iambic!

## Quick links

* [[Grammar Specification]]
* [[Token Processing]]
<br/><br/>

## What is this?

Iambic is a general purpose parser library for building parsers/compilers. Use Iambic for adding expression support to your apps, building compilers for your own programming languages, code editors with syntax highlighting and error markup, or simply for parsing structured data formats.

Iambic can be classified as a [Parsing Expression Grammar](http://pdos.csail.mit.edu/~baford/packrat/popl04/) library, and the parsers it builds can be classified as [recursive descent](http://en.wikipedia.org/wiki/Recursive_descent_parser) parsers of the [Packrat parser](http://pdos.csail.mit.edu/~baford/packrat/thesis/) family, which offer guaranteed O(n) parsing performance with bounded O(n) memory usage. It is both a [parser combinator](http://en.wikipedia.org/wiki/Parser_combinator) library as well as a [parser generator](http://en.wikipedia.org/wiki/Compiler-compiler) that uses grammars (PEGs, to be exact) specified as text.

Iambic is nimble, flexible, extensible, and light. One of the goals of Iambic is to fill the gap when something more powerful than regular expressions is required but the available parser generators are too unwieldy (which usually results in hacking together some regular expressions and string manipulation).

Another one of Iambic's goals is to be powerful enough to build tools like IDE-style code editors, so it also supports automatic error recovery and the metadata for highlighting syntax errors and reporting compile problems.

<br/><br/>

## Why not just use regexes?

Regexes are wonderful tools for messy problems, but they only work with flat structures - they can't do things like ensure that nested pairs of braces have matching opening and closing braces, or extract patterns that can occur a variable number of times into separate strings.

For example, if you have a string that is made up of a variable number of comma-separated date values, like this:

    2010-05-12, 1998-07-19, 2005-11-23, 2000-01-01

and you want to be able to pull out each date easily, then you need something better than a regex alone. (You could write a regex in a loop, but then you'd need to worry about the separating commas, the case when there are zero dates, and so on.)

What's worse, often these sorts of problems seem too small and simple to warrant using a "real" parser, meaning that programmers end up rolling their own fragile and error prone solutions together.

<br/><br/>

## How do I use this?

Iambic is a parser combinator library, meaning that you can construct parsers programmatically by instantiating the classes that represent the basic grammar elements. However, the preferred way to use it is by using the [[grammar specification language|Grammar Specification]] to compile a parser.

For example, to create a basic parser for dates which strictly parses a single date in the YYYY-MM-DD form and rejects anything else, you could do this:

    var grammar = @"
        Date := Year '-' Month '-' Day EndOfString
        Year := /\d{4}/
        Month := /\d{2}/
        Day := /\d{2}/
        EndOfString := /$/
    ";

    var parser = ParserCompiler.Compile<object>(grammar);

For now, don't worry about the `<object>` type parameter; we'll get to that later. The short story here is that the [ParserCompiler](http://github.com/naucera/iambic/blob/master/main/cs/Naucera/Iambic/ParserCompiler.cs) will (rather circularly) use itself to parse your grammar and produce a new [Parser](http://github.com/naucera/iambic/blob/master/main/cs/Naucera/Iambic/Parser.cs). Then, running the parser on some suitable input text will return a [Token](http://github.com/naucera/iambic/blob/master/main/cs/Naucera/Iambic/Token.cs) which represents the root of the parse tree (in this case, a "Date" as specified in our grammar above, as the root grammar rule is always taken to be the first one):

    var text = "2010-01-01";
    Token token = parser.ParseRaw(text);

The `ParseRaw()` method parses a string and simply returns the raw, unprocessed parse tree as a Token. To get a quick idea of what the parse tree looks like, you can use the `ToXml()` method like so:

    System.Console.WriteLine(token.ToXml(text));

which will output something like the following:

    <Date><Year>2010</Year>-<Month>01</Month>-<Day>01</Day><EndOfString/></Date>

To dig into the nested structure of the token and retrieve its children, you can use the <code>ChildToken()</code> method:

    var year = token.ChildToken(0);     // Token matching "2010"
    var dash1 = token.ChildToken(1);    // Token matching the first "-"
    var month = token.ChildToken(2);    // Token matching the month "01"
    var dash2 = token.ChildToken(3);    // Token matching the second "-"
    var day = token.ChildToken(4);      // Token matching the day "01"
    var end = token.ChildToken(5);      // Token matching the end of string, which is nothing ""


### How did we know there are exactly six child tokens?

Because our grammar rule for "Date" specified so. However, it isn't always this easy to tell, so the Token object also provides other methods to examine what was matched.

For example, given a token, to find the string representing the text that was matched by the token (including its children), we can do this:

    string matched = year.MatchedText(text);    // Returns "2010"

The number of children possessed by the token is given by this:

    token.ChildCount

The starting and ending offsets in the original text matched by the token are given by:

    token.Offset      // Starting offset of match
    token.EndOffset   // Ending offset of match

And we can test whether the token was the result of matching a named grammar construct:

    year.Matched("Year")          // Returns true
    year.GrammarConstruct.Name    // Returns "Year"


### Why do we need to pass the original text string into `MatchedText()`?

Because Iambic is a non-copying parser - for efficiency, it only keeps pointers into the original string as it parses rather than continually creating and copying substrings around.


### Can't we get an object representing what we parsed instead of tokens and strings?

Of course, tokens by themselves aren't much use, so Iambic also provides ways to let you convert the tokens into something more useful (say, a proper "Date" object). Details about this can be found in [[Token Processing]].


### Is the grammar a CFG?

No, it's a PEG - a [Parsing Expression Grammar](http://pdos.csail.mit.edu/~baford/packrat/popl04/). PEGs are more expressive than CFGs (ie. they can represent more types of grammars), don't need to be strictly context-free, are always non-ambiguous, and let us do neat things with infinite look-ahead. PEGs also tend to be a little easier for programmers to intuitively grasp.


### What else can we do with the grammar?

For more details on how to express various things, take a look at [[Grammar Specification]].