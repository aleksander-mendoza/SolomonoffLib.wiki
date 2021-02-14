# Welcome to the SolomonoffLib wiki!

**Solomonoff** is a compiler for transducer regular expressions. What that means is that you can enhance your regular expressions with output.
Instead of 

```
Pattern regex = Pattern.compile("a");
Matcher matcher = regex.matcher("some string here");
String output = matcher.replaceAll("e","b");
```

you can write

```
ArrayBacked compiler = new ArrayBacked(Config.config()); // initialize the compiler
compiler.parse(CharStreams.fromString("regex = ('e':'b' 1 | :<0> .)*")); // compile regex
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


# Details

**This project focuses on research in the field of automata theory and inductive inference**. While many existing libraries already provide support for general purpose automata and implement various related algorithms, this project takes a slightly different approach. The primary tool for working with the library, is through doman specific language of regular expressions. Most of the things can be done without writing even a single line of Java code. 

**Compilation of regular expressions is very efficient** thanks to Glshkov's construction. Hence all operations of concatenation, union, Kleene closure (including `*`, `+`, `?`) are constant-time operations. Moreover, the automata will have only as many states as there are symbols in regular expression. 

**All automata are nondeterministic functional** subsequential  weighted transducers. 
The primary semiring of weights is arctic lexicographic semiring (more options will come in the future). Compiler always enforces functionality (that is, at most one output can be printed for each input) through an efficient transducer squaring algorithm (time complexity is quadratic). Moreover, all transitions are ranged - that is they don't accept just a single symbol but instead they span entire ranges of symbols. Therefore expressions like `.` translate to just one single transition. Glushkov's construction gives us a guarantee that there are only as many transitions as there are symbols in regular epxression (each range `[a-z]` counts as one). 

**All regular expressions are strongly typed**. The type system is polymorpic and (unlike in most Turing-complete languages), the typechecking is not done through unification algorithm, but rather the language inclusion. All types are regular expressions themselves as well, although it is required that they are deterministic (that is, the automaton produced with Glushkov's construction is deterministic). This way, language inclusion can be checked by performing product of automata (quadratic time-complexity). In some places (explained below) also nondeterministic language inclusion is checked, but unfortunately it can only be done with subset construction (exponential time complexity). Hence, user is advised to use nondeterministic typechecking only when absolutely necessary. 

**All automata are very small** thanks to <ins>nondeterministic pseudo-minimisation</ins>! 
Unlike most other libraries that implement minimisation through construction of minimal DFA, 
here we actually perform pseduo-minimisation on nondeterministic transducers. 
The algorithm uses heuristics inspired by Brzozowski's construction and Kameda-Weiner's 
NFA minimisation. Unfortunately performing full minimisation on NFA is a hard problem, 
which requires exponential complexity. Our algorithm is O(n log n) on average 
(and O(n^2 log n) in a very unlikely pessimistic case) and 
attempts to reduce size of automaton as much as possible, 
without actually searching for the smallest one. 
Note that not finding the smallest nondeterministic transducer, 
should not be a problem, because the NFA are often much smaller than even the smallest DFA. 
Moreover, thanks to glushkov's construction, all compiled automata are often in practice 
smaller than minimal DFA even without pseudo-minimisating them.

**Evaluation is very efficient** thanks to guarantees of lexicographic weights. 
In pessimistic case evaluation is quadratic, but after performing pseudo-minimisation, 
it is in practice often close to being linear (optimistic case being deterministic automata, 
whose evaluation has linear time complexity).  

**Transducer composition is lazy** because otherwise it would pose the danger of exponentially exploding size of automata (composition of two transducers is quadratic, but if composition is used multiple times in a regular expression then, that would lead to exponential number of states in worst case).
However, making composition lazy has some advantages - this compiler allows for invoking external functions written in Java. Hence you can ad-hoc mix regular expressions with custom Java functions. If really necessary, there is also a function for explicitly performing composition in non-lazy manner, but it should be used with caution and only applied when automata are reasonably small.

**External functions** can be called to add even more features. For instance, instead of making `import some.other.module` a keyword (like in most other languages), here `import!('some/other/module.mealy')` is an external function. It's possible to read automata in various formats such as AT\&T, DOT and compressed binary.

**Inductive inference/machine learning** can be extensively used with ease. At the moment all inference functions are provided by LearnLib (Solomonoff is compatible with LearnLib and AutomataLib). More algorithms, specific to transducers will be added soon. 

**Solomonoff implementation is small and generic**. It takes up roughly 10-15 classes and many algrithms are written in a clean reusable manner. Because the main way of interaction with the library is via its domain specific language, most of the underlying implementation is free to be changed and reworked in drastic ways at any time. The Java API accessible to end-users is very minimalist just like Java's `Pattern.compile` (you don't see things like `Pattern.union` or `Pattern.kleeneClosure`). This means that our library has a lot more room for refactoring, simplyfing and optimising the implementation.  

**The primary philosophy used in implementing this library** is the top-down approach and features are added conservatively in a well thought-through manner. No features will be added ad-hoc. Everything is meant to fit well together and follow some greater design strategy. For comparision, consider the difference between OpenFst and Solomonoff.

**For embedded systems** Java might not be the ideal language of choice, hence we (will soon) provide C backend. The compiler itself will remain written purely in Java, but there will be alternative C runtime capable of running all automata as well. Moreover, for places where resources are really tight, Solomonoff will offer direct compilation of transtucers into C code (similarly to how Flex and Bison or other parser generators work, except that Solomonoff will generate transducers instead of parsers). 

**Compilation of UNIX regexes and Thrax grammars** will be soon supported as well. By supporting UNIX, Solomonoff will try to compete with Google's RE2 as well. All this will be done with active learning. This approach has numerous advantages. 

- First there is no need to explicitly write and converters. You only give Solomonoff some Java function that is of type `String someFunction(String input){...}` and Solomonoff will treat it as oracle for grammatical inference. For example `someFunction` might call `input.replaceAll("some|complicated(regex)*","substitution")` (even multiple times) and Solomonoff will learn and produce some transducer. This way lookahead's and lookbehind's will be supported (so it can do more than Google's RE2 library). 
- Second it will not only convert but also hugely optimise all regexes. 
- Third it will be very generic. It could in fact learn any Java function, as long as it's functionality can be expressed by a transducer (context free or context sensitive transductions are not supported). Hence Solomonoff might be a perfect tool for simplify your ancient codebase of spaghetti regexes, written by "some guy who no longer works here". 



Summary of features:

* Various types of automata
    * acceptors (DFA & NFA)
    * transducers 
        * subsequential
        * deterministic
        * nondeterministic
        * functional
    * symbolic automata
        * ranged automata
    * weighted automata
        * arctic lexicographic semiring
* Glushkov's construction
    * union
    * concatenation
    * Kleene closure
    * ranges of symbols
    * transducer outputs
    * lexicographic weights
    * external operations
        * transducer composition
        * transducer inversion
        * importing from binary files
        * building from dictionaries
        * weight readjustments
        * clearing transducer output
        * Nondeterministic pseudo-minimisation
        * Powerset construction
* Type system of regular expressions
    * Language subset test
* Inductive inference
    * RPNI
    * RPNI for Mealy machines
    * RPNI EDSM
    * RPNI DLM
    * OSTIA
    * OSTIA-C
* Lazy evaluation
    * Lazy composition
    * Lazy union
    * Lazy concatenation
    * External lazy functions
* visualization
    * Export graphs in DOT format
    * Show automaton in GUI window 