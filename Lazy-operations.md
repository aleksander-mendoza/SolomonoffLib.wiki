List of contents

- [Composition](#composition)
- [External functions](#external-functions)
- [Assertions](#assertions)
- [Unions](#unions)
- [Submatches](#submatches)
- [Submatches efficiency](#submatches-efficiency)

### Composition

One of the most useful and practical functions of transducers is their ability to implement [replace-all](./Reflections) functions like
```
f = ('':<0> . | 'abc':'x' 1 )*
```
This has been heavily optimised in Solomonoff using the [reflections](./Reflections).
The second most important and useful feature are [compositions](./External-functions#compose).
As was previously explained, this operation is exponential (when repeated) and there is nothing that could be done about it.
Therefore, the best way for optimising compositions is by not performing them at all. This is the reason why Solomonoff implements
lazy operations. 

Lazy pipelines can be defined by prefixing their name with `@`. For example
```
@f = 'a':'b'
```
It looks like an ordinary regular expression but in fact is not. Variables that start with `@` do not compile to automata.
Instead they compile to lazy cascades, whose building blocks might be individual automata (like it is in the example above) but
they may also be other entities. In this sense Solomonoff is in fact Turing-complete. The lazy pipelines could be used to perform
any computable operations. One example is the reverse operation
```
@f = @reverse!()
/eval @f 'abcd'
'dcba'
```
This operation could never be expressed using any transducer (it's a context-free transduction).
Here the pipeline `@f` is not an automaton. Instead it calls an external Java function.

Two lazy pipelines can be composed using `;` operation. For example
```
@f = 'a':'b' ; 'b':'c'
```
does *not* yield 
``` 
@f = 'a':'c'
```
Instead it saves the two automata and stores them in a cascade. When evaluated
```
/eval @f 'a'
'c'
```
the cascade runs the first automaton and the feeds its output to the second.
The inner working of pipelines can be observed using `/trace` function
```
/trace @f 'a'
1:5:['b']
1:15:['c']
'c'
```
It shows exactly line and column in the source code where a particular part of pipelines was defined and then the output that it produced.
Here the automaton at `1:5` (line `1`, column `5`) produced `'b'` and then the automaton at `1:15` produced `'c'`.

It's possible to compose more even pipelines together
```
@f = 'a':'b' ; 'b':'c' ; 'c':'a'
@g = @f ; @f
```
We can trace it to see that it indeed works
```
/trace @g 'a'
1:5:['b']
1:15:['c']
1:25:['a']
1:5:['b']
1:15:['c']
1:25:['a']
'a'
```

One of the greatest optimisations of lazy pipelines is that they allow for reusing pipelines without copying them.
```
@f = 'some' 'really' 'huge' 'regex'
@g = @f ; @f ; @f ; @f
```
The linear logic and copy semantics do not apply to pipelines. Here there is only one instance of the large regular expression.
Each time `@f` was reused, it was merely referenced.
It should be noted, however, than the copies would be made if `@f` was not a lazy pipeline
```
f = 'some' 'really' 'huge' 'regex'
@g = !!f ; !!f ; !!f ; f
```

### External functions

Lazy pipelines allows for intermixing automata with arbitrary other structures. By far the greatest expressive power comes
from lazy external functions. Using this feature, it's possible to call any Java function directly from within Solomonoff.

The syntax is similar to other [external functions](./External-functions) but the function name must be prefixed with `@`.
```
@functionName![automatonArgument]!('informant':'argument')
```
For precise description of the different kinds of function arguments reader is referred to the page about [external functions](./External-functions#external-functions) 

There are several built-in lazy external functions. One of them allows for reversing strings

```
@reverse!()
```
For example
```
@f = @reverse!()
/eval @f 'abcd'
'dcba'
```

Another function allows for lowercasing strings. Technically this could be achieved using a transducer, however there are dozens of
different alphabets and hundreds of symbols that could be lowercased. Encoding it in a transducer comes at high memory cost.
Such function can be made much more compact and efficient by calling external code
```
@lowercase!()
```
For example
```
@f = @lowercase!()
/eval @f 'AbEjR'
'abejr'
```
There is a similar function that allows for uppercasing strings
```
@uppercase!()
```
For example
```
>@f = @uppercase!()
>/eval @f 'AbEjR'
'ABEJR'
```

### Assertions

The notation `;` for pipeline composition was borrowed from Hoare logic. 
In imperative programming languages, consecutive statements are also composed.
The only difference is that they do not pass strings but rather the entire computer memory as a whole.
```
//initial state of computer memory
char x = 4; // this rewrites computer memory and produces a 
            // 'new instance' of it, but with one byte changed
x++;//again rewrites memory by changing one byte    
```
In fact, computers RAM is nothing more than a very large string over the alphabet of ones and zeroes.

You could in principle use Solomonoff to emulate a computer but only for a fixed number of steps.
If Solomonoff allowed lazy pipelines to loop it would become Turing-complete.

The great property of imperative languages is that they can be verifies using Hoare logic.
Most general purpose programming languages support some basic Hoare logic in the form of
assertions.
```
if(x>y){
   x, y = y, x; //swap
}
assert y >= x; //should always hold
```
Hoare logic allows us to check whether computer memory at any give time step
conforms to certain patterns and conditions. The same can be done in Solomonoff.

```
@f = assert 'a' ; // a'priori requires input to be 'a'
     'a':'b' ; // performs operation on the input
     assert 'b' ; // this should always hold
```

This code could be alternatively commented as if it operated on computer memory

```
@f = assert 'a' ; // requires some precondition to hold
     'a':'b' ; // performs operation on memory
     assert 'b' ; // this should always hold
```
The best thing about those assertions is that they are checked at compile time and do not add overhead at runtime.
For example this
```
@f = 'a':'b' | 'h':'i' ;
     assert 'b'|'i' ;
     'b':'c' | 'i':'j'  ;
     assert 'c'|'j' ; 
     'c':'d' | 'j':'k'
```
is equivalent to
```
statement1 = 'a':'b' | 'h':'i'
statement1 <: # -> 'b'|'i'

statement2 = 'b':'c' | 'i':'j'
statement2 <: 'b'|'i' ->  'c'|'j'    

statement3 = 'c':'d' | 'j':'k'
statement3 <: 'c'|'j' -> .*
        
@f =  statement1 ; statement2 ; statement3
```
There are, however, certain scenarios that cannot be checked at compile-time.
For example external functions 
```
@f = 'a':'b' | 'h':'i' ;
     assert 'b'|'i' ;
     @externalFunc!() ;
     assert 'c'|'j' ;  
     'c':'d' | 'j':'k'
```
do not allow for checking if
```
@externalFunc!() <: 'b'|'i' -> 'c'|'j'
```

Similarly the precondition
```
@f = assert 'a' | 'h'; //precondition
     'a':'b' | 'h':'i'; 
     assert 'b'|'i';  //assertion
     'b':'c' | 'i':'j'; 
     assert 'c'|'j'; //assertion
     'c':'d' | 'j':'k';
     assert 'd' | 'k' //postcondition
```
may be violated, if the input is provided by end-users.

To deal with such cases, Solomonoff allows for runtime checks
like
```
@f = 'a':'b' | 'h':'i' ;
     assert 'b'|'i' ;
     @externalFunc!() ;
     runtime assert 'c'|'j' ;  
     'c':'d' | 'j':'k'
```
or
```
@f = runtime assert 'a' | 'h'; //precondition
     'a':'b' | 'h':'i'; 
     assert 'b'|'i';  //assertion
     'b':'c' | 'i':'j'; 
     assert 'c'|'j'; //assertion
     'c':'d' | 'j':'k';
     assert 'd' | 'k' //postcondition
```
         
### Unions

Compositions can be easily implemented in a lazy manner. Could the same be done for other operations?
The answer is positive.
Solomonoff also supports lazy unions.

```
@f = 'a':'b' || 'c':'d'
```
Such pipeline will first attempt to run `'a':'b'`. If the input is not `'a'` it will not match. In normal circumstances it would
cause the pipeline to fail as a whole. In presence of `||` the pipeline now has a fallback route. If `'a':'b'` does not match
it will attempt `'c':'d'` instead. This could be repeated multiple times
```
@f = 'a':'b' || 'c':'d' || 'd':'e'
```
The runtime cost of lazy unions is far higher than it would be if we used standard regular expressions.
The primary use case of lazy unions is when combined with external functions like `@reverse!()`. These are not
representable as automata and hence cannot be used with `|`.

### Submatches

One of the most prominent features of regular expressions loved by so many programmers is the ability to extract submatches and groups.
Solomonoff takes this feature to a new level.

In UNIX regexes, every bracket defines its own match group. Solomonoff allows for much greater flexibility.
Here a match group is defined by curly braces. For example

```
f = (:<0>.)* 1{'a'} 2 (:<0>.)*
```

will match some `'a'` that occurs in the input. It could then be replaced with some other string using

```
@f = (:<0>.)* 1{'a'} 2 (:<0>.)* ; {1->:'b'}
/eval @f 'xxxaxxx'
'xxxbxxx'
```

The syntax `{1->:'b'}` specifies a rule for rewriting a particular submatch group.
Multiple groups can be put within a single rule.
```
{
 1 -> 'rewrite' 'first' 'group' 
 5 -> 'rewrite' 'fifth' 'group' 
 8 -> 'rewrite' 'eighth' 'group' 
}
```
It's not required for all groups to be present. Neither it's necessary to number the groups with consecutive numbers
```
@f = 'a' 1{'group' '1'} 'b' 4{'group' '4'} 'c' 1{'group' '1' 'again'} 'd'
```
Solomonoff allows for a single group number to be reused multiple times.
The same phenomenon happens in UNIX expressions but is not configurable by the user. For example consider a UNIX regex like this
```
(_([a-z])+)*
```
The group `([a-z])` may be matched multiple times. On input string like

```
_abd_re_gh
```

the group `([a-z])` would in fact match `abdregh` rather than `gh`.

The same could be expressed in Solomonoff using

```
2{'_' 1{[a-z]+} }*
```

If we do not care about matching the outer group then we could omit it altogether
```
('_' 1{[a-z]+})*
```
Most engines of regular expressions come with two functions. One of them
```
"string".matches("regex") 
```
checks if the entire string matches a given regex. The other
```
Pattern.compile("regex").matcher("string").find()
```
attempts to find any subregions within the string that would match the regex.
Either of those functions can be emulated with the other. For example
```
"string".matches(".*(regex).*") 
```
will apply the regex globally but the submatch will find a specific subregion of the string.
Similarly
```
Pattern.compile("$regex^").matcher("string").find()
```
will attempt to find any matching substring but due to the `$` and `^` only the entire string can match or nothing will match at all.
Because the two approaches are vastly equivalent (but only differ in efficiency) Solomonoff implements only one of them.

Every regular expression in Solomonoff must match the entire string.
If we wish to find a submatch, then we need to wrap the regex in wildcards `.* regex .*`.
In some cases we might be interested in finding all the occurrences. Then a closure like `(.* regex)*` is necessary.
We might also need to insert weights in order to disambiguate matches. In particular UNIX regexes have distinct
implementation for greedy `.*` and non-greedy `.*?` matches. Solomonoff does not add unnecessary complexity. The weights
can be used to emulated this behaviour and there is no need for special separate implementations. For example this
```
1{('a'+  ')')+ } 1 .+
```
would represent greedy match. In a string like

```
aaa)aaa)aaa

```
the submatch would find `aaa)aaa)`. On the contrary, this

```
1{('a'+  ')')+ } . 1+
```

would work like non-greedy regex and its match would be only `aaa)`.


### Submatches efficiency


Perhaps the greatest advantage of Solomonoff over other regex engines is its efficiency.
Regexes in languages like Java or Python are in worst case exponential and on pessimistic inputs, their
running time could easily exceed the lifetime of our universe.

In Solomonoff everything is linear. The way it works in Solomonoff is very simple.
The curly braces 

```
1{ 'a' }
```

are in fact nothing more than a syntactic sugar for
```
:<4294967294> 'a' :<4294967294>
```
What is `4294967294`? This number is computed as `Integer.UNSIGNED_MAX_VALUE - 1`. More generally
for any submatch group 
```
n{ X }
```
the resulting regular expression is
```
:<Integer.UNSIGNED_MAX_VALUE - n> X :<Integer.UNSIGNED_MAX_VALUE - n>
```
Those large numbers work like brackets. In essence, the output string contains
many brackets that specify each submatch group. Indeed, user could easily 
to all this manually.
```
f = (:'(' ('a':'a')+ :')' '_':'_')*
```
Then the result of such regex would result in an annotated output
```
/eval f 'aa_aaa_aa_'
'(aa)_(aaa)_(aa)_'
```
In order to annotate more subgroups, it's necessary to use different kinds of brackets
```
f = ((:'(' ('a':'a')+ :')' | :'{' ('b':'b')+ :'}')'_':'_')*
/eval f 'aa_aaa_bb_aaa_bb_'
'(aa)_(aaa)_{bb}_(aaa)_{bb}_'
```
This would require agreeing on the convention that `()` indicate group `1` and `{}` stand for group `2`.
As we add more and more groups we could easily run out of possible types of brackets.
Moreover we might run into conflicts, if the input string naturally contains some of these brackets.
To address this issue Solomonoff only uses some very large and unlikely numbers to denote brackets.
In fact the numbers beyond `U+10FFFF`. Hence if using such large values as `Integer.UNSIGNED_MAX_VALUE - n`
poses very little risk. The users, however, are free to manually print such large number if they know what they're doing.

Every opening bracket needs to have its respective closing bracket. In theory Solomonoff could use even numbers to
denote opening brackets and odd numbers for their respective closing counterparts.
```
:<Integer.UNSIGNED_MAX_VALUE - n*2> X :<Integer.UNSIGNED_MAX_VALUE - n*2-1>
```
Such approach poses a certain issue. The language of balanced brackets is not regular, meaning that
it would be impossible to automata to parse such annotations. It would require context-free grammars
and stack automata. In order to make the annotations parseable with regular automata,
Solomonoff makes a certain restriction. Subgroups must be nested in a strictly decreasing manner.
For example this is ok
```
f = 2{1{'a'}}
```
but the below expression is invalid
```
f = 1{2{'a'}}
```
Because the numbers always decrease, the nesting of groups is bounded and hence it's possible to parse
with plain regular expressions.

Because the numbers are *strictly* decreasing it means that
```
f = 1{1{'a'}}
```
in illegal as well. Hence there is no need for closing brackets. We can use the same number to denote both
opening and closing bracket and there would never be any ambiguity.
This implies that any submatch could be extracted using a very simple transducer
```
extractor_1 = (.* <4294967294> 1 (:<0> .)* <4294967294>)*
```
This is the essence of what `{ 1 -> X}` stands for.

It's worth pointing out that such implementation is in fact much faster and simpler than RE2 or any other
existing regular expression engine. Thanks to transducers, Solomonoff is also able to efficiently emulate 
the behaviour of look-aheads and look-behinds. Thanks to weights it can emulate greedy and non-greedy matches.
It's possible to directly express `replaceAll` functions and compose them together.
Solomonoff has the potential of being the fastest regex engine in existence. 

An even more detailed example can be found in [REPL documentation](./REPL#submatch)
 






