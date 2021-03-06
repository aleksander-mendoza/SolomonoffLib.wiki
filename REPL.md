
You can download compiler with REPL console from our [release page](/aleksander-mendoza/SolomonoffLib/releases).
Run any jar using the following command

```
java -jar solomonoff.jar
```

In REPL you can write Solomonoff code
```
> x = 'a':'b'
```
or evaluate commands
```
> /commandName commandArgs
```
To see the list of available commands run
```
> /?
```
In order to evaluate a transducer type
```
> /eval x 'a'
'b'
```
You may load source code from any file using
```
> /load path/to/some/file.mealy
```
You can also export any transducer into binary file
```
/export x
```
and then load it later using 
```
x = import!('x.star')
```
To see a list of all defined variables type
```
> /ls
[Σ, ∅, ε, x, .]
```
You cannot redeclare variables so if you want change some transducer
you wight need to first undeclare it using
```
> /unset x
```
and then you are free to declare it again
```
> x = 'x':'y'
```
If you want to remove all variables then you may type
```
> /unset_all
```
You can lookup size of any transducer using
```
> /size x
```
You may also lookup its memory consumption using
```
> /mem x
```
However, this command only works when you have java agent loaded. You can achieve it be running the compiler with the following command
```
java -javaagent:solomonoff.jar  -jar solomonoff.jar
```
When you hit tab, then REPL console will display autosuggestions. For example, type `/` and press tab, then you should see
```
>/
/?             /eval          /export        /is_det        /ls            /pipes         /run           /unset         /verbose
/equal         /exit          /exportDOT     /is_func       /load          /mem           /rand_sample   /size          /unset_all     /vis
```


### AT&T format

### Random samples

### Visualisation


