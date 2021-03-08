List of contents

- [Composition](#composition)
- [Assertions](#assertions)
- [Unions](#unions)
- [Submatches](#submatches)

### Composition

One of the most useful and practical functions of transducers is their ability to implement [replace-all](/aleksander-mendoza/SolomonoffLib/wiki/Reflections) functions like
```
f = ('':<0> . | 'abc':'x' 1 )*
```
This has been heavily optimised in Solomonoff using the [reflections](/aleksander-mendoza/SolomonoffLib/wiki/Reflections).
The second most important and useful feature are [compositions](/aleksander-mendoza/SolomonoffLib/wiki/External-functions#compose).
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

