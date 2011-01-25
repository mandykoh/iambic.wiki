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

Notice that the parser returned from the `ParserCompiler` is of type `Parser<Token>`. This means that the parser parses text and produces a `Token`. Eventually, we want a `Parser<IEnumerable<Fruit>>` - a parser which returns a sequence of `Fruit` objects. However, for now the `Token` will do.

Iambic gives us a way to *tag* particular `Token`s with values. This turns out to be a convenient way to build a fruit collection from tokens.

At this point, our parser doesn't know of any *token tags* - that is, it only knows how to parse text and produce `Tokens`, but not how to tag them. We need to tell it how to tag those tokens with useful data.


<br/>
### Annotating tokens with other objects

We do this by setting up token conversions:

    var parser = ParserCompiler.Compile<List<Fruit>>(grammar)
        .Annotating("Name", with: GetNameOrColor)
        .Annotating("Color", with: GetNameOrColor)
        .Annotating("Fruit", with: token => new Fruit { Name = token[0].Value as string, Color = token[2].Value as string })
        .Annotating("Fruits", with: MakeFruitList);

The calls to `Annotating()` indicate that tokens produced by each of the named rules should be annotated with the value given by the specified annotation. Once an annotation is applied, its value can be found on the annotated token by accessing the `token.Value` property. Child tokens are always annotated before their parents.

For "Name" and "Color", we're asking the parser to call a `GetNameOrColor` method to find the value. We'll see how such a method is defined in a moment. For "Fruits", we're also specifying an annotation method; in this case, `MakeFruitList`.

However, for "Fruit", we've directly specified an annotation using a lambda expression. Note that it defines a delegate which accepts a token and a parsing context, then returns a new `Fruit` object. The new `Fruit` is constructed by setting its name to the first child's value, and the color to the third child's value. From the grammar, we know that a "Fruit" is made up of a "Name" followed by a "Separator" followed by a "Color", so we're taking the "Name" (first child) and the "Color" (third child) values.

We've used an `as string` expression on each of the `Value` properties; how do we know that they are `string`s? The answer is in how we define `GetNameOrColor`:

    static string GetNameOrColor(Token token, ParseContext context)
    {
        return context.MatchedText(token[1]);
    }

The `GetNameOrColor` method returns the string matched by the second child of the token. For both the "Name" and "Color" rules in the grammar, the second child is the text matched by the "Word" rule (the first child is simply the "IgnorableSpace" which we don't care about). Because this method returns a string, tokens matched by both the "Name" and "Color" rules will be annotated with strings. This is why we can be sure that when the "Fruit" annotation is invoked, the "Name" and "Color" children have been annotated with their corresponding string values.

Similarly, when we get to annotating "Fruits", we know that each "Fruit" child has been annotated with its `Fruit` object. We can write the `MakeFruitList` method like so:

    static List<Fruit> MakeFruitList(Token token)
    {
        var fruits = new List<Fruit>();
        fruits.AddRange(token.ChildValues.OfType<Fruit>());
        return fruits;
    }

This method creates a `List<Fruit>` and adds all children of the token which are `Fruit`; we know from the grammar that the last two children of a "Fruits" token will always be "IgnorableSpace" and "EndOfInput", so they will be safely ignored. The rest of the children are annotated with `Fruit` objects (because of the annotation described above), so they'll get added to the list, and then returned.

Why did we choose `List<Fruit>` as the return type for `MakeFruitList`? We could theoretically have used `IEnumerable<Fruit>` or `Fruit[]` or some other collection type instead. The reason is that when we compiled our parser, we specified:

    var parser = ParserCompiler.Compile<List<Fruit>>(grammar)

which gave us a `Parser<List<Fruit>>`, so whatever annotation we define for the root grammar rule "Fruits" must also return a `List<Fruit>`.


<br/>
### Simplifying things

If we'd wanted, we could have simplified things further by compiling the parser with a type of `IEnumerable<Fruit>` instead of `List<Fruit>`. Our `MakeFruitList` could then become:

    static IEnumerable<Fruit> MakeFruitList(Token token)
    {
        return token.ChildValues.OfType<Fruit>();
    }

or even more concisely, by getting rid of `MakeFruitList` altogether and simply registering the conversion with:

    Annotating("Fruits", with: token => token.ChildValues.OfType<Fruit>());

However for explanation's sake, we'll stick with creating a `List<Fruit>` for now.


<br/>
### Conclusion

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
    
    
        static List<Fruit> MakeFruitList(Token token)
        {
            var fruits = new List<Fruit>();
            fruits.AddRange(token.ChildValues.OfType<Fruit>());
            return fruits;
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

            var parser = ParserCompiler.Compile<List<Fruit>>(grammar)
                .Annotating("Name", with: GetNameOrColor)
                .Annotating("Color", with: GetNameOrColor)
                .Annotating("Fruit", with: token => new Fruit { Name = token[0].Value as string, Color = token[2].Value as string })
                .Annotating("Fruits", with: MakeFruitList);
    
            List<Fruit> fruits = parser.Parse(text);

            foreach (var fruit in fruits)
                Console.WriteLine(fruit.Name + " " + fruit.Color);
        }
    }

and the output will be:

    Apple red
    Lemon yellow
    Grape purple

It may look like a lot of code just to parse a list of fruit, but keep in mind that there are many simplifications that could be made (as with `MakeFruitList` described above). And moreso, as your parsing needs become more advanced, the amount of parser code relative to other code will grow much smaller. In the end, there's really only three things at play here:

1. A grammar with some named constructs (eg. "Fruit", "Name")

1. Some methods to return values (annotations) associated with pieces of grammar

1. A way of tying those two things together (ie. calling Parser.Annotating())

<br/>
For more details about defining token annotations, see [[Token Processing]].