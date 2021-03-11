# Welcome to the Solomonoff wiki!

**Solomonoff** is a compiler for transducer regular expressions. What that means is that you can enhance your regular expressions with output.
Instead of 

```
Pattern regex = Pattern.compile("e");
Matcher matcher = regex.matcher("some string here");
String output = matcher.replaceAll("X");
```

you can write

```
ArrayBacked compiler = new ArrayBacked(Config.config()); // initialize the compiler
compiler.parse(CharStreams.fromString("regex = ('e':'X' 1 | :<0> .)*")); // compile regex
String output = compiler.run("regex","some string here"); // executes the regex on some input
```

Solomonoff has a lot more features and allows for much more advanced manipulations than a standard regex engine.
For this reason the language itself is richer. You can define variables, call external functions and perform operations
specific only to transducers.

A transduction tells how a regex should rewrite some input. This is denoted using the `:` operation. For example
`'a':'b'` will match `a` and replace it with `b`.

The most significant feature of Solomonoff is that it can learn transductions from examples of input-output pairs.
For example the expression below
```
regex = ostia!('a':'b', 'aa':'bb', 'aaa':'bbb')
```
uses the OSTIA algorithm to infer the correct transducer. In this case it will notice the pattern and extrapolate it to
unseen cases like `'aaaa':'bbbb'`. You can verify it using the following snippet:

```
ArrayBacked compiler = new ArrayBacked(Config.config()); 
compiler.parse(CharStreams.fromString("regex = ostia!('a':'b', 'aa':'bb', 'aaa':'bbb')")); 
String output = compiler.run("regex","aaaa"); // returns bbbb
```

In order to use Solomonoff you don't need to write any Java code. You may comfortably use our specialised REPL and command-line tool.
**[Download the latest release here](https://github.com/aleksander-mendoza/SolomonoffLib/releases)**. 
Run it using
```
java -jar solomonoff.jar
```
and you should see a REPL console. Type
```
> /?
```
to see list of commands. You may also write code directly
```
> regex = 'a':'b'
```
and evaluate it using
```
> /eval regex 'a'
'b'
```

Solomonoff comes with a sister project - Kolmogorov. While the former is open source and free to use, the latter is a commercial extension.
Kolmogorov has more features, optimisations and advanced machine learning algorithms.



