
-  OpenFst has `Matcher` that was meant to compactify ranges. 
   In Solomonoff all transitions are ranged and follow the theory of symbolic automata. 
   They are well integrated with regular expressions and Glushkov's construction. 
   They allow for more efficient squaring and subset construction. 
   Instead of being an ad-hoc feature, they are well integrated everywhere.
   
-  OpenFst has no built-in support for regular expression and it was added 
   only later in form of Thrax grammars, that aren't much more than another API for calling 
   library functions. In Solomonoff the regular expressions **are** the library. 
   Instead of having separate procedures for union, concatenation and Kleene closure, 
   there is only one procedure that takes arbitrary regular expression and compiles it in batch. 
   This way everything works much faster, doesn't lead to introduction of any &epsilon;-transitions 
   (in Solomonoff, &epsilon;-transitions aren't even implemented, because 
   they were never needed thanks to Glushkov's construction). This leads to significant 
   differences in performance. You can see benchmarks below. 
- Many operations are implemented in "better" way. For example   
  - Solomonoff has no need for `ArcSort` because all arcs are always sorted
  - Solomonoff has no `Optimise` because compiler decides much better when to optimise things
  - Solomonoff has no `RmEpsilon`, because it has no epsilons in the first place
  - Solomonoff has no `CDRewrite` because the same effect can be achieved much more efficeintly with lexicographic weights and Kleene closure.
  - In OpenFST if you perform `("a":"b"):"c"` you get as a result `"b":"c"`. OpenFST treats `:` as a binary operation. Solomonoff on the other hand treats `:` as unary operation. `("a":"b"):"c"` results in `"a":"bc"`. In fact `:'b'` is treated as `'':'b'` and `'a':'b'` is merely a syntactic sugar for `'a' '':'b'`. You can write for example `:'b' 'a'`. The strings prefixed with `:` are the output strings, whereas strings without `:` are the input strings. You can very easily perform inversion of automaton by turning input strings into output strings and vice-versa. For example in Thrax you have `Inverse["a":"b"]` which results in `"b":"a"`. In Solomonoff the inverse of `'a':'b'` becomes `:'a' 'b'`. Very stright-forward. The semantics of `:` in OpenFST strip the output of the left-hand side. In fact, `X:Y` in OpenFST translates more literally to `stripOutput[X]:Y` in Solomonoff. 
  - Thrax supports so called "temporary"/"outside of alphabet" symbols. Any time you write `"[NEW_SYMBOL]"` it will take some large UNICODE codepoint hoping that it's not used anywhere else. In Solomonoff this is not necessary, because using type system is much better suited for this task. You can just write 

        x = 'abcd' // some regex
        x <: [a-z]* //ensure that it uses specific alphabet
        z = x <404> x // use codepoint 404 as some "external symbol"
        z <: ([a-z]|<404>)*
        
