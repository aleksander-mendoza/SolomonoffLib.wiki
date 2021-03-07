### Papers

Glushkov's construction is the core of this compiler. It's an algorithm for assembling automata from regular expressions.

A rigorous presentation can be found in the following papers (which are still work in progress)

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
A very handy command is the
```
/unset f
```
which allows you to erase and later redefine the automaton.

### Walkthrough

Glushkov's construction treats every letter in regular expression as a separate state. It's best to show it with a couple examples.
An expression like this one
```
f = 'a'
```
will result in a very simple automaton

![f1.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f1.svg)

Solomonoff uses a very efficient data structure to store intermediate results of compilation.
Each automaton is represented in form of singly-linked graph enhanced with partial edges.
A partial edge is not required to have source or target. Every state can have multiple incoming partial edges.
For example the automaton below has 3, one for each symbol in the range

```
f = [abc]
```

![f27.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f27.svg)

Every state may have at most one outgoing partial edge. This edge directly represent the [subsequential](/aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#subsequential-finite-state-transducers) output
of the state. For example

```
f = [abc]:'x'
```

![f28.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f28.svg)

Here the output `:'x'` represents an outgoing transition that has no target state.

The partial incoming transitions have input labels, whereas partial outgoing transitions do not.
Both kinds of partial transition may have weights and outputs.

An outgoing edge of one graph can be connected to an incoming edge of another.
Such operation produces a "full" edge, which has both source and target state.
The [output](/aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#finite-state-transducers) string of such edge is the concatenation of the output from
outgoing edge with incoming one. The [weight](/aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#weighted-finite-state-transducers) of full edge 
is the sum of weights of the two partial edges. The input label is
taken from incoming edge (outgoing edges do not have input labels).
For example consider the two expressions
```
f = 5 :'v' 'b':'y' 3
g = 20 :'u' 'a':'x' 10 
```
Their respective graphs would look like this

![f29.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f29.svg)

We could concatenate both of those expressions
```
f = 5 :'v' 'b':'y' 3 20 :'u' 'a':'x' 10 
```
and obtain
![f30.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f30.svg)

Notice that the first state is no longer accepting, because it's outgoing edge was connected to the incoming edge
of the second graph and as a result state 0 lost all it's outgoing edges. Remember that the outgoing edge directly corresponds to
the states' [subsequential](/aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#subsequential-finite-state-transducers) output.

Let's see what would happen if the order was changed

```
f = 20 :'u' 'a':'x' 10  5 :'v' 'b':'y' 3 
```
![f31.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f31.svg)

Notice that the numbering of states has changed. That's because the states do not have any numbering assigned to them by default.
If the topology of graph changes, the numbering might change too. In fact, it's largely unpredictable. The graphs are
"decentralised". For example look at this graph again

![f29.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f29.svg)

Is it one graph with two disconnected components? Or perhaps these are two separate graphs? Who's to decide? For this reason
we say that linked graphs do not have a well defined set of states. 

Solomonoff goes with the approach of only storing an array of partial edges. Whatever state is reachable from those edges is considered to be
part of the graph. When union of two automata performed, the two arrays are joined. This is a constant-time operation in the sense that it does not depend on the number of states in the automaton. It only depends on the number of incoming and outgoing partial edges (which in practice is a relatively small number).

If we perform union
```
f = 5 :'v' 'b':'y' 3 | 20 :'u' 'a':'x' 10 
```
we obtain the familiar graph

![f29.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f29.svg)

but this time Solomonoff holds the two incoming edges in one joint array. As a result this is one graph with two disconnected
components, rather than two separate graphs. 

Aside from partial incoming (no source state) and partial outgoing (no target state) edges there is also a third type of partial
edges, called the 'epsilon edge'. It neither has any source nor target state. There could be at most one such edge in the entire graph.
The simplest example would be

```
f = :'x'
```

![f32.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f32.svg)

Two epsilon edges can be connected together and the outcome of suh operation is just another epsilon edge.
For example if we concatenate `:'x'` with `:'y'` we obtain an epsilon edge labelled with `:'xy'`. An even
more complex example might look like this

```
f = 1 :'x' '' 20 :'' :'y' 300
```

![f32.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f33.svg)

The above epsilon edge is a result of concatenating 7 other edges corresponding to respectively `1`, `:'x'`, `''`, `20`, `:''`, `:'y'` and `300`. 

Epsilon edges can also be connected with incoming partial edges, yielding another incoming edge. Analogically for outgoing edges.
For example take a minute to ponder what happens in the cases below

```
f = ('a':'x' 1 | '':'y' 20) :'z' 300 'b'
```

![f34.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f34.svg)


```
f = 'b' :'z' 300 ('a':'x' 1 | '':'y' 20) 
```

![f35.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f35.svg)


The epsilon edge could function either as incoming edge or as outgoing edge depending on whether it's on the left or right side of
concatenation.

Some operations may also cause the outgoing edges to be connected with the incoming edges of the exact same graph. For example take the
`+` operation which allows for repeating a pattern one or more times.

```
f = 4000 (1 :'x' 'a' :'y'20 )+ 300
```

![f36.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f36.svg)

The Kleene closure operation `*` works very much like `+` but it additionally introduces an epsilon edge (because empty string may also match the expression) 

```
f = 4000 (1 :'x' 'a' :'y'20 )* 300
```

![f37.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f37.svg)

The operation `x?` is merely a syntactic sugar for `x | ''`. The three operations of Kleene closure, concatenation and union are the fundamental building blocks of Glushkov's construction. The reader is encouraged to experiment with even more complex examples on their own.

In order to fully understand the mechanism of compilation there remains one last detail to be uncovered. How do such partial graphs compute?
The answer is simple - they don't. At least not in their current form. Solomonoff uses the partial graphs as a mutable data structure for
assembling automata. Almost all mutations on it can be performed as `O(1)` operations. The execution of such graphs would not be nearly as
efficient. Hence Solomonoff converts them to executable and immutable data structures. You can visualise them by specifying `view=ranged` (the default is `view=intermediate`). Let's take the very first example again

```
f = 'a'
```

and this time visualise it using 

```
/vis f file:f.svg type=wsubfst view=ranged
```

![f38.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f38.svg)

You could notice that a new state has appeared that wasn't there before. Indeed, thee incoming partial edges are implicitly assumed to be the
full edges outgoing from the initial state. Similarly, the unique epsilon edge corresponds to the subsequential output of initial state.
This implies that the size of automaton is always equal to the total number of input symbols occurring in the regular expression plus one initial state. This state is not physically stored in computers memory but rather it's logically implied by the algorithms. When Solomonoff
assembles the automaton into its executable form it adds this state, effectively erasing all partial incoming edges and the epsilon edge. 
All partial outgoing edges are also removed and inserted as state's subsequential output instead. Hence in the end all partial edges are
erased.


The process of assembling executable automata does actually more than just collapsing partial edges. It also sorts and optimises all ranged edges but this will be introduced and explained later.









 








