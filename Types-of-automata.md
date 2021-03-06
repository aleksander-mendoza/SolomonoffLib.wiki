This introduction is meant to be beginner-friendly. Users who already know basics of automata theory (or who prefer more math-heavy explanations) might want to read [Multitape automata and finite state transducers with lexicographic weights](https://arxiv.org/abs/2007.12940)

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




