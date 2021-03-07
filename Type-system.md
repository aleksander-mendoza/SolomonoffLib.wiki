### What are types?

In Solomonoff all regular expressions are typed. What does that mean? 

A type is essentially not much more than a set containing all of its inhabitants (also called members or elements).
For instance `int` is a type and values `0`, `1`, `2`... are its inhabitants. 
The notation
```
int x = 4;
```
is in a sense equivalent to the mathematical notation
```
4 ∈ ℕ
```
Similarly a struct like
```
struct X{
  int x;
  int y;  
};
```
is a type of pairs `X=ℕ⨯ℕ`. The assignment
```
struct X = {3,4};
```
was inspired by mathematical notion of pairs
```
(3,4) ∈ ℕ⨯ℕ
```
In this sense the type `X` and the set of pairs `ℕ⨯ℕ` are logically the same entity.

Similarly the union
```
union Y{
   A a;
   B b;
}
```
was inspired by mathematical union `Y = A ∪ B`. 
An element of `Y` could either be some element of `A`
```
A a = ...;
Y y;
y.a = a;
```
or it could be some element of `B`
```
B b = ...;
Y y;
y.b = b;
```


### Regular expressions as types

A regular expression is nothing more than a set of strings (also called a 'formal language') that belong to it.
For example `[0-9]+` is a set of strings such that `0`, `1`, `2`... are its elements (they are 'matched' by the expression).

The notation
```
"134".matches("[0-9]+")
```
is equivalent to writing
```
134 ∈ {0,1,2,...,9}+
```

The concatenation `[0-9][a-z]` is equivalent to set
```
{ ab : a ∈ {0,...,9} and b ∈ {a,...,z} }
```
The union `[0-9]|[a-z]` is equivalent to the set
```
{ x : x ∈ {0,...,9} or x ∈ {a,...,z} }
```

The following are all correlated with each other

 - regular operations of concatenation `∙` and union `|` 
 - set-theoretic operations of product `⨯` and sum `∪`
 - programming structures of `struct` and `union` found in C (or `struct` and `enum` in Rust; or `class` and `implements` in Java).
 - logical connectives of conjunction `∧` (logical 'and') and disjunction `∨` (logical 'or') 

### Polymorphism

It's hard to argue that any inhabitant of `int` is also an inhabitant of `float` but not every `float` is and `int`.
This could be expressed as `ℕ ⊂ ℝ`. 

In cases like
```
class X extends Y {...}
```
every member of `X` is also a member of `Y`. This is often denoted as `X <: Y`.

Every string matched by `[a-c]` is also matched by `[a-z]`. 

This phenomenon is called polymorphism or more precisely subtyping. The regular expressions are a perfect example of
language with subtyping. The following are all correlated:

- Every regular expression is a subset of `.*`
- every class is a subclass of `Object` in Java
- every set is a subset of the universal set 𝒰 in set theory
- every type is a subtype of the top type ⊤ in type theory

Analogically 

- every regular expression is a superset of empty range `[]`
- every class is a superclass of `Void`
- every set is a superset of empty set ∅
- every type is a supertype of the bottom type ⊥

The subtyping relation `<:` corresponds to logical connective of implication → (logical if-then). For example in Java
*if* `v` if of type `Void` *then* it's valid to assign
```
Void v;
AnyClass c = (AnyClass) v;
```
*If* `x` is matched by `[]` *then* `x` will also be matched by `any other expression`.

  

### Types in Solomonoff

Every regular expression defines some formal language (set of strings). In Solomonoff the formal languages are treated as types. For example `[a-z]` defines the type `{a,b,...,z}`. When you write expression you always define them in form of equality

```
f = [a-z]
```
This means that the set `f` is equal to the set `{a,b,...,z}`. Apart from defining equality you may also specify ordering relation `<:`.

```
f <: [a-z]*
```
Here the set `f={a,...,z}` is a subset of `{a,aa,ab,b,ba,c...}`. Solomonoff will always check all such inequalities and raise errors if
any of them is violated. This feature is handy for asserting that a complex regular expression preserves some more general structure, like
following a specific alphabet.

```
function1 ⊂ alphabet* 
```
Notice that the symbol `⊂` can be used as a prettier synonym for `<:`.

Solomonoff has its own top and bottom types (universal and empty set). Every string is matched by `.*`. Hence `.*` is the universal set.
The dot `.` stands for all possible symbols in range between `0` (exclusive) and `Integer.MAX_VALUE=2147483647` (inclusive). The zero symbol `\0` is not considered to be a "possible" symbol (it will have a special meaning later).
```
f ⊂ .*  //always holds true
```
    
In theory of formal languages the symbol `Σ` is conventionally used to denote the alphabet. In Solomonoff both `.` and `Σ` are considered to be synonyms
```
f ⊂ Σ*  //always holds true
```
While `.*` can be used to match anything, the empty range `[]` matches exactly nothing.
```
f = []
f <: anything // always holds true
```
This exactly corresponds to `∅` in set theory. Solomonoff treats both notations as synonymous
```
f = ∅
f <: anything // always holds true
```
It's possible to assert the ordering multiple times
        
```
f = [a-c]
f <: .*
f <: [a-z]*
f <: [a-c]*
f <: [a-c]
```

