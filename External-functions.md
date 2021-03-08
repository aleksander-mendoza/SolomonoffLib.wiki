List of contents

- [External functions](#external-functions)

    6. [reweight](#reweight)
    2. [longerMatchesHigherWeights](#longerMatchesHigherWeights)
    4. [import](#import)
    20. [parseATT](#parseATT)
    26. [importATT](#importATT)
    13. [dict](#dict)
    14. [stringFile](#stringFile)
    11. [dropEpsilon](#dropEpsilon)
    9. [clearOutput](#clearOutput)
    10. [identity](#identity)
    19. [inverse](#inverse) 
    26. [subtract](#subtract)
    26. [compose](#compose)
    7. [rpni](#rpni)
    12. [rpniMdl](#rpniMdl)
    3. [subtractNondet](#subtractNondet)
    8. [rpniEdsm](#rpniEdsm)
    5. [ostiaConservative](#ostiaConservative)
    15. [ostiaMaxDeepOverlap](#ostiaMaxDeepOverlap)
    17. [activeLearningFromDataset](#activeLearningFromDataset)
    18. [rpniMealy](#rpniMealy)
    21. [ostiaMaxCompatibleInputsAndOtputs](#ostiaMaxCompatibleInputsAndOutputs)
    22. [compress](#compress)
    23. [ostiaMaxCompatible](#ostiaMaxCompatible)
    24. [ostiaMaxCompatibleInputs](#ostiaMaxCompatibleInputs)
    25. [ostiaWithDomain](#ostiaWithDomain)
    26. [ostiaMaxOverlap](#ostiaMaxOverlap)
    26. [randomDFA](#randomDFA)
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

### compose

```
f = subtract!['some'('automaton'|'here')*]!['another'('automaton'|'here')*]
```


subtractNondet
ostiaConservative
rpni
rpniEdsm
rpniMdl
ostiaMaxDeepOverlap
activeLearningFromDataset
rpniMealy
ostiaMaxCompatibleInputsAndOutputs
compress
ostiaMaxCompatible
ostiaMaxCompatibleInputs
ostiaWithDomain
ostiaMaxOverlap
randomDFA

ostia




There are the following learning functions available:

    rpni!   - provided by LearnLib
    rpni_edsm!   - provided by LearnLib
    rpni_mdl!   - provided by LearnLib
    rpni_mealy!   - provided by LearnLib
    ostia!   - provided by SolomonoffLib
    apti!    - provided by SolomonoffLib
    oftia!   - provided by SolomonoffLib
  
There are also some utility functions like

    import!('path/to/file.mealy')
    stringFile!('path/to/tab/separated/two-column/file.tsv')
    dict!('key1':'replacement1','key2':'replacement2',...)


## Operators working with automata

Solomonoff also supports external operators. Their syntax uses square brackets instead. There are the following built-in external operators

    compose[transducer1, transducer2, transducer3,...]     
    inverse[transducer1]
    stripOutput[transducer]
    random[]
    identity[transducer]
    subtract[transducer1, transducer2]
    
For example

    f = compose['a':'b','b':'c']
    //f yields transducer that works like 'a':'c'
    g = inverse['a':'b']
    //g yields transducer that works like 'b':'a'
    h = stripOutput['a':'b']
    //h yields transducer that works like 'a'
    i = identity['a':'b']
    //i yields transducer that works like 'a':'a'
    j = subtract['a'|'b'*, 'b']
    //j yields transducer that works like 'a'|ε|'b' 'b'+
    
Beware, because external operators bypass Glushkov's construction and all the nice guarantees about small number of states etc. migh be lost.
Moreover, in case of any typchecking problems, the error messages might be less informative, because large portion of the information gets lost. In particular, Glushkov's construction allows the compiler to exactly know which state of automaton corresponds to which line of code. After performing `inverse[]` or `compose[]`, states of automata and lines of code become decoupled. 



## Pseudo minimization

While Glushkov's construction by itself guarantees very small automata,
they are always additionally compressed and optimised using a pseudo-minimization
algorithm. For example a regular expression like

    large_regex = <1> | <2> | ... | <999>
    
should have (according to Glushkov's algorithm) one thousand states.
However, optimisation compresses it down to only 2 states and
a thousand edges. Of course a much better approach would be

    small_regex = <1-999>
    
which has only 2 states and one edge. A more interesting example would be

    tricky_regex = ('a':'y' 2 | 'a':'x' 3)('b':'y' 2 | 'b':'x' 3)
    
which should normally have 5 states, but gets compressed down to just 3, because
the alternatives with lower weights can clearly be discarded.
Notice that this compression algorithm is not the same as minimisation
algorithm! In fact, because the automata are always nondeterministic,
they are often already very small and and attempts at building minimal deterministic ones
would either fail completely (nondeterministic functional transducers are strictly more
powerful than deterministic ones) or yield (possibly exponentially) larger automata, than 
their nondeterministic versions. Hence the pseudo-minimisation algorithm
attempts to compress nondeterministic automata as much as possible, but doesn't
try to find the smallest nondeterministic automaton possible (because the problem is hard
and would consume too much resources without giving good results anyway).


