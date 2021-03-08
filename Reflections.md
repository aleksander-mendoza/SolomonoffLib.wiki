
The compiler employs one special optimisation technique.
The `\0` symbol is not considered to be a possible part of alphabet. It should not normally occur in any input string.
Nonetheless Solomonoff does not waste any numerical value. The `\0` symbol is treated as a 'special' reflection.
For example suppose we want to rewrite the input as-is to the output. It could be achieved using
```
f = 'a':'a'|'b':'b'|'c':'c'|...|'z':'z'
```
This is good enough for small alphabets but infeasible as they get larger (like the entire UNICODE).
If we wanted to rewrite all symbols into one fixed output we could write one compact range
```
f = [a-z]:'x'
```
The only problem is that such approach does not work when the output depends on input.
To solve this issue Solomonoff has special reflections. We could write

```
f = :<0> [a-z] 
```
This produces a transition like below

![f41.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f41.svg)

Transitions that print `\0` will always reflect the input that they matched. 
```
/eval f 'a'
'a'
/eval f 'b'
'b'
/eval f 'c'
'c'
```
It's important to pay attention to the placement of `\0`. While usually it's true that input strings commute 
(can freely switch places) 
```
f = 'a':'b'
//equivalent to
f = :'b' 'a'
```
this does not hold for `\0`. We can run an experiment
```
f = [a-z] :<0> 
```
which gives us

![f42.svg](/aleksander-mendoza/SolomonoffLib/blob/master/samples/f42.svg)

```
/eval f 'a'
''
/eval f 'b'
''
/eval f 'c'
''
```

The type system is aware of this feature and can (very efficiently) test such reflected ranges. 
```
f <: .* && [a-z] // is true
f <: .* && [a-b] // is false
f <: .* && 'a'|'b'|...|'z' // is true
f <: .* && . // is true
f <: .* && 'a' // is false
```     
It's important to keep in mind that the input and output languages are typechecked separately. For this reason this
```
f <: [a-c] && [a-c] //false
```
is false, because the range of possible outputs is `[a-z]`. It doesn't matter that we restricted the inputs to `[a-c]`.
 


This feature is very useful for writing parts of
regular expressions that leave most of input intact and rewrite
only some interesting places. For instance here an example that implements a replace-all function
```
f = ('':<0> . | 'abc':'x' 1 )*
```
It replaces all occurrences of `abc` as `x`. For example
```
/eval f jkfrabcafkmrabcfe
'kfrxafkmrxf'
```
This works, thanks to the higher [weight](/aleksander-mendoza/SolomonoffLib/wiki/Types-of-automata#weighted-finite-state-transducers) `1` attached to the 'more important' alternative.
