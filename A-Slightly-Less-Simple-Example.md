### Setting up the parser

Suppose we have a class to represent a Fruit:

    public class Fruit
    {
        public string Name { get; set; }
        public string Color { get; set; }
    }

And we want to define a data format for Fruit which looks like this:

    Apple: red
    Lemon: yellow
    Grape: purple

We could build a corresponding parser like this:

    var grammar = @"
        Fruits := Fruit* IgnorableSpace EndOfInput
        Fruit := Name Separator Color
        Name := IgnorableSpace Word
        Color := IgnorableSpace Word
        Separator := IgnorableSpace ':'
        Word := /[a-zA-Z]+/
        IgnorableSpace := /\s*/
        EndOfInput := /$/
    ";

    Parser<Token> parser = ParserCompiler.Compile(grammar);

Notice that the parser returned from the [`ParserCompiler`](http://naucera.github.com/iambic/api/Naucera.Iambic/ParserCompiler.html) is of type [`Parser<Token>`](http://naucera.github.com/iambic/api/Naucera.Iambic/Parser%601.html). This means that the parser parses text and produces a [`Token`](http://naucera.github.com/iambic/api/Naucera.Iambic/Token.html) (which represents the root node of the parse tree). Eventually, we want a `Parser<Fruit[]>` - a parser which returns an array of `Fruit` objects. However, for now the single root `Token` will do.

Iambic gives us a way to *tag* particular `Token`s with values. This turns out to be a convenient way to build a fruit collection from tokens.

At this point, our parser doesn't know of any *token tags* - that is, it only knows how to parse text and produce `Tokens`, but not how to tag them. We need to tell it how to tag those tokens with useful data.


<br/>
### Tagging tokens with useful information

We do this by registering token tags:

    Parser<Token> parser = ParserCompiler.Compile(grammar)
        .Tagging("Name", with: GetNameOrColor)
        .Tagging("Color", with: GetNameOrColor)
        .Tagging("Fruit", with: token => new Fruit { Name = token[0].Tag as string, Color = token[2].Tag as string })
        .Tagging("Fruits", with: MakeFruitArray);

There's a few things going on here.

The calls to `Tagging()` indicate that tokens produced by each of the named rules should be annotated with the value returned by the specified delegate. Once a tag is applied, its value can be found on the token by accessing the `token.Tag` property. Child tokens are *always* tagged before their parents.

For "Name" and "Color", we're asking the parser to call a `GetNameOrColor` method to find the value and assign it to the `Tag` property of the tokens representing "Name and "Color". We'll see how such a method is defined in a moment. For "Fruits", we're also specifying a tagging method; in this case, `MakeFruitArray`.

However, for "Fruit", we've directly specified a tag using a lambda expression. Note that it defines a delegate which accepts a token, then returns a new `Fruit` object. The new `Fruit` is constructed by setting its name to the first child's tag, and the color to the third child's tag. From the grammar, we know that a "Fruit" is made up of a "Name" followed by a "Separator" followed by a "Color", so we're taking the "Name" (first child) and the "Color" (third child) values.

We've used an `as string` expression on each of the `Tag` properties; how do we know that they are `string`s? The answer is in how we define `GetNameOrColor`:

    static string GetNameOrColor(Token token, ParseContext context)
    {
        return context.MatchedText(token[1]);
    }

The `GetNameOrColor` method returns the string matched by the second child of the token. For both the "Name" and "Color" rules in the grammar, the second child is the text matched by the "Word" rule (the first child is simply the "IgnorableSpace" which we don't care about). Because this method returns a string, tokens matched by both the "Name" and "Color" rules will be tagged with strings. Keep in mind that child tokens are always tagged before their parents. This way, we can be sure that when the "Fruit" tagging delegate is invoked, the "Name" and "Color" children have already been tagged with their corresponding string values.

Similarly, when we get to tagging "Fruits", we know that each "Fruit" child has been tagged with its `Fruit` object. We can write the `MakeFruitArray` method like so:

    static Fruit[] MakeFruitArray(Token token)
    {
        return token.ChildTags.OfType<Fruit>().ToArray();
    }

This method uses `System.Linq` to find all the children of the token which are tagged with a `Fruit` object, and creates an array from all their tag values (ie. the `Fruit`s). We know from the grammar that the last two children of a "Fruits" token will always be "IgnorableSpace" and "EndOfInput", so they will be safely ignored. The rest of the children have been tagged with `Fruit` objects (because of the tagging described above), so they'll get added to the array, and then returned.

The final tagged parse tree looks like this:
![Tagged parse tree](http://naucera.github.com/iambic/images/wiki/less-simple-example-1.png)


<br/>
### Returning something other than Token

Once the tagging has been set up, the `Token` returned by the parser and its children will have their tagged values available through the `Tag` property. From above, we know that we're tagging the root tokens with a `Fruit[]`, so calling:

    var token = parser.Parse(text);
    var fruits = (Fruit[])token.Tag;

will result in the `fruits` variable giving us the parsed `Fruit` objects.

This is better than working with an entire tree of tokens directly, but still somewhat clumsy. The solution is to derive a new parser from our `Parser<Token>` which returns the `Fruit[]` directly instead of the token it was tagged to. We'll modify our parser creation from above again:

    Parser<Fruit[]> parser = ParserCompiler.Compile(grammar)
        .Tagging("Name", with: GetNameOrColor)
        .Tagging("Color", with: GetNameOrColor)
        .Tagging("Fruit", with: token => new Fruit { Name = token[0].Tag as string, Color = token[2].Tag as string })
        .Tagging("Fruits", with: MakeFruitArray)
        .ConvertingResultUsing(token => token.Tag as Fruit[]);    // <-- New line

Notice that the returned parser is now of type `Parser<Fruit[]>` - the `ConvertingResultUsing` method allows us to specify a conversion from the final `Token` to some other type, which (through implicit typing) becomes the new return type of the parser.

Our conversion here simply takes the tag of the final token and casts it to a `Fruit[]` (which we know is safe because that's what the `MakeFruitArray` method returns as the tag for "Fruits").

*(Aside: we could also have used the implicitly typed `var` instead of specifying the `Parser<Fruit[]>` type of the `parser` variable here, but we've left the full type in to make it more obvious what kind of parser we're getting.)*

Now when we call `Parse()`, we directly get the `Fruit[]` instead of the `Token`:

    Fruit[] fruits = parser.Parse(text);


<br/>
### Simplifying further

Our `MakeFruitArray` method is pretty simple; we could make things more concise by inlining it using a lambda expression. The tagging setup for the "Fruits" rule then simply becomes:

        .Tagging("Fruits", with: token => token.ChildTags.OfType<Fruit>().ToArray())

We could also inline the `GetNameOrColor` tagging method used for the "Name" and "Color" rules, but because `GetNameOrColor` is used by both rules, it might look a little duplicated. Also note that `GetNameOrColor` accepts an additional `ParseContext` parameter than `MakeFruitArray` does not; Iambic gives us a few ways of specifying tagging and conversion to make things convenient. These are described in [[Token Processing]].

The choice of specifying a tag using a lambda expression or using a separate method is a design decision that's up to you.


<br/>
### Conclusion

In the end, we have a parser object that can parse text and return an array of fruit.

The full code listing looks like this:

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using Naucera.Iambic;
    
    
    public class Fruit
    {
        public string Name { get; set; }
        public string Color { get; set; }
    }


    class FruitParsing
    {
        static string GetNameOrColor(Token token, ParseContext context)
        {
            return context.MatchedText(token[1]);
        }
    
    
        public static void Main(string[] args)
        {
            var text =
                @"Apple: red
                  Lemon: yellow
                  Grape: purple";

            var grammar = @"
                Fruits := Fruit* IgnorableSpace EndOfInput
                Fruit := Name Separator Color
                Name := IgnorableSpace Word
                Color := IgnorableSpace Word
                Separator := IgnorableSpace ':'
                Word := /[a-zA-Z]+/
                IgnorableSpace := /\s*/
                EndOfInput := /$/
            ";

            var parser = ParserCompiler.Compile(grammar)
                .Tagging("Name", with: GetNameOrColor)
                .Tagging("Color", with: GetNameOrColor)
                .Tagging("Fruit", with: token => new Fruit { Name = token[0].Value as string, Color = token[2].Value as string })
                .Tagging("Fruits", with: token => token.ChildTags.OfType<Fruit>().ToArray())
                .ConvertingResultUsing(token => token.Tag as Fruit[]);
    
            var fruits = parser.Parse(text);

            foreach (var fruit in fruits)
                Console.WriteLine(fruit.Name + " " + fruit.Color);
        }
    }

and the output will be:

    Apple red
    Lemon yellow
    Grape purple

It may look like a lot of code just to parse a list of fruit, but keep in mind that there are many simplifications that could be made (as with `MakeFruitArray` described above). And moreso, as your parsing needs become more advanced, the amount of parser code relative to other code will grow much smaller (and small grammar changes are easy to make - just modify the grammar). In the end, there's really only three things at play here:

1. A grammar with some named constructs (eg. "Fruit", "Name").

1. Some methods to return values (tags) associated with pieces of grammar.

1. A conversion to get a final object from the parsed result token. 

<br/>
For more details about defining token tags and conversions, see [[Token Processing]].