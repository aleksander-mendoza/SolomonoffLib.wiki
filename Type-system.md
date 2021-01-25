
## Linear types
    
The vernacular language support linear typing. That is, you as a user have full control over how many copies of automata are made. This is critical feature in memory-constraint enviroments or a major optimisation when dealing with really large automata.

Those familiar with Haskell might be used to the convention of writing types first and implementations second, like this:

    f <: .* -> [01]+
    f = .* : '' | 'aba':'bab' 2 | 'aaa':'bbb' 2
    
However, in Solomonoff this will not compile. That's because we are trying to typecheck something that does not yet exist in linear context. The line with `f = ` introduces a new variable. While Solomonoff could in theory go with the approach of declaring all types globally, letting the types be checked "locally" gives more flexibilty. You will see in a moment. 

The following snippet shows how one transducer can be resued to build another

    f = 'aa':'a'
    g = f 'aa':'a' 

Due to linear typing, `f` is consumed while building `g` and we cannot use it anymore

    f = 'aa':'a'
    g = f 'aa':'a' // consumes f
    h = f 'bb':'b' // error! f not found
    
If we want to reuse `f` again, we need to prevent it from being consumed. The only way to achieve it is by making a copy with the exponential operator `!!` (the word "exponential" here has nothing to do with exponential complexity. It's a linear-time and linear-space operation. However, linear logic has exponential operators and this is what `!!` refers to. Simply put, here exponential operator = copy operator). 

    f = 'aa':'a'
    g = !!f 'aa':'a' // f is explicitly copied
    h = f 'bb':'b' // f is consumed

Now imagine that you have some large transducer and you want to make just a few minor operations on it.

    f = dict!('1':'one','2':'two',...,'10000':'ten thousand')
    g = 'prefix' f
    h = g 'suffix'
    
If Solomonoff didn't have linear types, this would require making 2 copies (3 instances in total) of that huge dictionary. With linear types there are no copies at all (only one instance). It saves a lot of space and time.

An interesting feature of linear typing is beig able to "redeclare" or "mutate" variables.

    f = 'aa':'a' // f introduced
    f = !!f f // first f is copied, 
              // then consumed and 
              // then a new f is introduced

And both of those `f`s might have different types. That's why it's much better to have typechecker sensitive to linear contexts, rather than declaring types globally.


    f = 'aa':'a'
    f <: .* && 'a' // first time checking type
    f = !!f f
    f <: .* && 'aa' // second time checking different type
    
There is one last feature, when it comes to linear types. Some automata are very tiny and reused all the time (like `.`). In those cases we might instruct Solomonoff to always assume copy implicitly.
Instead of writing

    . = <1-2147483647> //copy explicitly
    f = !!.* : 'a'
    f <: !!.* &&  !!.*

we can write

    !!. = <1-2147483647> //copy implicitly everywhere
    f = .* : 'a'
    f <: .* &&  .*
    
This is, in fact, the real way in which `.` is implemented internally.
