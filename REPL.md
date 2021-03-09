List of contents

- [Getting started](#getting-started)
- [Essential commands](#essential-commands)
- [Essential commands](#essential-commands)

### Getting started

You can download compiler with REPL console from our [release page](/aleksander-mendoza/SolomonoffLib/releases).
Use the following command to run it

```
java -javaagent:solomonoff.jar -jar solomonoff.jar
```
The argument `-javaagent` is optional. It can be omitted but without it, the REPL command `/mem` will not work (details below).

Once started, the REPL can parse Solomonoff code
```
x = 'a':'b'
```
or evaluate commands
```
/commandName commandArgs
```
To see the list of available commands run
```
/?
```
REPL comes with syntax-highlighting out of the box.

![highlighting](./assets/highlighting.png)

It also shows helpful autosuggestions when user hits the tab key. It's an easy way to lookup defined variables, functions or commands.

![completion](./assets/autocompletion.png)



### Essential commands

In order to evaluate a transducer, type
```
/eval x 'a'
'b'
```
Source code may be loaded from any file using
```
/load path/to/some/file.mealy
```
Any transducer `x` can be exported into a binary archive file
```
/export x
```
This will produce `x.star` file. The extension stands for 'Subsequential Transducer ARchive'.
Star files can be loaded using the following command
```
x = import!('x.star')
```
To see a list of all defined variables type
```
/ls
[Σ, ∅, ε, x, .]
```
Similarly a list of all available lazy pipelines can be obtained with
```
/pipes
```
Once defined, a variable cannot be redeclared until it's [consumed](./Linear-logic-and-copy-semantics).
REPL comes with a special command, which allows for cheating this limitation. The `/unset` command removes any variable
```
/unset x
```
or pipeline
```
/unset @x
```
There is also a command that can clear everything at once
```
/unset_all
```
In order to clear all pipelines it's necessary to add
```
/unset_all pipelines
```
Solomonoff's REPL comes with plenty of tools for measuring performance of all expressions.
To lookup size (measured in the number of states) of any transducer, use
```
/size x
```
This command may also be used on pipelines
```
/size @x
```
Because pipeline itself may be composed of multiple automata stacked together, `/size` will print detailed information about
each component as well as their total sum at the end.

While number of states is very helpful, it's often more practical to measure the exact RAM usage. This can be achieved
using
```
/mem x
```
This command only works when java agent is loaded. It requires running the compiler with the `-javaagent` option.
```
java -javaagent:solomonoff.jar  -jar solomonoff.jar
```


### Random samples

### Visualisation


