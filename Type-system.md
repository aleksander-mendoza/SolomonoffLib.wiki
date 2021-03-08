List of contents

- [What are types?](#what-are-types)
- [Regular expressions as types](#regular-expressions-as-types)
- [Polymorphism](#polymorphism)
- [Types in Solomonoff](#types-in-solomonoff)
- [Polymorphic variance](#polymorphic-variance)
- [Regular transductions in Solomonoff](#regular-transductions-in-solomonoff)
- [Useful special cases](#useful-special-cases)
- [Efficiency of typechecking](#efficiency-of-typechecking)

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
acceptor <: [a-z ]* 
```
is nothing more than a syntactic sugar for
```
acceptor = 'i never return output'
acceptor ⊂ [a-z ]* ⨯ ε
```
    
The symbol `ε` is conventionally used by mathematicians to denote the empty string `''`. An alternative notation for the above example
would be
```
acceptor = 'i never return output'
acceptor <: [a-z ]* && ''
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

The typechecking of `&&` is covariant on both of its generic arguments. It means that for example the orderings below hold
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

### Useful special cases

Every regular transduction could be seen as relation on sets of strings, therefore the following always holds
```
f ⊂ Σ* ⨯ Σ* //always holds
```
For function types the same is true, except that first argument needs to be replaced with empty set `∅`
```
f ⊂ ∅ → Σ* //always holds
//alternative notation:
f <: [] -> .* //always holds
```
These two are in fact equivalent way of asserting the same thing. The two types `Σ* ⨯ Σ*` and `∅ → Σ*` both work as top types.

Every finite state acceptor is a special case of transducer that just so happens to never print any output. This property can be asserted
using 
```
f ⊂ Σ* ⨯ ε //only holds for acceptors
```

Another interesting property is automaton's totality. An automaton is total if every string every string is accepted and no input is rejected.
```
f ⊂ Σ* → Σ* // only holds for total automata
``` 

In order to check if automaton is empty (that is, all inputs are rejected) a similar construct can be used

```
f <: .* && []
//or equivalently
f <: [] && .*
//or equivalently
f <: [] && []
```
All the above are equivalent, because Cartesian product of any set with an empty set still yields an empty set. 


### Efficiency of typechecking

Most other languages perform typechecking using the unification algorithm. Solomonoff works with regular languages and here such approach would not be possible. Instead finite state automata allow for directly checking if language of first one is a subset of the other.
The only issue if that checking deterministic automata is much easier than nondeterministic ones. In fact, the latter is a computationally hard problem (there does not exist any polynomial-time algorithm for such problem). To make compiler's work a little easier, Solomonoff
requires that in the expression
```
A <: B
```
the automaton `B` must be deterministic with accordance to Glushkov's construction. For example
```
A <: 'a' 'b'
```
is deterministic but
```
A <: 'a' ('b0'|'b1')
```
is not, because `'a'` has two outgoing transitions with label `b`. One going to `'b0'` and the other to `'b1'`.
The solution to this problem is by 'normalising' the expression by isolating all common prefixes
```
A <: 'ab'('0'|'1')
//or even simpler
A <: 'ab'[0-1]
```
Similarly in cases that use Kleene closure `*`
```
A <: 'a'*'a'
```
the first `'a'` has two outgoing transitions with label `a`. One looping back to first `'a'` and the other going to the second `'a'`.
This should be normalised as
```
A <: 'a' 'a'*
//or even simpler
A <: 'a'+
```
Some cases might require expanding the Kleene closure
```
A <: 'abcd'* 'a3'
```
into
```
A <: ('abcd'|'')'abcd'*  'a3'
```
and then isolating common prefix
```
A <: 'a' ('bcd' 'abcd'* '3' | '3')
```
Such expression is deterministic (because no symbol in the expression has two consecutive symbols that are the same).

In general any expression could be rewritten in a way that makes it deterministic, albeit the resulting expression might be much larger than the original. In cases when the expression is too complex to be determinised manually it's possible to call a helpful procedure
```
A <: powerset![B]  
```
It will perform determinisation automatically at possibly exponential cost. It also strips output from all edges as a byproduct.
That's because determinisation is only possible for [acceptors](/aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#finite-state-acceptors). [Nondeterministic transducers](/aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#nondeterministic-transducers) are not equivalent to [deterministic transducers](/aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#finite-state-transducers) and for them there is no determinisation algorithm. Therefore the user must keep in mind that `powerset![B]` automatically performs `clearOutput![B]` as a byproduct. This is not an issue in this case, because typechecking only operates on acceptors and any transducer output of `B` is implicitly ignored (the output of `A` is not ignored!).

One might even want to follow the `powerset!` function with `minimise!`
```
A <: minimise![powerset![B]]  
```
This makes the most sense when `B` is reused multiple times
```
Bmin = minimise![powerset![B]]
A1 <: Bmin
A2 <: Bmin
A3 <: Bmin
...
```
Note that `minimise![]` itself is an exponential algorithm, hence it should not be used unless `B` is reused often enough to be a bottleneck.

The assertions of the form
```
A <: B
```
are a syntactic sugar for
```
A <: B && .*
```
Every transducer defines a relation on two formal languages and both of them can be checked using language inclusion.
We can for example perform
```
A = ('a':'b')*
A <: 'a'* && 'b'*
```
The input language of `A` is `'a'*`, while the output language is `'b'*`.
It's very important *not* to write something like
```
A = ('a':'b')*
A <: 'a'* && :'b'*
```
Solomonoff treats the automata on the right as acceptors and hence their output is ignored. Compiler would see this as
```
A = ('a':'b')*
A <: 'a'* && ''*
```    
which would cause an error, because `'b'*` is not a subset of `''*`.

The second generic type `->` is much more expensive to typecheck. Performing 
```
A <: B -> C
``` 
checks if input language of `A` is a superset of `B`. This is equivalent to checking if `B` is a subset of `A`.
`B` must be deterministic automaton but `A` could be anything. Checking if any automaton (here `B`) is a subset of
nondeterministic automaton (potentially `A`) is an exponential operation. Hence Solomonoff must perform powerset construction on `A`
before typechecking `A <: B -> C`, which is equivalent to
```
B <: powerset![A]
```
For this reason, typechecking `->` should not be used carelessly. If something could be done with `&&`, then such approach should be preferred.  