Solomonoff has more to offer than just plain regular expressions. It supports regular transductions. In this sense
every regular expression is not actually a set, but rather a function. For example
```
f = 'a'
```
is in reality 
```
f = 'a':''
```
which is a function of the form `{('a','')}`. Remember that in set theory a function is nothing more than a set of ordered pairs.
In order to explain the details of regular transductions we need to introduce polymorphic variance


### Polymorphic variance

Subtyping polymorphism may cause some problems when combined with parametric polymorphism (generics).
For example consider the generic classes
```
class A<X> {...}
class B<X> extends A<X> {...}
class C {...}
class D extends C {...}
```
Then of course `A<C> <: B<C>` meaning that `B<C>` is a superclass of `A<C>`.
But what happens when we try to compare `A<D>` and `B<C>`. Does `D <: C` imply `A<D> <: B<C>`? Or perhaps `B <: A` should imply
`B<C> <: A<D>`? It's not clear how to compare such types. The solution to this problem is by introducing
polymorphic covariance and contravariance.

One of the most prominent cases where this is important are function types. 
Let `F<X,Y>` be the type of functions that take argument `X` and return `Y`.
In mathematical notation this would be written as `X⟶Y`. 

Suppose that `X <: Z`. Then any function `F<Z,Y>` could be used as `F<X,Y>`, because
```
F<Z,Y> f;
X x;
Y y = f((Z)x);
```
However the converse is not true. Not every function `F<X,Y>` can be used like `F<Z,Y>`, because
```
F<X,Y> f;
Z z;
Y y = f((X)z); // casting to X may fail!
```
For this reason we can safely say that `F<Z,Y> <: F<X,Y>` and we could be able to perform a cast like this 
```
F<Z,Y> f;
F<X,Y> f2 = (F<X,Y>) f; // safe
```
Notice that the original ordering on types `X <: Z` has been reversed for `F<Z,Y> <: F<X,Y>`. When such reversing takes place
we say that the type `F` is contravariant for its first generic type.

Now consider the second generic parameter of `F`. Suppose that `Y <: U`. Then any function `F<X,Y>` could be used as `F<X,U>`, because
```
F<X,Y> f;
X x;
U u = (U) f(x);
```
On the contrary the reverse is not valid
```
F<X,U> f;
X x;
Y y = (Y) f(x); // returned type is U which is not safe to cast to Y!
```
Hence we can see that `F<X,Y> <: F<X,U>`. This preserves the original order of types `Y <: U`. In cases like this we say that
`F` is covariant for its second argument.

In languages like C# or Scala the covariance and contravariance can be explicitly specified by programmer. In Java this is
achieved using the `? extends X` wildcards. 

In Solomonoff there are only two generic types and their variance is predefined.


### Regular transductions in Solomonoff

Every regular expression is Solomonoff is actually a regular transduction (relation on two sets of strings). For example
```
f = 'a':'b'|'0':'b'|'0':'4'
```
defines a relation `{(a,b),(0,b),(0,4)}`. Mathematically, relation is a certain subset of product of two set `A⨯B`.
In the case of regular transduction the two sets consist of strings `.* ⨯ .*`. Hence
```
f ⊂ Σ* ⨯ Σ*
//alternative more keyboard-friendly notation:
f <: .* && .*
```
The symbol `&&` represents pairs (Cartesian product `⨯`).

Any [finite state acceptor](/aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#finite-state-acceptors) is a special case of
of [finite state transducer](/aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#finite-state-transducers). Similarly every
regular expression is a special case of regular transduction. Writing

```
acceptor = 'i never return output'
acceptor <: ([a-z]|' ')* 
```
is nothing more than a syntactic sugar for
```
acceptor = 'i never return output'
acceptor ⊂ ([a-z]∪' ')* ⨯ ε
```
    
The symbol `ε` is conventionally used by mathematicians to denote the empty string `''`. An alternative notation for the above example
would be
```
acceptor = 'i never return output'
acceptor <: ([a-z]|' ')* && ''
```

The `&&` operator is secretly a generic type with two arguments (remember that regular expressions are types themselves). 
In more Java-like syntax one might wish to write
```
f <: Product<X,Y>
```
instead of
```
f <: X && Y
```

The typechecking of `&&` is covariant on both of its generic arguments. For example it means that the ordering like below holds
```
[a-c] && [a-z] <: [a-z] && [a-z]
[a-z] && [a-c] <: [a-z] && [a-z]
[a-c] && [a-c] <: [a-c] && [a-z]
[a-c] && [a-c] <: [a-z] && [a-c]
```

Apart from `&&` there is also one more generic type. 
```
f <: [a-z] -> .*
//alternative notation:
f ⊂ [a-z] → Σ*
``` 
The symbol `->` stands for function types. It works similarly to `&&` with the only difference being that it's contravariant in its first argument.
```
[a-z] -> [a-z] <: [a-c] -> [a-z] // order reversed!
[a-z] -> [a-c] <: [a-z] -> [a-z] // same as before
[a-c] -> [a-c] <: [a-c] -> [a-z] // same as before
[a-z] -> [a-c] <: [a-c] -> [a-c] // order reversed!
```



**Note:** typechecking `&&` is quadratic, whereas typechecking `->` is an exponential operation. That's becase covariance requires checking if nondeterministic language is a _subset_ of deterministic one, whereas contravariance is done by checking if nondeterministic language is a _superset_ of deterministic one, which is equivalent to checking if deterministic is subset of nondeterministic, which is a hard problem). However most of the time, when automata are not too large, it should not be any problem.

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

