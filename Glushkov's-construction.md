### Papers

Glushkov's construction is the core of this compiler. It's an algorithm for assembling automata from regular expressions.

An intuitive presentation can be found in the following papers (which are still work in progress)

- (easier and more intuitive version) [history_and_justification.pdf](/aleksander-mendoza/SolomonoffLib/blob/master/docs/history_and_justification.pdf)

- (old version) [Glushkov's construction for functional subsequential transducers - Aleksander Mendoza](https://www.researchgate.net/publication/343471022_Glushkov's_construction_for_functional_subsequential_transducers)

### Try it yourself!

You can easily experiment with Glushkov's construction on your own. [Download](/aleksander-mendoza/SolomonoffLib/wiki/REPL) and run the REPL
tool. Then create a simple automaton 

```
f = 'a'
```
and visualise it using 
```
/vis f file:f.svg
```
This command will open an SVG in your browser (or whatever tool your system uses for .svg files). This requires installation of [graphviz](https://graphviz.org/) on your system. You need to have `dot` on your `PATH`. If you don't have this tool, you can still export DOT files
and then convert them to SVG manually.
```
/vis f f.dot
```
Notice that prefixing the path with `file:` will result in opening the file in browser. 
Omitting `file:` will still produce the result but you will need to navigate to the right directory and open it manually.
Alternatively you may also print the DOT format directly to the console
```
/vis f stdout
```

### Walkthrough

Glushkov's construction treats every letter in regular expression as a separate state. It's best to show it with a couple examples.
An expression like this one
```
f = 'a'
```
will result in a very simple automaton






