## Functions working with informant 

You can call external functions

    automaton_built_from_java = externalFuncName!('arg1', 'arg2', 'arg3')

Alternatively argument pairs are allowed:

    automaton_built_from_java_with_labels = externalFuncName!('arg1':'label1', 'arg2':'label2', 'arg3':'label3')
    
Those correspond respectively to text and informant (from the theory of inductive inference).
The notation `'input'` is a syntactic sugar for `'input':''`, whereas `'input':#` stands for negative
example (the input is not accepted by the automaton). You can for instance use machine learning to 
automatically build automata from examples

    learned_from_text = rpni!('a', 'aa':#, 'aaa', 'aaaa':#)
    learned_from_informant = rpni_mealy!('a':'0', 'aa':'01', 'aaa':'010', 'aaaa':'0101')
    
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


