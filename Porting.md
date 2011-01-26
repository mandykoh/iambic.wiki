Parsers can be handy tools to have around if they're simple to integrate. Of course, Iambic is written in C# so it may not be so useful to you if you don't happen to be using some variation of .NET. To that end, porting attempts to other languages/platforms are quite welcome.

Some difficulties in porting Iambic may be:

* **Regex support on the target platform** - The grammar specification language uses regex patterns for convenient matching. The semantics of regex patterns tends to vary from platform to platform, and some platforms may not provide a regex library out of the box. A workaround is to skip regexes altogether and implement the `.` and `[]` matching expressions from [Bryan Ford's original paper on PEGs](http://pdos.csail.mit.edu/~baford/packrat/popl04/) - the expressive power of the parser should be equivalent, just a little less convenient to write.

* **Lack of lambdas/delegates/anonymous functions** - These features are used by Iambic to provide support for tagging and result conversion. These can be substituted for whatever the target language's analogue for function pointers happens to be (eg. anonymous classes implementing an interface in Java versions up to 6).

* **Tokens as value types** - The `Token`s produced by Iambic are value types. This is mostly a memory usage optimisation; with a little thinking, the tokens can be directly converted to reference types (ie. "objects" in Java) with little change in semantics for the parser (it'll just cost more memory, and traversing parse trees may be a little more expensive).

<br/>
If you're considering a port, feel free to contact me (naucera on GitHub) with questions (or just to let me know!).