This introduction is meant to be beginner-friendly. Users who already know basics of automata theory (or who prefer more math-heavy explanations) might want to read [Multitape automata and finite state transducers with lexicographic weights](https://arxiv.org/abs/2007.12940)

List of contents:

- [finite state acceptors](#finite-state-acceptors)
- [partial finite state acceptors](#partial-finite-state-acceptors)
- [nondeterministic finite state acceptors](#nondeterministic-finite-state-acceptors)
- [unambiguous nondeterministic finite state acceptors](#unambiguous-nondeterministic-finite-state-acceptors)
- [prefix closed finite state acceptors](#prefix-closed-finite-state-acceptors)
- [Mealy machines](#mealy-machines)
- [finite state transducers](#finite-state-transducers)
- [Moore machines](#moore-machines)
- [subsequential finite state transducers](#subsequential-finite-state-transducers)
- [nondeterministic finite state transducers](#nondeterministic-transducers)
- [weighted finite state transducers](#weighted-finite-state-transducers)
- [strongly functional finite state transducers](#strongly-functional-transducers)

## Finite state acceptors

This is the simplest model of automaton. They consist of several states, some of which may be accepting.
Below is an example of such automaton.

![f7.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f7.svg)

The state with double border is the accepting (also called 'final') state. 
State 1 has a special incoming transition that seems to be coming out of nowhere. 
Such states are called initial (Solomonoff only allows for one initial state).

Automaton accepts a string if it traces a path starting in the initial state and reaching one of
the accepting states. For example string `a` or `bba` would be accepted, while `b` or `bb` would be rejected.

If you [download](/aleksander-mendoza/SolomonoffLib/wiki/REPL) Solomonoff REPL, you can very easily create such automaton yourself using [AT&T format](/aleksander-mendoza/SolomonoffLib/wiki/REPL#att-format)
```
f = parseATT!('0 1 a', '0 2 b', '1 1 a', '1 0 b', '2 2 a', '2 0 b', '1   ')
``` 
and then visualise it in form of graph with the following command
```
/vis f file:f.svg type=fsa view=ranged
```
This automaton accepts strings like
```
/rand_sample f of_size 10
'a':''
'aaa':''
'bba':''
'aaba':''
'baba':''
'baaba':''
'aaaaba':''
'aabaaa':''
'baabaa':''
'aaabbba':''
'baabaaa':''
```

## Partial finite state acceptors

In the previous example all states had exactly two outgoing transitions (edges), one labelled with `a` and the other with `b`.
Such automata are called deterministic. In this particular case, we say that the automaton reads alphabet consisting of letters `a` and `b`. However, sometime you might want to omit some of the transitions. For example consider deterministic
finite state acceptor like this
```
f = parseATT!('0 1 a', '0 2 b', '1 2 a', '1 0 b', '2 2 a', '2 2 b', '1   ')
```

![f8.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f8.svg)

Once you reach state 0 there is no way to escape it. All transitions outgoing from 0 go back to 0. This state is not accepting.
As a result, once this state is entered, the automaton has no way to ever accept the input, no matter what comes next.
Such peculiar state is called the 'sink'. 

Because the sink state is so useless, it's often easier to omit it altogether. The automaton below is equivalent to
the previous one

![f9.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f9.svg)

except that we omitted the state 0. As you can see, now some of the states do not cover the entire alphabet with their outgoing transitions. The states 3 and 1 are missing `b`, while state 2 is missing `a`.

Automata that cover the alphabet only partially are referred to as 'partial automata'. Notice that this term does not 
actually depend on the automaton itself, but rather on the alphabet. For example, who's to say the the automaton

```
f = parseATT!('0 1 a', '1 0 b', '1   ')
```

![f7.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f7.svg)

isn't partial, because it is missing transitions for `c`? Partiality may change depending on the context of chosen alphabet.




## Nondeterministic finite state acceptors

We can take one step further. Deterministic automata have exactly one outgoing transition per symbol, while partial automata have at most one.
What happens when we allow any number of transitions, even multiple with the same symbol.

```
nonfunc f = parseATT!('0 1 a', '0 1 b', '1 1 a', '1 0 b', '0 0 a', '1 1 b', '1   ')
```

![f10.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f10.svg)

Notice that now, there might be more than one path that accepts a given input string. For example input `aaa`
might be accepted as path `0->1->2->2` or `0->1->1->2` or even `0->2->2->2`. Moreover, the automaton might be 
in multiple states simultaneously. For example after reading `a` it is in both states 0 and 1.

## Unambiguous nondeterministic finite state acceptors

There is one very important property of nondeterministic finite state acceptors.
In order for a string to be accepted, it's enough that there *exists at least one* accepting path.
In the previous example, the path `0->1->1->1` also reads input `aaa` but it does not lead to accepting state. 

The characteristic feature of nondeterminism is that there might be more than one path accepting the same
input string. In certain scenarios such property might be undesirable. For this reason mathematicians
have introduced a special case, called  'unambiguous automata'. They are defined as
nondeterministic automata such that for every input string, there *exists at most one* accepting path.

This definition will be important later when we introduce functional transducers. 

## Prefix-closed finite state acceptors

Prefix-closed automata are a special variant of automata.
They require that the set of accepted strings is prefix-closed. What is means is that,
if for example the string `aaba` is accepted, then all of its prefixes (`aab`, `aa`, `a` and the empty string ``) must
be accepted as well.

A deterministic automaton is prefix-closed only if all of its states are accepting, except for
occasional sink states. Or in other words every state is either accepting or a sink state.

## Mealy machines

It's possible to enhance automata with output. For example consider

```
f = parseATT!('0 1 a 0 x', '0 2 b 0 y', '1 2 a 0 x', '1 0 b 0 x', '2 2 a 0 x', '2 2 b 0 y', '1   ', '0   ', '2   ')
```

![f11.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f11.svg)

Each transition of automaton is labelled using two components. The first one is the input symbol, while the second one is
the output. Note that the input alphabet consists of `a` and `b`, while output alphabet is different and has symbols `x` and `y`.
The two alphabets do not necessarily have to be disjoint though! It's up to the user to decide. 

Automata enhanced with outputs along their edges are called Mealy machines. 
The original definition introduced by George Mealy actually required that the automata
are prefix closed without any sink states. As a result all states of the original Mealy machines
are accepting states and all strings are accepted.
The user would only interested in is the produced output, not whether string is accepted or not.

While there is nothing stopping us from defining prefix-closed automata by making all states 
accepting explicitly, Solomonoff does not enforce it. The user is free to distinguish between 
accepting and non-accepting states.

```
f = parseATT!('0 1 a 0 x', '0 2 b 0 y', '1 2 a 0 x', '1 0 b 0 x', '2 2 a 0 x', '2 2 b 0 y', '1   ')
```

![f12.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f12.svg)

You can visualise Mealy machines yourself by using this command
```
/vis f file:f.svg type=fst view=ranged
```
(note that instead of `type=fsa`, you need to specify `type=fst`)
You can see what strings are accepted and what outputs are generated along the way

```
/rand_sample f of_size 10
'aba':'xxx'
'bba':'yyx'
'aaaa':'xxxx'
'aaba':'xxxx'
'abaa':'xxxx'
'baba':'yyyx'
'aaaaa':'xxxxx'
'aabaa':'xxxxx'
'abaaa':'xxxxx'
'babaa':'yyyxx'
'aaaaaa':'xxxxxx'
'aaabaa':'xxxxxx'
'abaaaa':'xxxxxx'
```

## Finite state transducers

Typically, Mealy machines print exactly one output symbol per transition. This limitation can be lifted.
If we allow for transitions that print strings of arbitrary length then we obtain finite state transducers.

```
f = parseATT!('0 1 a 0 ', '0 2 b 0 yx', '1 1 a 0 xxx', '1 0 b 0 yx', '2 2 a 0 ', '2 0 b 0 ', '1   ')
```

![f13.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f13.svg)

Here are a few examples of accepted inputs and their respective outputs

```
/rand_sample f of_size 10
'aaa':'xxxxxx'
'aba':'yx'
'bba':'yx'
'aaaa':'xxxxxxxxx'
'abaa':'yxxxx'
'bbaa':'yxxxx'
'aabaa':'xxxyxxxx'
'aaaaba':'xxxxxxxxxyx'
'aababaa':'xxxyxyxxxx'
'aababaaa':'xxxyxyxxxxxxx'
```

Interestingly, every finite state acceptor could be seen as a special case of finite state transducer, that just so happens to print empty
strings along every transition. If we take the very first example

```
f = parseATT!('0 1 a', '0 2 b', '1 1 a', '1 0 b', '2 2 a', '2 0 b', '1   ')
``` 

and instead of using `type=fsa` we put `type=fst`

```
/vis f file:f.svg type=fsa view=ranged
```

we obtain the following transducer

![f14.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f14.svg)

## Moore machines

Mealy machines allowed us to extend automata with output. Their approach was based on printing symbols long the transitions.
Moore machines are similar but they print the output from their states. For example

```
f = parseATT!('0 1 a', '0 2 b', '1 1 a', '1 0 b', '2 2 a', '2 0 b', '1   0 x', '0   0 y', '2   0 x')
```

![f15.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f15.svg)

In order to produce such graph you would need to specify `type=moore`

```
/vis f file:f.svg type=moore view=ranged
```

The interesting property of Moore machines is the way they print the output. There are two main approaches.
One is to concatenate the individual symbols together, like it was done for Mealy machines. Solomonoff
however, goes with the second approach, which is to only print the very last symbol.

```
/rand_sample f of_length 2
'':'y'
'a':'x'
'b':'x'
'aa':'x'
'ab':'y'
'ba':'x'
'bb':'y'
```

It is, however, still possible to achieve the results of the first approach. 
Every Moore machine can be transformed into an equivalent Mealy machine.
The only technical detail is that the output for empty string (like `'':'y'`) will be lost.
This is due to the synchronicity of the two models. 

- Mealy machines print their first output after reading the first input - they are asynchronous
- Moore machines print their first output before reading the first input - they are synchronous

A mealy machine obtained by conversion from Moore machine would look as follows

```
f = parseATT!('0 1 a 0 x', '0 2 b 0 x', '1 1 a 0 x', '1 0 b 0 y', '2 2 a 0 x', '2 0 b 0 y', '0   ','1   ','2   ')
```

![f16.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f16.svg)

Notice that the initial output `y` of state 2 is effectively lost.

```
/rand_sample f of_length 2
'':''
'a':'x'
'b':'x'
'aa':'xx'
'ab':'xy'
'ba':'xx'
'bb':'xy'
```

Again, just like in case of Mealy machines, the original definition of Moore machines required them to be prefix-closed
but Solomonoff allows the user to specify any accepting states to their liking.

## Subsequential finite state transducers

The two approaches of both Mealy and Moore machines could be combined. We might define a machine that prints 
output long transitions as well as from its states. This is what's called a subsequential transducer.

```
f = parseATT!('0 1 a 0 x', '0 2 b 0 xx', '1 1 a 0 ', '1 0 b 0 x', '2 2 a 0 y', '2 0 b 0 yy', '1   0', '0   0 y', '2   0 x')
```

![f17.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f17.svg)

In order to produce such a graph, you need to specify `type=subfst`.

The way subsequential machiens work is by concatenating all the outputs produced along the edges and then at the very end
adding the state output right before accepting. The state outputs produced by previous states are not accumulated
or retained in any way, so they do not affect the output of latter states. Below are a few examples.

```
/rand_sample f of_length 2
'':'y'
'a':'x'
'b':'xxx'
'aa':'x'
'ab':'xxy'
'ba':'xxyx'
'bb':'xxyyy'
``` 

Subsequential transducers are not required to be prefix-closed. In fact here is an example
of one that has non-accepting states

```
f = parseATT!('0 1 a 0 x', '0 2 b 0 xx', '1 1 a 0 ', '1 0 b 0 x', '2 2 a 0 y', '2 0 b 0 yy', '0   0 y')
```

![f18.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f18.svg)

A very interesting property of those transducers is that every non-accepting state is just a special case of
accepting state with a very particular kind of subsequential output.

```
f = parseATT!('0 1 a 0 x', '0 2 b 0 xx', '1 1 a 0 ', '1 0 b 0 x', '2 2 a 0 y', '2 0 b 0 yy', '1   0 ∅', '0   0 y', '2   0 ∅')
```

![f19.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f19.svg)

```
/rand_sample f of_length 2
'':'y'
'a':'x'∅
'b':'xx'∅
'aa':'x'∅
'ab':'xxy'
'ba':'xxy'∅
'bb':'xxyyy'
```

The empty set ∅ symbol has a special property. Notice that the output `'ba':'xxy'∅`
has been obtained as a result of concatenation `'xx'`+`'y'`+`∅`. However, concatenating anything
with the empty set produces just another empty set.
```
'xx'+'y'='xxy'
'xxy'+∅=∅
```
It works the same way as 0 would work with multiplication
```
2*3*0=0
```
Analogically concatenation of the empty string with any other string does not change the output
```
'xx'+''='xx'
```
The empty string `''` works just like 1 would work with multiplication
```
2*1=2
```
The concatenation together with some alphabet and the empty set ∅ forms the fundamental building blocks of the so called Kleene algebra (the details of Kleene algebra are out of scope of this introductory material).
However, what's important and beautiful is that any automaton is a special case of subsequential transducer. 
The accepting states of finite state acceptors print `''`, while the non-accepting ones print `∅`.

You can especially see it if, again, you take the very first example

```
f = parseATT!('0 1 a', '0 2 b', '1 1 a', '1 0 b', '2 2 a', '2 0 b', '1   ')
``` 

and instead of using `type=fsa` we put `type=subfst`

```
/vis f file:f.svg type=subfst view=ranged
```

![f20.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f20.svg)


## Nondeterministic transducers

Just like finite state acceptors can be nondeterministic, the exact same extensions could be made for transducers.

A transducer that has exactly one transition per symbol per state is deterministic. Those that have at most one are partial.
That that have any arbitrary number of transitions are nondeterministic. If in addition there is at most one 
accepting path per input string, then the transducer is unambiguous. 

There a certain property that nondeterministic transducer have, which plain acceptors don't. If there are multiple
accepting paths for the same input string, then each of those paths could potentially produce a different output.
If we assume that the nondeterministic transducer always produces the same output (or no output at all) no matter which accepting path
is take, then the transducer is said to be functional. For example

```
nonfunc f = :'x' 'a'|:'y' 'a'
```

![f21.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f21.svg)

is an ambiguous non-functional transducer (there are two accepting paths for `a` and they produce different outputs), whereas this one

```
nonfunc f = :'x' 'a'|:'x' 'a'
```

![f22.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f22.svg)

is ambiguous functional transducer (there are two accepting paths for `a` and they all produce the same output)

Solomonoff by default requires all transducer to be strongly functional. Strong functionality will be explained after introducing
weighted automata but you should just know that neither of the two examples above is strongly functional. 
If Solomonoff detects an automaton that violates strong functionality, it will throw exception. To prevent this default behaviour
the user must explicitly annotate the transducer with `nonfunc` keyword.

## Weighted finite state transducers

Very often, when working with transducer regular expressions ambiguities may arise at every corner. For example consider

```
f = ('a':'a'|'b':'b'|'aba':'x')*
```

The intent of a potential user might be to rewrite every occurrence of `aba` as `x` and leave the rest of string intact.
The above expression would unfortunately fail to compile because it's not functional. The string `aba` could be rewritten as
`x` but there is also an alternative accepting path that produces output `aba`. Wouldn't it be great if we could just 
tell the compiler which path takes precedence over the other? This is exactly what lexicographic weighs are for.

By writing the following code
```
f = ('a':'a'|'b':'b'|'aba':'x' 1)*
```
we assign higher weight `1` to the path going through `'aba':'x'`, while the two remaining alternatives have weight `0` by default.
```
/eval f 'aba'
'x'
```
If we assigned higher weight to the other alternatives then we would obtain different output
```
f = ('a':'a'|'b':'b'|'aba':'x' -1)*
/eval f 'aba'
'aba'
```

To understand how it works in detail it's necessary to look at the structure of automaton. Consider the following example 

```
f = parseATT!('0 1 a 0 x', '0 2 a 0 y', '1 3 b 1', '2 3 b 2', '3   ')
```

![f23.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f23.svg)

There are two paths accepting `ab`. One of them prints `x` and the other `y`. After reading `a` the
automaton enters both states 2 and 3 simultaneously. When the subsequent input symbol in read both of those
states transition to state 1. At this point in a typical nondeterministic automaton, the two outputs would coexist
at state 1 and would both be printed every time the automaton accepts. A functional transducer guarantees that at any
moment there is at most one output associated with every state and no two distinct outputs coexist at the same state.
Weights allow us to prioritise certain transitions over the other. Therefore whenever two states both transition to the same
third state, only the one transitioning over larger weight "wins". This is best illustrated with the following gif

![f24.gif](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f24.gif)

To create similar gifs yourself, use the following command

```
/vis f file:f.gif type=wfst view=ranged input=ab
```

Let's run another experiment and see what happens when the other transition has higher state
```
f = parseATT!('0 1 a 0 x', '0 2 a 0 y', '1 3 b 2', '2 3 b 1', '3   ')
```

![f25.gif](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f25.gif)

The conflicts may also arise when two states simultaneously accept with different outputs.
In order to resolve such ambiguities, each state itself also has weight. Whenever two states accept
simultaneously, only the one with highest weight "wins".

This is the essence of lexicographic weights. At any time step of computation different states "carry" different outputs.
From time to time a conflict may arise when two "currently active" state attempt to jointly transition into a new common state
(or both accept at once).
Then transition (or accepting state) with higher weight "wins" and its output prevails.

If you want to investigate
what output is associate to which state at different time steps you can either create an animated gif or you can take a single
snapshot for a particular input like follows

```
/vis f file:f.svg type=wfst view=ranged input=a
```

Last but not least, note that every automaton could be seen as a special case of weighted automaton with all weights being set to some
neutral values. You can especially see it if, you take the very first example. 

```
f = parseATT!('0 1 a', '0 2 b', '1 1 a', '1 0 b', '2 2 a', '2 0 b', '1   ')
``` 

and instead of using `type=fsa` we put `type=wfsa`

```
/vis f file:f.svg type=wfsa view=ranged
```

![f26.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f26.svg)

In fact, any type could be prefixed with `w`, like `wfst`, `wsubfst`, `wmoore` and so on.

### Strongly functional transducers

Weighted automata allow us to prioritise certain transitions over the other but if two transitions come to the same
state and both have the same weight then ambiguity may still arise. We need to ensure that no conflict could ever arise
in a situation where the weights are equal. A transducer in which all conflicting transitions have distinct weights
is said to be strongly functional. In other words, all ambiguities are always resolved.

Solomonoff always checks strong functionality of all automata. 
