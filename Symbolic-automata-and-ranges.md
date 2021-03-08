This page discusses the inner working and implementation of ranged automata in Solomonoff. The approach is first justified by 
efficient implementation of automata that would read infinitely many symbols from the set of real numbers. Such development gives raise
to very efficient automata that can generalise to very large alphabets. 

List of contents

- [Introduction](#introduction)
- [Computable real numbers](#computable-real-numbers)
- [Computable sets of real numbers](#computable-sets-of-real-numbers)
- [Primitive sets and compound sets](#primitive-sets-and-compound-sets)
- [Binary search transitions](#binary-search-transitions)
- [Efficient powerset construction](#efficient-powerset-construction)
- [Ranged automata in Solomonoff](#ranged-automata-in-solomonoff)
- [UNICODE support in Solomonoff](#unicode-support-in-solomonoff)


### Introduction

It is possible to extend the definition of finite state automata and enable them to work on real numbers. Suppose that `Σ` is the alphabet of a finite state automaton and that `Σ=ℝ`. However, the number of states should still remain as a finite set `Q`. (If we allowed for infinitely many states, then we might as well encode all possible execution paths of Turing machines in them. In fact, we could encode there even more than any Turing machine could ever compute. Therefore it's not very interesting to operate on infinite states.) 
The transition function is defined the same as usual, that is `δ:Q ⨯ Σ ⟶ Q`. Since `Σ` is infinite, the number of transitions becomes infinite too. If you tried to draw graphs for such automata, you would notice that their edges, start to resemble continuous "clouds" rather than straight lines.

![uncountable_edges](/aleksander-mendoza/SolomonoffLib/blob/master/samples/uncountable_edges.jpg)

Drawing it this way is very cumbersome. Instead it's easier draw only one edge and label it with some subset `X⊂ℝ`. 

![uncountable_edge_sets](/aleksander-mendoza/SolomonoffLib/blob/master/samples/uncountable_edge_sets.jpg)

For instance when `Σ=ℝ` then `X⊂Σ` might be an interval between `0.5` (exclusive) and `1`, while `Y` might be interval between `0` and `0.5` (inclusive). 

In such a way, we have just accidentally derived symbolic automata. The main difference between them and the 'standard' automata, is that
the transitions are no longer labelled with individual symbols. Instead the labels `X` and `Y` should be interpreted as predicates on alphabet. 

A few other examples of symbolic automata and their transitions:

- automata over real numbers `Σ=ℝ` where all transitions are labeled with inequality predicates like `0<x≤7.5`, `0.4<x≤6.45`,
`6.8<x≤7.5`. This is what Solomonoff calls ranged automata, because every transition is a half-open range. 
- automata over logical formulas, where `Σ` is some set of atomic logical variables like `A`, `B`, `C` and the transitions are logical formulas `A∧¬B`, `C→A` or `C∧A∨B`.
- automata over complex numbers `Σ=ℂ` where transitions are some inequalities with arithmetic operations `|1+4i|<|x|`, `|x*(3i+6)|=x` etc.



### Computable real numbers

Almost all real numbers are uncomputable, that is, they cannot be arbitrarily approximated by any algorithm (an interesting and famous example of uncomputable real number is the value of probability that any randomly chosen Turing machine will halt). However, some reals can be approximated. There are many different (and largely equivalent) formal definitions of computable real numbers. For our purposes we will only focus on Dedekind cuts. 

Suppose that we choose some real number `x ∈ ℝ`. It's not possible to store `x` in computer's memory, because that would require infinite resources. Instead what can be done is to build a procedure that takes some rational number and returns boolean value: true if the input number is larger than `x`, false if it's smaller. Below is a graphical representation of it for the square root of 2.

![dedekind_sqrt_2.jpg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/dedekind_sqrt_2.jpg)

As an example consider the Dedekind cut procedure for `π`. From Taylor Series it's possible to derive the following approximation of `π`

![pi_approx](/aleksander-mendoza/SolomonoffLib/blob/master/samples/pi_approx.jpg)

The procedure written in pseudocode would look like this:
```
    //return true if n>pi
    boolean pi_dedekind_cut(fractional n){
        m = n/4  // this gets rid of the 4 in front of series
        i = 1 // this keeps track of denominator in series
        pi = 1 // this is the upper bound on quarter of pi
        loop forever{
            if m > pi{
                return true
            }
            i = i+2
            pi = pi - 1/i 
            // now it is the lower bound on quarter of pi
            if m < pi {
                return false
            } 
            i = i+2
            pi = pi + 1/i
            // now it is the upper bound on quarter of pi
        }
        //after enough repetitions
        //the loop must eventually exit
    }
```
In order to build finite state automata that operate on real numbers, they would have to be restricted to only operate on computable real numbers. Otherwise simulating them would be impossible. 

### Computable sets of real numbers 

With help of Dedekind cuts its possible to further derive all computable *sets* of real numbers. A cut for some real number `r` directly defines open interval `(r,∞)`. Then using logical operations its possible to combine such intervals together to obtain arbitrary sets. For instance, in order to check if `x ∈ (e,π)` it would be enough to run Dedekind cut procedure for `e`, then for `π` and then check if `x` lies in `(e,∞)` *and* does *not* lie in `(π,∞)`.

```
    boolean is_between_e_and_pi(fractional x){
        return e_dedekind_cut(x) and not pi_dedekind_cut(x)
    }
```

This way we arrive at definition of symbolic automata again, this time the transitions are not only labeled with simple inequalities but also any compound logical expression that uses them. Hence any computable real set can be defined recursively as

> 1. For every computable real number `r ∈ ℝ`, the interval (r,∞) is a computable set (transition labelled with `x<r`)
> 2. If `X ⊂ ℝ` is a computable set then complement of closure (of limit points) of `ℝ\X` is a computable set (transition labelled with `¬X`)
> 3. If `X,Y ⊂ ℝ` are computable sets then their union `X∪Y` is a computable set (transition labelled with `X∨Y`)
> 4. If `X,Y ⊂ ℝ` are computable sets then their intersection `X∩Y` is a computable set (transition labelled with `X⋀Y`)
> 5. ℝ is a computable set


The first axiom follows directly from definition of Dedekind cut. Axioms 3-4 correspond to logical operations of conjunction and disjunction, which are effective operations. The second axiom, corresponds to logical negation but it has a catch - even though we can approximate any real number with arbitrary precision, we can never truly reach it. Hence, negation of Dedekind cut doesn't follow the rule of excluded middle. For instance `pi_dedekind_cut` corresponds to interval (&pi;,&infin;) but the procedure
```
    boolean pi_dedekind_cut_complement(fractional x){
        return not pi_dedekind_cut(x)
    }
```
does **not** correspond to `(-∞,π]`. Instead `pi_dedekind_cut_complement` describes interval `(-∞,π)`. In fact, the only computable closed set are the trivial ones: `∅` and `Σ`.

### Primitive sets and compound sets

Suppose that `Σ={0,1,2,3}` and there is a transition over `{0,1,2,3}`. It can be written as

![fsa_transition_acd](/aleksander-mendoza/SolomonoffLib/blob/master/samples/fsa_transition_0_1_2_3.jpg)

which is equivalent to:

![fsa_transition_acd_set](/aleksander-mendoza/SolomonoffLib/blob/master/samples/fsa_transition_0123.jpg)

While the two approaches are logically the same, they are not equivalent in their complexity! The first one corresponds to a procedure like

    if(input_symbol == 0){ go to state q3 }
    if(input_symbol == 1){ go to state q3 }
    if(input_symbol == 2){ go to state q3 }
    if(input_symbol == 3){ go to state q3 }

while the second could be optimised as

    if(0 <= input_symbol <= 3){ go to state q3 }

In case of automata that work with real numbers, the latter is the only feasible approach (we cannot check all real numbers with `if` statements). Unfortunately, such nuances cannot be expressed with the standard definition of `δ` transition function. It can only be achieved using symbolic automata.

To better formalise it, a certain distinction between 'primitive sets' and 'compound sets' is necessary. The primitive sets can be used as labels of transitions, whereas compound sets are all the 'logical' transitions that could be expressed by joining several transitions together. For example the 'standard' (non-symbolic) automata could be seen as a special case of symbolic automata such that the only primitive sets are singleton sets containing each individual symbol, while every subset of alphabet is an expressible compound set.
Another example might be automata over real numbers whose primitive sets are all the computable intervals `(r,∞)` and their intersections and complements, while expressible compound sets consist of all the computable real sets (which is not equal to all possible subsets of ℝ). 


As another example, consider `Σ={0,1,2,3}` with primitive sets `{0}, {1}, {2,3}` and compound sets`{}, {0}, {1}, {2,3}, {0,1}, {0,2,3}, {1,2,3}, {0,1,2,3}`. This means that the following is allowed:

![fsa_transition_0_23](/aleksander-mendoza/SolomonoffLib/blob/master/samples/fsa_transition_0_23.jpg)

But the one below is not allowed despite giving equivalent results: 

![fsa_transition_023](/aleksander-mendoza/SolomonoffLib/blob/master/samples/fsa_transition_023.jpg)


### Binary search transitions

If you define primitive sets to be all ranges over Σ then it's possible to derive an efficient procedure for transition function δ. First, for every vertex, collect all the outgoing edges and store them in a special array. For example suppose `Σ=[0,1]` and there is a vertex q<sub>1</sub> like below

![fsa_transition_ranged](/aleksander-mendoza/SolomonoffLib/blob/master/samples/fsa_transition_ranged_reals.jpg)

It has 4 edges labeled with open intervals. Let's given them names `A=(0,0.13)`, `B=(0.12,0.76)`,  `C=(0.32, 0.57)`, `D=(0.45, 0.89)` for simplicity (in practice, instead of names, those would be pointers to data structures containing edges). Notice that some of those intervals overlap, which means that the automaton is nondeterministic. For instance below is a graphical representation of all overlapping regions:

![fsa_transition_ranged](/aleksander-mendoza/SolomonoffLib/blob/master/samples/range_axis_full.jpg)

An efficient data structure can be built for looking up intervals for any given point. First build 3 arrays. `points` array containing all the points in increasing order. It should also contain the supremum (maximal) element of alphabet `sup(Σ)`. (In this case it's `1=sup(Σ)` at the end of array.) Second two arrays `begin` and `end` must contain sets of intervals that begin and end respectively at each of the point.

```
     points = [0, 0.12, 0.13, 0.32, 0.45, 0.57, 0.76, 0.89, 1]
     begin  = [{A}, {B}, {},  {C}, {D},  {},    {},   {},  {}]
     end    = [{},  {},  {A}, {},  {},   {C},   {B},  {D}, {}]
```
Now compute array of intersections `before`. For each point `points[i]`, it should contain a set of intervals that intersect (`points[i-1]`,`points[i]`).
```
    before = [{}, {A}, {A,B}, {B}, {B,C}, {B,C,D}, {B,D}, {D}, {}]
```
The `before` array can be computed by iterating elements of `begin` and `end` simultaneously.

At this point the data structure is ready. The only thing left is the procedure for computing δ. Suppose that the automaton reached the vertex q<sub>1</sub> and the next input symbol is some real number `x`. Then it suffices to find the leftmost index `i` such that `x <= points[i]`. 
```
    int binary_search(real x){
        fractional i = length(points)/2
        fractional jump =  length(points)/4
        while(floor(i - jump) != floor(i + jump)){
            real point = points[floor(i)]
            if(x <= point){
                i = i - jump
            } else {
                i = i + jump
            }
            jump = jump/2
        }
        real point = points[floor(i)]
        if(x <= point)return floor(i)
        return floor(i)+1 
    }
```
(Of course notice that `real` is not a computable data structure. In practice, instead of real numbers, it should be fractional numbers and instead of `<=`, we would use Dedekind cuts.)

Having such leftmost index `i`, we can now lookup array of `before` and `begin` to quickly find out what edges contain `x`.

### Efficient powerset construction

If we attempted to perform powerset construction of automaton, which works on computable sets of real numbers, we would promptly discover that the traditional methods no longer work. The standard procedure could be summarised as follows:

> Treat every subset of Q like a state of new automaton. In order to compute transitions coming out of a given state q &sub; Q, you need to iterate all elements &sigma; &isin; &Sigma; and for every k &isin; q perform transition k' = &delta;(k,&sigma;). After you find all the elements k' for a given &sigma; &isin; &Sigma;, their union will form a new subset of q' &sub; Q, which defines transition &delta;'(q,&sigma;)=q'.

The most difficult task lies in the part "iterate all elements of &Sigma;". If `Σ` is uncountable, it cannot be done. In the case of symbolic automata over ranges (primitive sets being real intervals), then a better approach is feasible. By looking at this graph again

![fsa_transition_ranged](/aleksander-mendoza/SolomonoffLib/blob/master/samples/range_axis_full.jpg)

it can be noticed that it's not necessary to check all the real numbers. Most of the time, the δ transition gives the same outputs. The only points that really need to be checked, are those real numbers at the ends and beginnings of intervals. In this particular example, it's enough to only check the points
```
     points = [0, 0.12, 0.13, 0.32, 0.45, 0.57, 0.76, 0.89, 1]
```
More precisely, we need to check:

- every point `points[i]`
- one arbitrary point between every `points[i]` and `points[i+1]`. You might for instance only check points in the middle of intervals using the formula `(points[i] + points[i+1])/2`.

This approach can be applied, as long as all primitive sets consist of ranges, even when Σ is finite. In such cases the algorithm could be further simplified to only checking

- every symbol `points[i]`
- the symbol right before `points[i]` (assuming that you can find a symbol before)



### Ranged automata in Solomonoff

Everything we discussed in this page was in fact building up foundations for very efficient extension of regular expressions. UNIX standard allows users to use ranges like `[a-z]` or `[0-9]` etc. The naive attempt at compiling such regular expressions to automata would require  creating hundreds of transitions for all symbols. The most pessimistic case being `.` which spans the entire ASCII space. 

All the above algorithms that work for automata over real numbers, can equally well be applied to standard automata with finite alphabets.
Its effects can be directly observed in Solomonoff. A regular expression like
```
f = [a-z]
```
is indeed compiled to a single symbolic transition. 

![f39.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f39.svg)

Such graph can be generated using
```
/vis f file:f.svg type=subfst
```
Every automaton that seemingly doesn't use ranges is a special case of ranged automaton.
Solomonoff sees every symbol as a singleton range. For example the following two are equivalent
```
f = 'a'
//equivalent to:
f = [a-a]
```
It is possible to put multiple ranges together like so
```
f = [a-z0-9A-Z]
```
The entire expression `[a-z0-9A-Z]` compiles down to a single state, but each one of the individual ranges `a-z`, `0-9` and `A-Z` becomes a separate transition.

At the end of compilation, all the [intermediate](/aleksander-mendoza/SolomonoffLib/wiki/Glushkov's-construction#walkthrough) graphs are
converted and optimised as ranged automata. They can be visualised using
```
/vis f file:f.svg type=subfst view=ranged
```
The effect of [procedure described above](#binary-search-transitions). During optimisation, compiler sorts the transitions and builds lookup tables for binary search transitions. For example consider
```
nonfunc f = [a-m]|[g-z]
```
Those two ranges overlap but lead to different target states. The resulting graph looks as follows

![f40.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f40.svg)

The overlapping range of symbols `[g-m]` has been isolated and formed its very own transition. This way during execution the automaton only
compares the input against the four symbols `a`, `g`, `m`, `z` and performs binary search on them.



### UNICODE support in Solomonoff

The above optimisations allow for easy and efficient handling of very large alphabets. Solomonoff has been
implemented to work with 32-bit unsigned integers. While writing regular expressions using ASCII symbols is convenient, compiler also
allows for specifying the integer values directly. It can be achieved using angle brackets. For example the following are equivalent
```
f = 'abc'
//equivalent to
f = <97 98 99>
```
You can use any number between `0` (exclusive) and 32-bit unsigned max value `4,294,967,295` (inclusive). 
However, it's strongly recommended to only use up to signed max value `2,147,483,647` (inclusive), because the higher values
are conventionally used for submatch extraction.

The angle bracket notation `<>` can be used to specify strings, however it's also possible to use similar notation for ranges.
For example the two are equivalent 
```
f = [a-c]
//equivalent to
f = <[97-99]>
```
Range can be specified numerically when enclosed in `<[]>`. It's also possible to put multiple ranges together
```
f = <[3-76 87-123 4546-48976]>
```

It should be pointed out that the `.` and `Σ` symbols are nothing more than ordinary variables defined as
```
. = <[1-2147483647]> // max unsigned value!
Σ = <[1-2147483647]> // the same
```
Indeed the user can redefine it using 
```
/unset .
. = <[1-4294967295]>
```
if only they wish to do so. It is not recommended though.



