List of contents

- [Getting started](#getting-started)
- [eval](#eval)
- [eval_tabular](#eval_tabular)
- [load](#load)
- [export](#export)
- [ls](#ls)
- [pipes](#pipes)
- [unset](#unset)
- [unset_all](#unset_all)
- [size](#size)
- [mem](#mem)
- [verbose](#verbose)
- [trace](#trace)
- [rand_sample](#rand_sample)
- [vis](#vis)
- [is_func](#is_func)
- [is_det](#is_det)
- [exit](#exit)
- [slash](#slash)
- [submatch](#submatch)
- [submatch_file](#submatch_file)

### Getting started

You can download compiler with REPL console from our [release page](/aleksander-mendoza/SolomonoffLib/releases).
Alternatively the code can be cloned directly
```
git clone git@github.com:aleksander-mendoza/SolomonoffLib.git
```
and the built using
```
mvn package
# resulting jar is stored in cli/target/cli-VERSION-jar-with-dependencies.jar
```

Use the following command to run the jar

```
java -javaagent:solomonoff.jar -jar solomonoff.jar
```
The argument `-javaagent` is optional. It can be omitted but without it, the REPL command `/mem` will not work (details below).

Solomonoff has several command-line arguments that can be configured.
```
java -javaagent:solomonoff.jar -jar solomonoff.jar
Usage: <main class> [COMMAND]
Commands:
  repl     Open interactive Solomonoff REPL console
  convert  Convert Thrax to Solomonoff
```
In order to open REPL console, it's necessary to specify `repl` at the end of argument list

```
java -javaagent:solomonoff.jar -jar solomonoff.jar repl
```
In order to exit, type `/exit` or press `Ctrl+D`.

The `repl` option itself has several possible flags
```
Usage: <main class> repl [--silent] [-b=<backedBy>] [-e=<exec>] [-f=<file>]
Open interactive Solomonoff REPL console
  -b, --backed-by=<backedBy>
                      array, hash
  -e, --exec=<exec>   execute specific command on start
  -f, --file=<file>   load contents of file
      --silent
```
By specifying `-f` the compiler will load given source code on start-up
```
java -javaagent:solomonoff.jar -jar solomonoff.jar repl -f file.mealy
```
Aside from loading regular expressions, Solomonoff can also execute special REPL commands (these are only available
from console and cannot be added inside `.mealy` source files). The `-e` option can be used to specify a bulk of such commands.
```
java -javaagent:solomonoff.jar -jar solomonoff.jar repl -e '/ls /vis f f.dot /exit'
```
Each command starts with `/`. After executing all of them, REPL starts up and waits for user input. The `/exit` command
prevents such behaviour and instruct Solomonoff to immediately terminate after finishing. Both `-e` and `-f` are optional.
REPL will start just as fine without them.

Once started, the REPL can parse Solomonoff code from console
```
>x = 'a':'b'
```
or evaluate commands
```
/commandName commandArgs
```
To see the list of available commands run
```
>/?
```
REPL comes with syntax-highlighting out of the box.

![highlighting](./assets/highlighting.png)

It also shows helpful autosuggestions when user hits the tab key. It's an easy way to lookup defined variables, functions or commands.

![completion](./assets/autcompletion.png)

Sometimes commands may take long time (especially `/rand_sample`). Some external functions (like `activeLearningFromDataset!()`)
may also occupy significant part of compilation time. Whenever REPL becomes unresponsive, it's possible to early terminate the process by pressing `Ctrl+C`.


Below is a full documentation of all REPL commands

### eval

In order to evaluate a transducer, type
```
>/eval x 'a'
'b'
```

It also applies to lazy pipelines
```
>@f = 'a':'b'
>/eval @x 'a'
'b'
```
The input may be provided in form of unicode strings
```
>f = <1 2 3> :'a'
>/eval f <1 2 3>
'a'
```
Alternatively it's possible to read input from console in a continuous fashion
```
>g = 'abc':'g'
>/eval g stdin
a       <-- type here some input
null    <-- you will see output in the next line
ab
null
abc
g
```
When you're done, press Ctrl+D to finish reading from console.

One last option is to read input from file
```
>g = 'abc':'g'
>/eval g path/to/some/file
```
The output will be printed to console. When writing scripts it might be beneficial to redirect the output somewhere else.
To achieved this, use
```
java -javaagent:solomonoff.jar -jar solomonoff.jar repl -e "/verbose false / f = 'a':'b' /eval f input.txt /exit" > output.txt
```

### eval_tabular

This command works analogically to `/eval`. The only difference is that `/eval` uses hash maps for representing sets of nondeterministic states, whereas `/eval_tabular` uses arrays. It gives performance boost at the expense of RAM usage.

```
>/eval_tabular 1024 x 'some input'
```

The first argument `1024` allows for specifying size of buffer for the output strings. Usually `/eval` would first perform one round of
backtracking to count the lengths of edge outputs and this way it would know exactly how much to allocate. The it would perform second pass
of backtracking to fill that array. `/eval_tabular` tries to work as fast is it is only possible and it only performs one pass of backtracking. Hence the user must specify the expected size of output.

### load


Source code may be loaded from any file using
```
>/load path/to/some/file.mealy
```

### export

Any transducer `x` can be exported into a binary archive file
```
>/export x
```
This will produce `x.star` file. The extension stands for 'Subsequential Transducer ARchive'.
Star files can be loaded using the following command
```
>x = import!('x.star')
```

### ls

To see a list of all defined variables type
```
>/ls
[Σ, ∅, ε, x, .]
```

### pipes

Similarly a list of all available lazy pipelines can be obtained with
```
>/pipes
```

### unset

Once defined, a variable cannot be redeclared until it's [consumed](./Linear-logic-and-copy-semantics).
REPL comes with a special command, which allows for cheating this limitation. The `/unset` command removes any variable
```
>/unset x
```
or pipeline
```
>/unset @x
```

### unset_all

There is also a command that can clear everything at once
```
>/unset_all
```
In order to clear all pipelines it's necessary to add
```
>/unset_all pipelines
```

### size

Solomonoff's REPL comes with plenty of tools for measuring performance of all expressions.
To lookup size (measured in the number of states) of any transducer, use
```
>/size x
```
This command may also be used on pipelines
```
>/size @x
```
Because pipeline itself may be composed of multiple automata stacked together, `/size` will print detailed information about
each component as well as their total sum at the end.

### mem

While number of states is very helpful, it's often more practical to measure the exact RAM usage. This can be achieved
using
```
>/mem x
```
or similarly for pipelines
```
>/mem @x
```
This command only works when java agent is loaded. It requires running the compiler with the `-javaagent` option.
```
java -javaagent:solomonoff.jar  -jar solomonoff.jar
```

### verbose

By default, during evaluation Solomonoff measures time and prints it to console
```
>x = 'a'
Took 6 miliseconds
>/eval x 'a'
Took 5 miliseconds
''
```
This behaviour can be changed using `/verbose` command
```
>/verbose false
>x = 'a'
>/eval x 'a'
''
```
Use `/verbose true` to bring back the default behaviour. It's also possible to query the current state by not providing any value
```
>/verbose
Debug output is silenced
>/verbose true
>/verbose
Debug output is verbose
```

### trace

A command that's helpful during profiling and debugging is `/trace`. It is a tool dedicated  for showing investigating intermediate steps of pipelines.
```
>@p = 'a':'b' ; 'b':'c' ; @reverse!() ; 'c':'d'
>/trace @p 'a'
1:5:['b']
1:15:['c']
1:39:['d']
'd'
```

### rand_sample

There is a command dedicated to generating examples of strings matching given regular expression.
For example
```
>x = ('a':'b')*
>/rand_sample x of_size 10
'a':'b'
'aa':'bb'
'aaa':'bbb'
'aaaa':'bbbb'
'aaaaa':'bbbbb'
'aaaaaaa':'bbbbbbb'
'aaaaaaaaaaaaa':'bbbbbbbbbbbbb'
'aaaaaaaaaaaaaa':'bbbbbbbbbbbbbb'
'aaaaaaaaaaaaaaa':'bbbbbbbbbbbbbbb'
'aaaaaaaaaaaaaaaaa':'bbbbbbbbbbbbbbbbb'
'aaaaaaaaaaaaaaaaaa':'bbbbbbbbbbbbbbbbbb'
```
The `/rand_sample` command randomly generates a sample of strings belonging to an expression along with their respective outputs.
The generation could in principle go into infinity. Therefore it's necessary to specify some halting condition.
`/rand_sample x of_size n` sets a bound on the number of generated examples. There will be at most `n` of them. Due to randomness
it's also possible for the number to be less than that. Every invocation of `/rand_sample` may result in a different outcome.
Another possibility is to bound the sample by maximal length of strings.
```
>y = ('a'|'b')*
>/rand_sample y of_length 3
'':''
'a':''
'b':''
'aa':''
'ab':''
'ba':''
'bb':''
'aaa':''
'aab':''
'aba':''
'abb':''
'baa':''
'bab':''
'bba':''
'bbb':''
```
If the bounds are too high, generation may take very long time. It's possible to terminate early by pressing `Ctrl+C`.
It's important to keep in mind that the bounds do not guarantee halting. In some pessimistic cases, generation might get stuck in a loop.
This is especially true when automaton is not 'trim', meaning that it has some state that is a dead-end and has no path leading to accepting state. In normal circumstances Solomonoff guarantees all automata to always be trim. It's possible to cheat this guarantee with functions like 
[parseATT]!(./External-functions#parseATT).

Another feature that facilitates debugging automata is the `/vis` function. It allows for visualising the graphs of transducers.
A galore of examples has been presented in [Type of automata](./Types-of-automata), [Glushkov's construction](./Glushkov's-construction) and even [Symbolic automata](./Symbolic-automata-and-ranges#ranged-automata-in-solomonoff).
There are two arguments that are always necessary

### vis

```
/vis transducerName outputFile
```
The `transducerName` argument is self-explanatory. Output destination could be path to file ending with one of the supported extensions
`.svg` (vector graphics image), `.png` (raster graphics image), `.gif` (animation), `.dot` (graphviz format).
The path to the file might be prefixed with `file:`. Doing so will instruct Solomonoff to automatically open the file using the default application associated with given extension. On certain operating systems this may not work.
Moreover the file formats `.svg`, `.png` and `.gif` may fail if graphviz is not installed on the computer and `dot` is not on the system PATH. On OSX it can be obtained via
[homebrew](https://formulae.brew.sh/formula/graphviz) `brew install graphviz`. Many Linux distros also have their respective packages.
On Windows it might be necessary to install it manually and then add `dot` to system path (compiler was never tested on Windows).

Aside from choosing file path as `outputFile`, there is one more possibility. By writing `stdout` as in
```
/vis transducerName stdout
```
the graph of automaton in DOT format will be printed to console. It's then easy to copy it and paste to tools like [graphviz online](https://dreampuf.github.io/GraphvizOnline/)

During visualisation its possible to specify the [type of automaton](./Types-of-automata). For example
```
/vis transducerName outputFile type=fsa
```
can be used to print the automaton as a simple finite state acceptor. This hides all the weights and outputs from the view.
Below is a full table of all the possible views and their effects.
<table>
<thead>
  <tr>
    <th>automaton type</th>
    <th>show location</th>
    <th>show weights</th>
    <th>show transition outputs</th>
    <th>show state outputs</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>fsa</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>moore</td>
    <td></td>
    <td></td>
    <td></td>
    <td>yes</td>
  </tr>
  <tr>
    <td>fst</td>
    <td></td>
    <td></td>
    <td>yes</td>
    <td></td>
  </tr>
  <tr>
    <td>subfst</td>
    <td></td>
    <td></td>
    <td>yes</td>
    <td>yes</td>
  </tr>
  <tr>
    <td>wfsa</td>
    <td></td>
    <td>yes</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>wmoore</td>
    <td></td>
    <td>yes</td>
    <td></td>
    <td>yes</td>
  </tr>
  <tr>
    <td>wfst</td>
    <td></td>
    <td>yes</td>
    <td>yes</td>
    <td></td>
  </tr>
  <tr>
    <td>wsubfst</td>
    <td></td>
    <td>yes</td>
    <td>yes</td>
    <td>yes</td>
  </tr>
  <tr>
    <td>lfsa</td>
    <td>yes</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>lmoore</td>
    <td>yes</td>
    <td></td>
    <td></td>
    <td>yes</td>
  </tr>
  <tr>
    <td>lfst</td>
    <td>yes</td>
    <td></td>
    <td>yes</td>
    <td></td>
  </tr>
  <tr>
    <td>lsubfst</td>
    <td>yes</td>
    <td></td>
    <td>yes</td>
    <td>yes</td>
  </tr>
  <tr>
    <td>lwfsa</td>
    <td>yes</td>
    <td>yes</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>lwmoore</td>
    <td>yes</td>
    <td>yes</td>
    <td></td>
    <td>yes</td>
  </tr>
  <tr>
    <td>lwfst</td>
    <td>yes</td>
    <td>yes</td>
    <td>yes</td>
    <td></td>
  </tr>
  <tr>
    <td>lwsubfst</td>
    <td>yes</td>
    <td>yes</td>
    <td>yes</td>
    <td>yes</td>
  </tr>
</tbody>
</table>
The `l` prefix causes `/vis` to show location of each state. This is the text line and column, where the state originates from in the source code.

Every transducer can be either visualised as its [intermediate partial graph](./Glushkov's-construction) or as the optimised [ranged graph](./Symbolic-automata-and-ranges). The argument `view=` is used to specify exactly that.
```
/vis transducerName outputFile view=intermediate
/vis transducerName outputFile view=ranged
```

Visualisation may be used to show the exact state of computation that the automaton would find itself in, if it read a particular input.
This can be specified using
```
/vis transducerName outputFile input=abc
```
When the `input=` is given, then `/vis` will annotate every state with ∅ if automaton could not reach it. If the state was reached, then it will be annotated with the output string that it has accumulated along the way. Due to nondeterminism, several states might be active at once.

If the `input=` is provided and the output format is `.gif` then `/vis` will produce the entire animation that shows consecutive steps of computation.

### is_func

By default Solomonoff requires all transducers to be functional. This check can be inhibited by specifying `nonfunc` like
```
nonfunc f = 'a':'b' | 'a':'c'
```
If at any point in the future, the user changes their mind and decides to check functionality, there is no need to redeclare the entire function. It's enough to run this check explicitly using
```
>/is_func f
```

### is_det

This function check whether automaton is deterministic. This is handy for checking whether expression could be used as a type.
```
>/is_det f
```

### exit

Causes REPL to terminate.

### slash

This command does nothing but waits for source code.
For example
```
>/ f = 'a'
```
is equivalent to
```
>f = 'a'
```
Mind the space between `/` and `f`! Without it REPL would parse it as command `/f`, which does not exist!

This simple command is handy for writing Solomonoff scripts that don't require user interaction. For example
```
java -javaagent:solomonoff.jar -jar solomonoff.jar repl -e '/ f = 'a' /vis f f.svg /exit'
```
would produce picture of automaton and it could be run as a standalone script.


### submatch

```
>/submatch transducerName groupIndex inputString
```

This command implements efficient submatch extraction. More details explaining the mechanism of submatch extraction can be found
[here](./Lazy-operations#submatches). The `groupIndex` is the index of specific subgroup denoted with curly braces like `1{}`, `2{}` etc.
For example

```
>f = (. | 1{ '(' 2 (:<0> . )* ')' } 2 )*
>//the above regular expression detects strings enclosed in brackets (but no nesting is allowed)
>/submatch f 1 'adefe(hello)kgergk( )regerg(world)fref'
'hello world'
```
The curly braces are a syntactic sugar for printing special markers.
```
>/eval f 'adefe(hello)kgergk( )regerg(world)fref'
<4294967294 104 101 108 108 111 4294967294 4294967294 32 4294967294 4294967294 119 111 114 108 100 4294967294>
```
In this case there is only one subgroup, hence there is only one marker `4294967294`. 
The above output `<4294967294 104 101 108 108 111 4294967294 4294967294 32 4294967294 4294967294 119 111 114 108 100 4294967294>`
encodes the following string `<4294967294> 'hello' <4294967294> <4294967294> ' ' <4294967294> <4294967294> 'world' <4294967294>`.
The marker `<4294967294>` works like brackets. What `/submatch` essentially does is finding all strings between those markers.
For example consider
```
>f = (:<0> . | 1{ '(' 2 (:<0> . )* ')' } 2 )*
>/eval f 'adefe(hello)kgergk( )regerg(world)fref'
<97 100 101 102 101 4294967294 104 101 108 108 111 4294967294 107 103 101 114 103 107 4294967294 32 4294967294 114 101 103 101 114 103 4294967294 119 111 114 108 100 4294967294 102 114 101 102>
```
The returned string is equivalent to 
```
'adefe' <4294967294> 'hello' <4294967294> 'kgergk' <4294967294> ' ' <4294967294> 'regerg' <4294967294> 'world' <4294967294> 'fref'
```
The first `<4294967294>` should be interpreted like an opening bracket, the next one would be the corresponding closing bracket
and then the next one would be another opening bracket and so on. All submatches for a particular group are contained inside such brackets.
The `/submatch` command parses such brackets and collects strings between them. It could be equivalently expressed using manually
composed submatch extractor
```
>f = (:<0> . | 1{ '(' 2 (:<0> . )* ')' } 2 )*
>extractor = ( . | <4294967294> 2 (:<0> . )* <4294967294> 2 )*
>@submatcher = f ; extractor
>/trace @submatcher 'adefe(hello)kgergk( )regerg(world)fref'
1:14:[<97 100 101 102 101 4294967294 104 101 108 108 111 4294967294 107 103 101 114 103 107 4294967294 32 4294967294 114 101 103 101 114 103 4294967294 119 111 114 108 100 4294967294 102 114 101 102>]
1:18:['hello world']
'hello world'
```
The only reason why `/submatch` exists as a command is because its implementations is specifically optimised for this task.
The manually composed submatcher works by first producing the full string with `<4294967294>` and then running it though `extractor`.
This might be less efficient when the input string has thousands or millions of symbols. By using `/submatch` we can achieve a significant performance boost because it skips the intermediate step of producing annotated string. Instead it only collects the relevant enclosed submatches. The same holds true for `{ 1 -> regex }` notation used by [lazy pipelines](./Lazy-operations#submatches).

### submatch_file

```
/submatch_file transducerName groupIndex filePath
```

This command works the same way as `/submatch` but instead of taking input string from console, it reads consecutive lines from a given file.
Every single line is matched against the expression individually. For example
```
> f = ( . | 1{ identity![[a-zA-Z] [a-zA-Z0-9]1* '://' <[1-31 33-46 48-1024]>1+('/'<[1-31 33-1024]>1*)2?] } 1)*
>/submatch_file f 1 howto.txt
ftp://sunsite.unc.edu/pub/Linux/docs/HOWTO/.
http://sunsite.unc.edu/mdw/HOWTO/Kernel-HOWTO.html>
http://www.cs.unc.edu/~martin/3dfx.html
http://website.lineone.net/~brichardson/linux/4mb_laptops/.
```




