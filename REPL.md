
Here is [download link](https://drive.google.com/file/d/1irvdvQrwI4p1zL-P9i_yd-GJP6zqX7fJ/view?usp=sharing). Then run

    java -jar solomonoff-1.5.jar


Wait until you see

    >
    
Then you can start using repl and typing code directly. You can also run REPL commands like
 
    :eval [function name] [input string]
    :rand_sample [function name] of_size [size]
    :rand_sample [function name] of_length [length]
    :equal [function name 1] [function name 2]
    :is_det [function name]
    :load [file path]
    :ls
    :mem [function name]
    :size [function name]

For example this

    >:load path/to/some/file.mealy
    Success!
    >:mem f
    1435

loads source code from file and returns RAM memory consumption of transducer defined under `f`. Note that `:mem` will not work unless you configure java to properly use instrumentation agent like so

     java -javaagent:target/solomonoff-1.5-jar-with-dependencies.jar  -jar target/solomonoff-1.5-jar-with-dependencies.jar

Another example evaluates transducer
    
    > mirror = 'reflect ':'<0> [a-z] ' input'
    Success!
    >:eval mirror 'reflect k input'
    'k'

You can also get a full list of commands, along with their descriptions

    >:?

Or you can query help of a single command

    >:?load
    