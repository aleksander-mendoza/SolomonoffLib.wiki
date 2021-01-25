
This compiler employs one special optimisation technique.
Because `\0` is not considered to be a possible 'normal' symbol,
it becomes interpreted as a 'special' symbol instead.
Whenever you write

    mirror = 'reflect ':<0> [a-z] ' input' 
    
The `<0>` is interpreted as 'reflection' of input. Here
is example of how evaluation of such expression would look like

    
    mirror('reflect a input')='a'
    mirror('reflect b input')='b' 
    ...
    mirror('reflect z input')='z' 

This way instead of having to create 26 transitions labeled with
 `[a-a]:a`, `[b-b]:b`, ... `[c-c]:c`, compiler creates only one transition
 `[a-z]:<0>` that is interpreted in a special way during automaton
 evaluation. The type system is aware of this feature and in fact,
 can very efficiently test such reflected ranges. 
 
     mirror <: # -> [a-z] // is true
     mirror <: # -> [a-b] // is false
     mirror <: # -> 'a'|'b'|...|'z' // is true
     mirror <: # -> . // is true
     mirror <: # -> 'a' // is false
     
This feature is very useful for writing parts of
regular expressions that leave most of input intact and rewrite
only some interesting places. For instance here is how to implement
a replace-all function

    replace_abc_with_x = ('':<0> . | 'abc':'x' 1 )*

Note that we have to write `'':<0> .` instead of `.:<0>` because
the mirror symbol `<0>` reflects input that appears after it (this follows directly from the nature of Glushkov's construction).
