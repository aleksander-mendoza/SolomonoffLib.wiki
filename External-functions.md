List of contents


1. [External functions](#external-functions)
4. [import](#import)
20. [parseATT](#parseATT)
26. [importATT](#importATT)
6. [reweight](#reweight)
2. [longerMatchesHigherWeights](#longerMatchesHigherWeights)
11. [dropEpsilon](#dropEpsilon)
4. [clearOutput](#clearOutput)
10. [identity](#identity)
13. [dict](#dict)
4. [stringFile](#stringFile)
9. [inverse](#inverse) 
4. [subtract](#subtract)
5. [subtractNondet](#subtractNondet)
5. [compose](#compose)
26. [randomDFA](#randomDFA)
2. [compress](#compress)
5. [rpni and its variations](#rpni)
5. [ostia and its variations](#ostia)
7. [activeLearningFromDataset](#activeLearningFromDataset)

26. [ostia](#ostia)

### External functions

Glushkov's construction can only handle union, concatenation and Kleene closure. All the other operations 
need to be performed by calls to 'external' functions. In Solomonoff a galore of such functions has been predefined and the user
is free to further extend the compiler if needed. The full list of functions can be obtained via the command
```
/funcs
```
Every function can three kinds of arguments - texts, informants and/or automata.

Functions that take automata as arguments have the following syntax
```
function![A]![B]![C]
```
For example
```
f1 = subtract![('a':'b')*]!['aaa'] | 'd':'e'
f2 = ( compose![('a':'b')*]![('b':'c')*]![('c':'d')*] )*
f3 = 'a' inverse![('a':'b')*] inverse![('e':'g')* | 're':'fe']
```
The functions can be embedded inside regular expressions just like any other expression.
The `subtract`, `compose` and `inverse` are some of the built-in functions always available in Solomonoff.
They will be described in detail later.

Some functions do not take any automata but rather operate directly on strings. The simplest way
to provide such strings is as 'text' argument.
In the theory of grammatical inductive inference, 'text' is defined as a sequence of strings.
In Solomonoff the notation is as follows
```
function!('string1','string2','string3','stringN')
```
An example of function that takes string arguments is 
```
f = import!('path/to/archive/file.star')
``` 

An informant is very similar to text but it also allows for specifying output. 
More precisely informant defined is as a sequence of pairs of strings.
In Solomonoff the notation is as follows
```
!('string1':'output1','string2':'output2','string3':'output3','stringN':'outputN')
```
Algorithms like `ostia` or `rpni` use informants as training data and attempt to infer (learn) some automaton that extrapolates the list.
For example
```
f = ostia!('a':'b','aa':'bb','aaa':'bbb')
```
would use such data to learn and extrapolate an automaton like `('a':'b')*`.

It can be observed that every text is a special case of informant. Indeed the following
```
f = function!('a','b','c')
```
is nothing more than a syntactic sugar for
```
f = function!('a':'','b':'','c':'')
```

In some cases, it's helpful to indicate negative data. This informs the inference algorithm that certain strings should never be matched.
Negative entries can be indicated using `[]`. One of the inference algorithms that make use of negative data is `rpni`. For example
```
f = rpni!('a', 'aa':#, 'aaa', 'aaaa':#)
```
would infer [acceptor](/aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#finite-state-acceptors) of the form `'a' 'aa'*`.
Another example of function that makes use of informant is `stringFile`. This is not an inference function. It only assembles a transducer from dictionary.
```
f = stringFile('path':'path/to/dictionary.tsv')
```
This function uses informant to parse its arguments like `path`, `separator`, `inputColumn`, `outputColumn` etc. A full example might look like this
```
f = stringFile('path':'path/to/dictionary.csv','separator':',','header':'true','inputColumn':'phrase','outputColumn':'label')
```

Certain functions may take a mix of different kinds of arguments. For example `ostiaWithDomain` takes an automaton and an informant.
```
f = ostiaWithDomain!['aa'*]!('aa':'b','aaaa':'bb','aaaaaa':'bbb')
```

Below we give an extensive documentation of every available function.


### import

```
f = import!('path/to/file.star')
```

This function loads binary archive of automaton. The extension `star` stands for Subsequential Transudcer ARchive. 
A file of this type can be produced using the command
```
/export f 
```
which produces `f.star` file.

### parseATT

```
f = parseATT!('transition1','transition2','transitionN')
```

This function assembles automaton from specification inspired by AT&T format. 
This format consists of rows of several kinds:

- `source target inputSymbol` - a transition from `source` to `target` state over symbol `inputSymbol`. The weight of such transition is `0` and the output is an empty string `''`
- `source target inputSymbol weight` - same as above but additionally has weight
- `source target inputSymbol weight output` - same as above but additionally has output string
- `source blank blank` - specifies an accepting state. The blanks should be literally interpreted as nothing. This means that after `source` there must occur exactly two spaces. A space here functions as a field separator.
- `source blank blank weight` - same as above but also specifies weight of accepting state
- `source blank blank weight output` - same as above but also specifies [subsequential output](/aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#subsequential-finite-state-transducers) of accepting state

The `inputSymbol` may either consist of a single symbol or two symbol. In the latter case the two symbols specify a range.

The source of the very first transition is assumed to be the initial state

For example 
```
f = parseATT!('q1 q2 az','q2  ','q2 q1 09')
```
specifies an acceptor (has no outputs or weights) with initial state `q1`.
The entry `'q1 q2 az'` specifies a transition going from `q1` to `q2` over range `[a-z]`.
The entry `'q2  '` says that `q2` is an accepting state

### importATT

```
f = importATT!('path/to/att/file.txt')
```

This works exactly the same way as `parseATT`, except that it loads the specification from file rather than reading it from informant.

### dropEpsilon

```
f = dropEpsilon!['some'('automaton'|'here')*|:'tr']
```
This function drops the [epsilon edge](/aleksander-mendoza/SolomonoffLib/wiki/Glushkov's-construction) if any is present.
For example
```
f = dropEpsilon![:'tr' 4]
```
would produce `∅`. Another example
```
f = dropEpsilon![:'tr' 4 | 'a']
```
would produce `'a'`. Another example
```
f = dropEpsilon!['a'*]
```
would produce `'a'+`,

### reweight

```
f = reweight!['some'('automaton'|'here')*]
```
This function readjust weights in a way that makes the automaton strongly functional.
Unfortunately those weights are assigned arbitrarily and may accidentally change the
behaviour of automaton in an undesirable way. This function should be used if
we are sure that the automaton is functional but not necessarily [strongly functional](aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#strongly-functional-transducers).
In the case of functional automata, every arbitrary reweighting will yield the same result
and the behaviour will not change.
For example the automaton
```
f = 'a':'b' | 'a':'b'
```
is functional but not strongly functional. We could either mark it as `nonfunc`
```
nonfunc f = 'a':'b' | 'a':'b'
```
or we could use `reweight` 
```
f = reweight!['a':'b' | 'a':'b']
```
to arbitrarily disambiguate the conflicting paths and produce something like
```
f = 'a':'b' 3 | 'a':'b' 54 //some arbitrary weights
```

### longerMatchesHigherWeights

```
f = longerMatchesHigherWeights!['some'('automaton'|'here')*]
```
This is function is similar to `reweight`. It also makes weights distinct from each other but unlike `reweight`
it does not do so arbitrarily. Instead it performs breath-first search through the automaton as assigns higher weights to 
the states that lie further away from the initial state. If two states lie equally far, then distinct weights are assigned arbitrarily.

This function does not change all weights (unlike `reweight`).
It only changes weights of [partial outgoing edges](/aleksander-mendoza/SolomonoffLib/wiki/Glushkov's-construction) (the state weights). 

For example
```
f = longerMatchesHigherWeights!['aaaa'* :'x' | 'aab':'y' | 'aaa':'t' | 'aaaaaaa'*:'y']
```
would result in either
```
f = longerMatchesHigherWeights!['aaaa'* :'x' 2 | 'aab':'y' 1 | 'aaa':'t' 0 | 'aaaaaaa'*:'y' 3]
```
or
```
f = longerMatchesHigherWeights!['aaaa'* :'x' 2 | 'aab':'y' 0 | 'aaa':'t' 1 | 'aaaaaaa'*:'y' 3]
```

### clearOutput

```
f = clearOutput!['some'('automaton'|'here')*]
```
This function removes all output from all edges. It effectively takes a transducer and returns an acceptor.
For example
```
f = clearOutput!['a':'b']
```
would produce
```
f = clearOutput!['a']
```

### identity

```
f = identity!['some'('automaton'|'here')*] 
```
This function removes all output produced by some transducer and replaces it with reflections.
For example
```
f = identity!['abc':'def' [a-z]]
```
results in
```
f = identity![:'a' 'a' :'b' 'b' :'c' 'c' :<0> [a-z]]
```


### dict

```
f = dict!('key1':'value1','key2':'value2','keyN':'valueN')
```
This function assembles a transducer that mimics a specified dictionary. The exact same
behaviour could be achieved using
```
f = 'key1':'value1'|'key2':'value2'|'keyN':'valueN'
```
The `dict` function is optimised to automatically isolate common prefixes.
For example
```
f = dict!('aaa':'bb','aac':'rr','arr':'re')
```
would produce
```
f = 'a'('a'('a':'bb'|'c':'rr')|'rr':'re')
```

### stringFile

```
f = stringFile!('path':'path/to/dictionary.csv','separator':','header':'true/false','inputColumn':'index or name','outputColumn':'index or name' ) 
```

This function works like `dict` but is even more efficient, as it entirely bypasses parser. It is also more robust because it can read any csv file. It takes several arguments

- `path` specifies path to the file
- `separator` a single-letter field separator. By default `\t`
- `header` true if file has header row, false otherwise
- `inputColumn` if `header` was true, then `inputColumn` should specify the name of column like in the header. If
`header` was false then `inputColumn` should be some integer. Indexing of columns starts from `0`. This column
will specify the input that transducer should accept.
- `outputColumn` if `header` was true, then `outputColumn` should specify the name of column like in the header. If
`header` was false then `inputColumn` should be some integer. Indexing of columns starts from `0`. This column
will specify the output produced by automaton for particular input. 

It's possible to entirely omit the `outputColumn` and instead of building transducer it would build an acceptor.
To skip the output, set `'outputColumn':[]`. It's also possible to set `outputColumn` the same as `inputColumn`.
It would result in a transducer that always prints the same output as was the input.

### inverse

```
f = inverse!['some'('automaton'|'here')*] 
```
This function inverts the specified transducer, which means that inputs swap the roles with outputs.
If some transducer `g` originally prints `'a'` for input `'b'`, then `inverse![g]` will print `'b'` for input `'a'`.
For example
```
f = inverse!['a':'b'] 
```
would result in
```
f = inverse![:'a' 'b'] 
```
This function will fail if the argument is not bijective (the mapping from inputs to outputs is not 1-to-1), because inversion of
non-bijective automata yields nondeterminism. For example consider
```
f = inverse!['a':'b'|'c':'b'] 
```
The automaton `'a':'b'|'c':'b'` by itself is a perfectly valid functional transducer. It's inverse, however, is
`:'a' 'b'|:'c' 'b'`, which prints both `'a'` and `'c'` for the single input `'b'`, hence the inverse is not functional. 

This operation is linear with respect to size of automaton. In fact, the size of inverted automaton is exactly equal to the number of
symbols in all the output strings. 

### subtract

```
f = subtract!['some'('automaton'|'here')*]!['another'('automaton'|'here')*]
```

This function performs language difference. It treats the second argument as an acceptor (its outputs and weights are ignored).
Language difference `f = A \ B` means that `f` accepts some input only when that same input is accepted by `A` *and* is *not* accepted
by `B`. The output of `f` is the same as the original output of `A` would be.

For example

```
f = subtract![('a':'b')*,'aaa':'x']
```
would result in
```
f = '' | 'a':'b' | 'aa':'bb' | 'aaa':'bbb' ('a':'b')+
```
This operation is quadratic in the worst case. This means that if `n` is the size of `A` and `m` is the size of `B` then `n*m` is the worst case size of `A\B`.

*Important!* This operation requires that the right automaton `B` is deterministic. Otherwise algorithm may give unexpected results.

### subtractNondet

Works the same way as `subtract` but does not assume the right argument to be deterministic. It first checks to makes sure
and if it finds nondeterminism, then it automatically performs powerset construction on it. The left argument does not need to be
deterministic.


### compose

```
f = compose!['some'('automaton'|'here')*]!['another'('automaton'|'here')*]!['optionally even more automata']
```

This function performs composition of transducers. The resulting automaton mimics the output that would be obtained if the
output of first automaton was fed as input to the second (and optionally second fed to third and so on).

For example
```
f = compose!['a':'b']!['b':'c']
```
would result in
```
f = 'a':'c'
```
When there are more than two arguments the composition is applied multiple times. In particular
```
f = compose![A]![B]![C]
```
is equivalent to
```
f = compose![compose![A]![B]]![C]
```

This operation is quadratic in size of automaton. More precisely, if size of `A` is `m` and size of `B` is `n` then size of `compose![A]![B]` is `m*n` in pessimistic case. When composition repeated frequently, as in `compose![A]![B]![C]![D]![E]` then the final size is multiplication of all individual sizes, which results in exponential explosion.

An example of pessimistic case is `'aa':'a'`
```
g = 'aa':'a'
f = compose![g]![g]
```
yields
```
f = 'aaaa':'a'
```
By composing `g` n times, the resulting automaton must have 2<sup>n+1</sup> states.

### randomDFA

```
f = randomDFA!('maxStates':'20',
               'minInputExcl':'a',
               'maxInputIncl':'c',
               'minOutputExcl':'a',
               'maxOutputIncl':'c',
               'minOutputLenIncl':'0',
               'maxOutputLenExcl':'4',
               'maxOutgoingTransitions':'5',
               'partialityFactor':'0',
               'randomSeed':'system time',)
```

This function randomly generates some deterministic transducer.
It has several arguments that can be used to fully customise the process of generation.
First the procedure randomly chooses the number of states of automaton. This can be adjusted with `maxStates` which by default is set to `20`.
Then for each state a number is generated that specifies the number of outgoing transitions. `maxOutgoingTransitions` can be used
to bound this number. The transitions may span a range of characters. If there are 5 transitions but 20 symbols to choose from, then naturally
some of the transitions will span multiple symbols. The transitions are always generated in such a way that they partition the alphabet (no symbol is missing and no symbol is covered twice). The size of alphabet can be adjusted using `minInputExcl` (the smallest symbol, inclusive) and `maxInputExcl` (the largest symbol, exclusive).  Then for every transition its target is randomly chosen. `partialityFactor` specifies the
probability of choosing sink state. If it's 0 then the automaton is total. Otherwise there is a chance of it being partial.
Then for every transition that has some target (other than sink) its output is randomly generated. `minOutputLenIncl` specifies the smallest possible length of output string, while `maxOutputLenExcl` specifies the maximum length. `minOutputExcl` and `maxOutputIncl` specify the output alphabet. Finally `randomSeed` is used to initialise the random number generator.

### compress

```
f = compress!['some'('automaton'|'here')*]
```

This function automatically performs prefix and suffix isolation. It can help to reduce size of nondeterministic automata.
The function `minimise` can only be called on deterministic automata and there is no algorithm for minimisation of nondeterministic automata. That's because there is no such thing as 'minimal' nondeterministic automaton. There may exist multiple equally smallest ones.
Hence `compress` is the best that Solomonoff offers for reducing size of nondeterministic transducers and acceptors.

For examples
```
f = compress!['aaa'|'aba'|aca']
```
would yield
```
f = compress!['a'('a'|'b'|c')'a']
```

# rpni

```
f = rpni!('positive example','negative example':[],'more examples')
```

This is the implementation of RPNI algorithm for infering deterministic finite state acceptors. It's description can be found in 
Grammatical Inference by Colin de La Higuera.
There are three variations of this algorithm:

- `rpniEdsm`
- `rpniMdl`
- `rpniMealy` - this one can infer [Mealy machines](/aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#mealy-machines) from informant


# ostia

```
f = ostia!('positive example':'output','negative example':[],'more examples':'more outputs')
```


Implementation of OSTIA algorithm. Its description can be found in Grammatical Inference by Colin de La Higuera.
It should be noticed that `ostia` is a generalisation of `rpni` and `rpniMealy`.
Origianl description of OSTIA learns from positive examples only. When informant contains negative examples, then it's called OSTIA-C
(C standing for counterexample). Solomonoff only implements OSTIA-C and treats the original OSTIA merely as its special use case. 

There are several variations to this algorithm. OSTIA-D is a special version of OSTIA that uses information about domain apriori

```
f = ostiaWithDomain![domain]!('examples')
```

For example 
```
f = ostia!('':'','aa':'bb','aaaa':'bbbb')
```
would infer `('a':'b')*`, even though the language clearly looks more like `('aa':'bb')*`. We would have to explicitly add 
counterexamples to prevent OSTIA from generalising too much
```
f = ostia!('':'','a':[],'aa':'bb','aaa':[],'aaaa':'bbbb')
```
For more complex datasets, providing negative examples might be infeasible. Sometimes it's easier to provide bias in form of
a'priori information about expected domain.
```
f = ostiaWithDomain!['aa'*]!('':'','aa':'bb','aaaa':'bbbb')
```
Its effect is the same as if we just added an infinite number of counterexamples that do not match `'aa'*`.

For some datasets it might be infeasible to provide enough counterexamples and we neither know the domain a'priori.
In such cases heuristic OSTIA might help. `ostiaMaxOverlap` works similarly to OSTIA, but it does not merge states in the
standard blue-fringe order. Instead it scans states and tries to first determine which of them have the largest potential for overlap.
For example in an informant like
```
!('aab','aac','aaa','aaaaab','aaaaac','aaaaaa')
```
we could easily notice that the suffix `aaa`,`aab` and `aac` repeats. Hence it gives us strong evidence that the initial state 
of prefix-tree-automaton determined by string `''` should likely be merged with the state determined by string `'aaa'`.
The result of `ostiaMaxOverlap` would be
```
('aaa'|'')('aab'|'aac'|'aaa')
```
The standard OSTIA would have problems with such cases unless we provided a lot more data. 
The tradeoff is that `ostiaMaxOverlap` is slower than `ostia`.

`ostiaMaxDeepOverlap` is a variation of `ostiaMaxOverlap`. They both prioritise merging of states that have high
overlap potential but `ostiaMaxOverlap` only approximates it, while `ostiaMaxDeepOverlap` computes the actual overlap.
This comes at higher computational cost.

`ostiaMaxCompatible`, `ostiaMaxCompatibleInputs` and `ostiaMaxCompatibleInputsAndOutputs` are variations of `ostiaMaxOverlap`
that also approximate the overlap but use slightly different approximations.

### activeLearningFromDataset

All the above inference algorithms were passive, meaning that the read the informant once and then tried their best to extrapolate it.
This function extends the previous algorithm with active learning framework. 





