
The symbol `<:` stands for ordering on types. For instance in Java you have `ArrayList<X> <: List<X> <: Collection<X> <: Object`. It is a characterisitc feature of polymorphic type systems. In set-theoretic view one could see it as one type being a subset of another. Hence alternative notation allowed in Solomonoff is

    function1 ⊂ binary_alphabet* && binary_alphabet*

The symbol `&&` represents pairs. It's analogical to set-theoritic Cartesian product. Hence alternative notation is allowed here as well

    function1 ⊂ binary_alphabet* ⨯ binary_alphabet*
    
For example, the string `'a'` is an elements of formal language `{'a'}`, but writing those braces is cumbersome. The string `'01010101'` is an element of set `[0-1]*`. Moreover every string is an element of `.*`.

The dot `.` stands for all possible symbols (except for `\0` which is not considered to be
a "possible" symbol). 

    function3 = .* : 'ala' //rewrite anything to 'ala'
    
Hence `.` is the alphabet ∑ and `\0` is assumed to be "some symbol outside of alphabet". In fact you can write `Σ` instead of `.`. They are both synonymous.

    function3 = Σ* : 'ala' //rewrite anything to 'ala'

The type `.*` is the top type. Every string belongs to it. Conversely
there is also the bottom type, denoted with `#`. No string belongs to `#` (not even `\0`).
Notice that strings containing `\0` live completely outside of this type hierarchy.   
    
    function2 = 'this function has no type, hence it defaults to Σ* ⨯ Σ*'
    
    function3 = .* : 'ala'
    function3 <: .* && .*  // type of function3
    
    function4 = . : 'test'
    function4 <: [a-z] && .* // type of function4
     
 It's possible to assign multiple types to a single function 
 (hence you can observe that the type system is polymorphic).
        

    multiple_types = [a-z][a-x][b-z]    
    multiple_types <: .* && .*
    multiple_types <: 'abc' && .*
    multiple_types <: [a-z] 'bc' && .*
    multiple_types <: [b-x][b-x][b-x] && .*
    multiple_types <: [b-x][b-x][b-x] && ''
    
    //There exists a lattice of types. 
    
It's worth poining out that finite state automata (or more precisely finite state acceptors) are just a special case of transducers, that just happen to never return any output. Therefore a syntactic shugar is supported

    acceptor = 'i never return output'
    acceptor <: ([a-z]|' ')* 

which translates to 

    acceptor = 'i never return output'
    acceptor <: ([a-z]|' ')* && ''
    
The `''` is an empty string (a.k.a "no output"). In formal languages, it is often denoted with `ε`. In fact you can write
 
     acceptor = 'i never return output'
    acceptor <: ([a-z]|' ')* ⨯ ε
    
and both notations are synonymous. One of them is just a bit prettier, while the other is easier to type.

Apart from `&&` there is also one more type. 

    f <: [a-z] -> .*
    
The symbol `->` stands for function type. Alternative pretty notation is

    f <: [a-z] → .*
    
The most important difference between `&&` and `->` is in polymorphic variance. In order to understand it better you should remember that `&&` and `->` are not really types by themselves, but rather type constructors. Just like `|` takes two arguments and performs their union, the same holds here. `->` takes two arguments, which are types, and returns a third type (higher-order functions are not allowed, unfortunately). Consider a Java-like example of `Pair<Cat,Dog> <: Pair<Animal,Animal>` and `Function<Animal,Dog> <: Function<Cat,Animal>`. In order words, `&&` is covariant on both parameters, whereas `->` is contravariant on th left parameter and convariant on the right one. **Note:** typechecking `&&` is quadratic, whereas typechecking `->` is an exponential operation (becase covariance means checking if nondeterministic language is a _subset_ of deterministic one, whereas contravariance is done by checking if nondeterministic language is a _superset_ of deterministic one, which is equivalent to checking if deterministic is subset of nondeterministic, which is a hard problem). However most of the time, when automata are not too large, it should not be any problem.

Notice that if `f` is of type `A -> B` then any
string accepted by `A` is also accepted by `f` but the opposite doesn't hold.
Not all strings accepted by `f` are necessarily accepted by `A`.
When it comes to output, the opposite holds. Every string returned/printed
by `f` is accepted by `B` but not every string accepted by `B` can be
 printed by `f`. 

You can reuse functions as types for others. It's a very powerful feature.

    x = 'abc':'01f' 1 | 're':'2' 2

    y = 'abc':'43' | 're':'kk'
    y <: x -> .*
    //everything that is accepted by x must
    //also be accepted by y
    
    z = 'abc':'re'
    z <: 'abc' -> x
    //everything that is printed by z is 
    //guaranteed to be accepted by x
    
This even has some resemblance to object-oriented
 programming with abstract classes and extensions.
 Here domain (left projection/input projection) of
 one transducer can be used as basis for another.

    
This type-system is very expressive. You can easily 
 define finite state acceptors as a special
case of transducers of type `# -> ''`.

    plain_regex = 'abc' | 'red'*
    plain_regex <: # -> ''
    
The symbol `#` stands for empty type (`Void` in Java/Haskell). No string belongs to `#` (not even `\0`). You can also literally write `∅` instead of `#`.

    plain_regex ⊂ ∅ → ε

Another interesting property is that you can easily check whether automaton
is total (that is, every string is mapped to some other string and no input is rejected)

    total = Σ* : 'a'
    total <: .* -> 'a'
    
In order to check if automaton is empty (that is, all inputs are rejected) you
can assert the following

    empty = .* : 'a' #
    empty <: .* && ∅
    
or
    
    empty = .* : 'a' ∅
    empty <: # && .*
    
because Cartesian product of any set with an empty set still yields an empty set. 
        
You can use letters for convenience, but in reality
everything is a 32bit integer. You can specify  
everything directly in integers if you wish.

    with_integers = <1> <3> | (<43> <1243>)*
    int_ranges = <1-54> | <32-54> <1> <100-100>*  
    
The dot `.` itself is not anything magical
It's just a syntactic sugars for
  
    // dots can be used in names of variables
    . = <1-2147483647>
    //as well as greek symbols
    Σ = .
    //and hashtags and ∅
    
    // Note that 2147483647==Integer.MAX_VALUE

The same goes for `#` and `∅`. It's also just a normal variable 
(not a keyword). Unfortunately it's not possible to
build empty transducer by hand, hence it's built into
the compiler. 
