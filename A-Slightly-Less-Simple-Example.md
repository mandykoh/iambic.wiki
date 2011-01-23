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

    var parser = ParserCompiler.Compile<List<Fruit>>(grammar);

Notice that we use the type parameter `<List<Fruit>>` when compiling the parser. This means that the returned parser will be of type `Parser<List<Fruit>>`, ie. a `Parser` which parses text and produces a `List` of `Fruit`s.

However, at this point, our parser doesn't know of any *token conversions* - that is, it only knows how to parse text and produce `Tokens`, but not how to produce `Fruit`. We need to tell it how to *replace* those tokens with actual data.


<br/>
### Converting tokens to other objects

We do this by setting up token conversions:

    var parser = ParserCompiler.Compile<List<Fruit>>(grammar)
        .Replacing("Name", with: GetNameOrColor)
        .Replacing("Color", with: GetNameOrColor)
        .Replacing("Fruit", with: token => new Fruit { Name = (string)token[0], Color = (string)token[2] })
        .Replacing("Fruits", with: MakeFruitList);

The calls to `Replacing()` indicate that tokens produced by each of the named rules should be replaced by the value given by a conversion. For "Name" and "Color", we're asking the parser to call a `GetNameOrColor` method to find the value. We'll see how such a method is defined in a moment. For "Fruits", we're also specifying a conversion method; in this case, `MakeFruitList`.

However, for "Fruit", we've directly specified a conversion using a lambda expression. Note that it defines a delegate which accepts a token and a parsing context, then returns a new `Fruit` object. The new `Fruit` is constructed by setting its name to the first child of the token, and the color to the third child of the token. From the grammar, we know that a "Fruit" is made up of a "Name" followed by a "Separator" followed by a "Color", so we're taking the "Name" (first child) and the "Color" (third child) values.

We've used an `as string` expression; how do we know that they are `string`s, and why aren't they `Tokens` instead? The answer is in how we define `GetNameOrColor`:

    static string GetNameOrColor(Token token, ParseContext context)
    {
        return context.MatchedText(token.ChildToken(1));
    }

The `GetNameOrColor` conversion method returns the string matched by the second child of the token. For both the "Name" and "Color" rules in the grammar, the second child is the text matched by the "Word" rule (the first child is simply the "IgnorableSpace" which we don't care about). Because this method returns a string, tokens matched by both the "Name" and "Color" rules will be replaced with strings. This is why we can be sure that when the "Fruit" conversion is performed, the "Name" and "Color" children have been replaced with their corresponding string values.

Similarly, when we get to converting "Fruits", we know that each "Fruit" child has been replaced by its `Fruit` object. We can write the `MakeFruitList` method like so:

    static List<Fruit> MakeFruitList(Token token)
    {
        var fruits = new List<Fruit>();
        fruits.AddRange(token.Children.OfType<Fruit>());
        return fruits;
    }

This method creates a `List<Fruit>` and adds all children of the token which are `Fruit`; we know from the grammar that the last two children of a "Fruits" token will always be "IgnorableSpace" and "EndOfInput", so they will be safely ignored. The rest of the children are `Fruit` objects (because of the conversion described above), so they'll get added to the list, and then returned.

Why did we choose `List<Fruit>` as the return type for `MakeFruitList`? We could theoretically have used `IEnumerable<Fruit>` or `Fruit[]` or some other collection type instead. The reason is that when we compiled our parser, we specified:

    var parser = ParserCompiler.Compile<List<Fruit>>(grammar)

which gave us a `Parser<List<Fruit>>`, so whatever conversion we define for the root grammar rule "Fruits" must also return a `List<Fruit>`.


<br/>
### Simplifying things

If we'd wanted, we could have simplified things further by compiling the parser with a type of `IEnumerable<Fruit>` instead of `List<Fruit>`. Our `MakeFruitList` could then become:

    static IEnumerable<Fruit> MakeFruitList(Token token)
    {
        return token.Children.OfType<Fruit>();
    }

or even more concisely, by getting rid of `MakeFruitList` altogether and simply registering the conversion with:

    Replacing("Fruits", with: token => token.Children.OfType<Fruit>());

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
            return context.MatchedText(token.ChildToken(1));
        }
    
    
        static List<Fruit> MakeFruitList(Token token)
        {
            var fruits = new List<Fruit>();
    
            for (var i = 0; i < token.ChildCount - 2; ++i)
                fruits.Add((Fruit)token[i]);
    
            return fruits;
        }
    
    
        public static void Main(string[] args)
        {
            var text =
                @"Apple: red
                  Lemon: yellow
                  Grape: purple";

            var grammar = @"
                Fruits := Fruit* IgnorableSpace EndOfString
                Fruit := Name Separator Color
                Name := IgnorableSpace Word
                Color := IgnorableSpace Word
                Separator := IgnorableSpace ':'
                Word := /[a-zA-Z]+/
                IgnorableSpace := /\s*/
                EndOfString := /$/
            ";

            var parser = ParserCompiler.Compile<List<Fruit>>(grammar)
                .Replacing("Name", with: GetNameOrColor)
                .Replacing("Color", with: GetNameOrColor)
                .Replacing("Fruit", with: token => new Fruit { Name = (string)token[0], Color = (string)token[2] })
                .Replacing("Fruits", with: MakeFruitList);
    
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

1. A grammar with some named constructs (eg. "Fruit")

1. Some methods to turn pieces of grammar into objects and values

1. A way of tying those two things together (ie. calling Parser.Replacing())

<br/>
For more details about defining token conversions, see [[Token Processing]].