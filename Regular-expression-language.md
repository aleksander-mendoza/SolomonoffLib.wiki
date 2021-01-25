
## Regular expressions

The language supports regular expressions of the following form

    'this is some literal string'
    'this is' | 'union of languages'
    'this is Kleene closure of zero or more elements'*
    'this is Kleene closure of one or more elements'+
    'this is Kleene closure of zero or one elements'?
    'this is' : 'output'
    ('this is' : 'output under Kleene closure')*
    'this is' : 'also output under Kleene closure'*
    'this is' : ('invalid because it leads to nondeterminism'*)
    'this is invalid':'because it leads to nondeterminism' | 'this is invalid':'because it leads to nondeterminism as well'
    'this' [a-z] 'is a range'
    'more ranges:' [a-z][a-z][0-9]*[a-z]
    'not a range [a-z]'
    'this is epsilon output':''
    '':'this is output from epsilon'
    '':'this is invalid because it leads to nondeterminism'*
    'this' 1 'is weighted expression'
    'this is weighted Kleen closure' 3 *
    'going ' ( 3 'here is':'more important' | 2 'here is':'less important') ' hence there is no nondeterminism'
    
## Vernacular language

The language of regular expressions gains additional power from
being embedded in the vernacular language of functions. 
    
    //You can use line comments
    /* and
    multiline
    comments
    */
        
    custom_alphabet = [a-z]
    binary_alphabet = [0-1]
    
    function1 = '01':'011' | '':'10'
    function1 <: binary_alphabet* && binary_alphabet*
        
    function2 = 'functions can be reused ' function1 ' like this'
    // It's actually more of a variable than a function at the moment 
    
All automata are always guaranteed to be functional (at most one output is generated for every input).
