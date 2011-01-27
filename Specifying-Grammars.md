h2. Basics

Iambic grammars are simply strings written in a built-in grammar specification syntax, which is based on the "Parsing Expression Grammar":http://pdos.csail.mit.edu/~baford/packrat/popl04/ formalism.


h2. Syntax Rules

* The starting parse rule is always the first rule specified. This means the first rule also defines the root of the parse tree.

* Line breaks are not needed between grammar rules.

* Literal text strings inside single quotes (') are treated as literals matching against the input string exactly.

* Embedded apostrophes can be escaped using a backslash, and two backslashes represents a single backslash.

* Text strings inside forward slashes ('/') are compiled as regular expressions using System.Text.RegularExpressions, and match when the regular expressions match. Embedded forward slashes in regexes can be escaped using a backslash, and two backslashes matches a single backslash in the text.

* Text inside curly braces ('{' and '}'), which must be alphanumeric or the underscore character ('_'), are treated as names of custom matchers to be invoked to match the text. Custom matchers are specified upon creating a parser, and must be supplied if they are referenced in the grammar.

* Extra whitespace is ignored, and rules do not need to be separated by line breaks.

* Comments may be inserted in the grammar using either single line (//) style comments (which extend from the // to the end of the line), or C-style /* */ block comments.

* Parentheses '()' can be used to group parse expressions for precedence.


h2. Grammar Constructs

Iambic uses the following standard PEG constructs:

|_.Construct|_.Syntax|_.Description|
|*Sequence*|e1 e2|Matches the first expression against the input string, followed by the second expression. No input is consumed unless the entire sequence matches.|
|*Ordered Choice*|e1 &#124;&#124; e2|Matches the first expression against the input string, then attempting to match the second expression only if the first fails to match.|
|*Optionality*|e?|Optionally matches the expression against the input string. No token is produced if the expression doesn't match.|
|*Zero-Or-More*|e*|Matches the expression against the input string zero or more times.  No token is produced if the expression doesn't match at least once.|
|*One-Or-More*|e+|Matches the expression against the input string one or more times.|
|*Match Predicate*|&e|Matches the expression against the input string, returning a successful match if the expression matches but consuming no input.|
|*Not-Match Predicate*|!e|Matches the expression against the input string, returning a successful match only if the expression doesn't match, and consuming no input.|


h2. Tokenisation

For details about how grammar expressions produce tokens, please see [[Token Processing]].


h2. Examples

Matching a literal string:

pre. HelloWorld := 'Hello, World!'    // Matches "Hello, World!"

Apostrophes can be escaped with a backslash (<code>\</code>), and backslashes are escaped with a double backslash (<code>\\</code>):

pre. BobsParser := 'Bob\'s parser'    // Matches "Bob's parser"

Matching a regex pattern (using <code>System.Text.RegularExpressions</code> syntax):

pre. ABCs := /a*b*c*/    // Matches any a's followed by b's followed by c's

Forward slashes can be escaped with a backslash (<code>\</code>), and backslashes are escaped with a double backslash (<code>\\</code>):

pre. BlackOrWhite := /Black\/White/    // Matches "Black/White"

Expressions in a sequence are matched one after another:

pre. QuickFox := 'Quick' 'Brown' 'Fox'    // Matches "QuickBrownFox"

Quantifiers can be used to match an expression optionally (<code>?</code>), to match it any number of times (<code>*</code>), and to match it one or more times (<code>+</code>):

pre. Number := '-'? /[0-9]+/    // Matches any digits preceded by an optional negative sign, eg. "123" or "-8"
Arrow := '='+ '>'          // Matches one or more = signs followed by a >, eg. "=>" or "=====>"

Parentheses group expressions together so that quantifiers and other operators affect the whole group:

pre. NumberList := /[0-9]+/ (',' /[0-9]+/)*    // Matches a number followed by any number of comma-number pairs, eg. "1,2,3"

The ordered choice (<code>||</code>) operator creates an alternation - a match of one expression out of a few possibilities:

pre. Vegetable := 'Cauliflower' || 'Broccoli' || 'Asparagus'    // Matches one of "Cauliflower", "Broccoli" or "Asparagus"

Ordered choices are, as their name implies, ordered - they match the first expression from left to right. This is different to other traditional formalisms, and the reason why PEGs are non-ambiguous:

pre. Vegetable := 'Pea' || 'Peanut'    // Can never match "Peanut", because "Pea" will always match first

A grammar to match basic arithmetic expressions:

pre. Expression := Sum
       Sum := Product (('+' || '-') Product)*
   Product := Value (('*' || '/') Value)*
     Value := /[0-9]+/ || '(' Expression ')'


h2. Formal Grammar

Iambic's grammar specification syntax is self-describing (ie. it parses itself), and looks like this:

pre.       Grammar := (Ignorable? Definition+ EndOfInput)
   Definition := (Identifier ASSIGN Expression)
   Expression := (OrderedChoice || Sequence)
OrderedChoice := (Sequence (OR Sequence)+)
     Sequence := Prefix+
       Prefix := ((AND || NOT)? Suffix)
       Suffix := (Primary (QUESTION || STAR || PLUS)?)
      Primary := ((Identifier !ASSIGN) || (OPEN Expression CLOSE) || Literal)
   Identifier := (/\w+/ Ignorable?)
      Literal := (BasicLiteral || RegexLiteral || CustomMatcher)
 BasicLiteral := (/'(\\\\|\\'|[^'])*'/ Ignorable?)
 RegexLiteral := (/\/(\\\\|\\\/|[^\/])*\// Ignorable?)
CustomMatcher := (/\{\w+\}/ Ignorable?)
   EndOfInput := /$/
       ASSIGN := (':=' Ignorable?)
           OR := ('||' Ignorable?)
          AND := ('&' Ignorable?)
          NOT := ('!' Ignorable?)
     QUESTION := ('?' Ignorable?)
         STAR := ('*' Ignorable?)
         PLUS := ('+' Ignorable?)
         OPEN := ('(' Ignorable?)
        CLOSE := (')' Ignorable?)
    Ignorable := (Spacing || LineComment || BlockComment)+
      Spacing := /\s+/
  LineComment := ('//' (!EndOfLine /./)* EndOfLine)
 BlockComment := ('/*' (!'*/' /./)* '*/')
    EndOfLine := (/\r?\n/ || EndOfInput)

(In fact, Iambic uses a parser which exactly matches this for generating parsers from grammars.)
