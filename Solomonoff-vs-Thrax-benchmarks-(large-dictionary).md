
- [First: benchmarks with dictionary without CDRewrite](#first-benchmarks-with-dictionary-without-cdrewrite)

     - 1\. [Solomonoff without dict!() function](#e)
     - 2\. [Solomonoff execution time](#2-solomonoff-execution-time)
     - 3\. [Solomonoff size summary](#3-solomonoff-size-summary)
     - 4\. [Solomonoff with dict!() function](#4-solomonoff-with-dict-function)
     - 5\. [Solomonoff with stringFile!() function](#5-solomonoff-with-stringfile-function)
     - 6\. [Thrax without StringFile[]](#6-thrax-without-stringfile)
     - 7\. [Thrax with StringFile[]](#7-thrax-with-stringfile)
     - 8\. [Thrax execution time](#8-thrax-execution-time)

- [Second: benchmarks with dictionary wrapped in CDRewrite](#second-benchmarks-with-dictionary-wrapped-in-cdrewrite)

    - 1\. [Thrax with StringFile[] + CDRewrtie + Optimize](#1-thrax-with-stringfile--cdrewrtie--optimize)
    - 2\. [Thrax execution time](#2-thrax-executiontime)
    - 3\. [Thrax size](#3-thrax-size)
    - 4\. [Solomonoff + Kleene closure (compilation)](#4-solomonoff--kleene-closure-compilation)
    - 5\. [Solomonoff + Kleene closure (execution time)](#5-solomonoff--kleene-closure-execution-time)
    - 6\. [Solomonoff with stringFile!() + Kleene closure](#6-solomonoff-with-stringfile--kleene-closure)
    - 7\. [Solomonoff + Kleene closure (automaton size)](#7-solomonoff--kleene-closure-automaton-size)
    - [Solomonoff vs Thrax RAM usage](#solomonoff-vs-thrax-ram-usage)

- [Third: benchmarks with a simple(r) regex but large input](#third-benchmarks-with-a-simpler-regex-but-large-input)


## First: benchmarks with dictionary without CDRewrite

### 1. Solomonoff without dict!() function

Compilation time (including nondeterministic minimisation + checking for ambiguity)

    $ java -jar target/solomonoff-1.4-jar-with-dependencies.jar 6000.mealy
    Parsing took 2007 miliseconds  <--- this includes time of minimisation
    Optimising took 0 miliseconds
    Checking ambiguity 183 miliseconds
    Typechecking took 0 miliseconds
    All loaded correctly! Total time 2190 miliseconds

File format:

    f = 'Wand -Verschmelzungseinstellungen':'Wand Verschmelzungseinstellungen'         
     | 'Wand-Verschmelzungseinstellungen':'Wand Verschmelzungseinstellungen'         
     | 'Preis Leistungs Verhältnissen':'Preis-Leistungs-Verhältnissen'         
     | 'Preis Leistungs Verhältnisses':'Preis-Leistungs-Verhältnisses'         
     | 'Preis Leistungs Verhältnisse':'Preis-Leistungs-Verhältnisse'
     ... 6333,1 lines ...
     | 'ok': 'OK'

### 2. Solomonoff execution time

    f O.K.
    Output: OK
    Took 11 miliseconds  

    f Wand-Verschmelzungseinstellungen
    Output: Wand Verschmelzungseinstellungen
    Took 1 miliseconds

    f Wand-VerschmelzungseinstellungenWand-Verschmelzungseinstellunge 
    Output: null
    Took 0 miliseconds

    f Wand-VerschmelzungseinstellungenWand-VerschmelzungseinstellungenWand-Verschmelzungseinstellungen
    Output: null
    Took 1 miliseconds

    f Wand-Verschmelzungseinstellungen
    Output: Wand Verschmelzungseinstellungen
    Took 1 miliseconds

    f Wand-VerschmelzungseinstellungenWand-Verschmelzungseinstellungen
    Output: null
    Took 2 miliseconds

    f fliesskommaberechnungen
    Output: fließkommaberechnungen
    Took 1 milisecond

The initial call took 11 miliseconds, while all subsequent were only 0-2 miliseconds. It might be thanks to java's  JIT compiler. For comparison, using plain java HashMap also takes 0-2 miliseconds.

### 3. Solomonoff size summary

<table >
<tbody>
  <tr>
    <td>Size of automaton (in states)</td>
    <td>19898</td>
  </tr>
  <tr>
    <td>Size of automaton (in states)<br>when minimization is disabled</td>
    <td>75864</td>
  </tr>
  <tr>
    <td>Number of letters in 6000.mealy</td>
    <td>198559</td>
  </tr>
  <tr>
    <td>Size of automaton after exporting <br>to binary file</td>
    <td>552KB</td>
  </tr>
  <tr>
    <td>Size of 6000.mealy</td>
    <td>202KB</td>
  </tr>
  <tr>
    <td>Size of 6000.mealy.gz</td>
    <td>45KB</td>
  </tr>
</tbody>
</table>

While it's disappointing that archive file is so large, it's not surprising that it's 
larger than the regular expression itself. However, thanks to the compilation time being 
so fast, it's in fact recommended to use logical representation of automata rather than binary. 
After compressing 6000.mealy with gzip, its size falls down to 45KB. 
Therefore the best approach would be to zip regular expressions and then compile them on application startup.
You may treat it as "domain specific compression algorithm" that takes longer but gives much better results. 
 

### 4. Solomonoff with dict!() function

All the benchmarks above were made by compiling plain regular expressions. However, it's unfair because Thrax has StringFile function that is optimised for loading dictionaries. Solomonoff also has such function and it's called dict!().

The file:

    f = dict!('Wand -Verschmelzungseinstellungen':'Wand Verschmelzungseinstellungen'  
       , 'Wand-Verschmelzungseinstellungen':'Wand Verschmelzungseinstellungen'      
       , 'Preis Leistungs Verhältnissen':'Preis-Leistungs-Verhältnissen'
       ....
       , 'ok': 'OK')
       
Compilation time:

    $ java -jar target/solomonoff-1.4-jar-with-dependencies.jar orth_dict.mealy 
    Parsing took 701 miliseconds  <--- includes minimisation
    Optimising took 0 miliseconds
    Checking ambiguity 116 miliseconds
    Typechecking took 0 miliseconds
    All loaded correctly! Total time 817 miliseconds
    Now instead of 2 seconds it takes only 800 milis. The resulting automata are identical whether using dict!() or plain regexes.

### 5. Solomonoff with stringFile!() function

    $ java -jar target/solomonoff-1.4-jar-with-dependencies.jar orth_stringsFile.mealy  Parsing took 473 miliseconds  <--- includes minimisation
    Optimising took 0 miliseconds
    Checking ambiguity 107 miliseconds
    Typechecking took 0 miliseconds
    All loaded correctly! Total time 580 miliseconds

While dict!() is parsed directly from source code, stringFile!() is used as follows:

    f = stringFile!('orth.map')

so it allows for bypassing the overhead of parser altogether. It reduces time to half a second.

### 6. Thrax without StringFile[]

     Parse Failed: memory exhausted

cannot deal with such large files

    export f = ("Wand -Verschmelzungseinstellungen":"Wand -Verschmelzungseinstellungen")
     | ("Wand-Verschmelzungseinstellungen":"Wand-Verschmelzungseinstellungen")
     ... 6000 lines ...
     | ("ok":"OK");
     
### 7. Thrax with StringFile[]

Here thrax is much faster and takes only a few miliseconds. 

    export f = StringFile['orth.map'];
    
### 8. Thrax execution time

Similar time to Solomonoff. Seems a few miliseconds slower, but it's hard to judge, due to overhead of linux'es time command. Hence I will just assume it's on par with Solomonoff.

## Second: benchmarks with dictionary wrapped in CDRewrite

### 1. Thrax with StringFile[] + CDRewrtie + Optimize

    import 'byte.grm' as bytelib;
    star = Optimize[bytelib.kBytes*];
    lb = Optimize[" "|"[BOS]"];
    rb = Optimize[" "|"[EOS]"];
    export f = Optimize[CDRewrite[StringFile['orth.map'],lb,rb,star]];

Takes 19 minutes

    $ time make
    thraxcompiler --input_grammar=orth.grm --output_far=orth.far
    Evaluating rule: star
    Evaluating rule: lb
    Evaluating rule: rb
    Evaluating rule: f
    real    19m1.016s
    user    18m59.460s
    sys     0m1.448s
    
### 2. Thrax execution time

Now it works much slower

    time echo "dawfgre zweiunddreissigstelnoten hrth rh Fliesskommaberechnungen" | thraxrewrite-tester --far=orth.far --rules=f 
    Input string: 
    Output string: dawfgre zweiunddreißigstelnoten hrth rh Fließkommaberechnungen 
    real 0m0.285s // 285 miliseconds 
    user 0m0.265s 
    sys 0m0.020s

Note that 20 miliseconds seems to be the overhead of time command and startup of thraxrewrite-tester. The remaining 260 miliseconds is the actual execution of transducer.

### 3. Thrax size

The produced `far` file has 27M! Much more than Solomonoff.

### 4. Solomonoff + Kleene closure (compilation)

 The effect of CDRewrite can be achieved in Solomonoff just by wrapping everything in Kleene closure like this:

    g = 'Wand -Verschmelzungseinstellungen':'Wand Verschmelzungseinstellungen'        
     | 'Wand-Verschmelzungseinstellungen':'Wand Verschmelzungseinstellungen'       
     | 'Preis Leistungs Verhältnissen':'Preis-Leistungs-Verhältnissen'        
     | 'Preis Leistungs Verhältnisses':'Preis-Leistungs-Verhältnisses'        
     | 'Preis Leistungs Verhältnisse':'Preis-Leistungs-Verhältnisse' 
     ... 6333,1 lines ... 
     | 'ok': 'OK'
     
    f = (' ':' ' g ' ':' ' 2 | '':<0> . 1)*

It takes only 4 seconds to load

    Parsing took 3621 miliseconds
    Optimising took 0 miliseconds
    Checking ambiguity 336 miliseconds
    Typechecking took 0 miliseconds
    All loaded correctly! Total time 3957 miliseconds
   
### 5. Solomonoff + Kleene closure (execution time)

It takes only 0-1 milisecond to execute

    f dawfgre zweiunddreissigstelnoten hrth rh Fliesskommaberechnungen
    dawfgre zweiunddreißigstelnoten hrth rh Fließkommaberechnungen
    Took 7 miliseconds  <--- again, probably fault of JIT compilation
    
    f dawfgre zweiunddreissigstelnoten hrth rh Fliesskommaberechnungen
    dawfgre zweiunddreißigstelnoten hrth rh Fließkommaberechnungen
    Took 1 miliseconds
    
    f dawfgre zweiunddreissigstelnoten hrth rh Fliesskommaberechnungen
    dawfgre zweiunddreißigstelnoten hrth rh Fließkommaberechnungen
    Took 1 miliseconds
    
    f dawfgre zweiunddreissigstelnoten hrth rh Fliesskommaberechnungen
    dawfgre zweiunddreißigstelnoten hrth rh Fließkommaberechnungen
    Took 2 miliseconds
    
    f  dawfgre zweiunddreissigstelnoten hrth rh Fliesskommaberechnungen
     dawfgre zweiunddreißigstelnoten hrth rh Fliesskommaberechnungen
    Took 0 miliseconds
    
    f  dawfgre zweiunddreissigstelnoten hrth rh Fliesskommaberechnungen
     dawfgre zweiunddreißigstelnoten hrth rh Fließkommaberechnungen
    Took 1 miliseconds
    
    f  dawfgre zweiunddreissigstelnoten hrth rh Fliesskommaberechnungen
     dawfgre zweiunddreißigstelnoten hrth rh Fließkommaberechnungen
    Took 0 miliseconds

### 6. Solomonoff with stringFile!() + Kleene closure 

    f = (stringFile!('orth.map') 2 | '':<0> . 1 )*

Takes only 2 seconds to load and results in identical transucer

### 7. Solomonoff + Kleene closure (automaton size)

Glushkov's construction guarantees only as many states as there are input symbols. 
Minimisation reduces it even further. 
So the size should be equal to the size of automaton without Kleene closure.


### Solomonoff vs Thrax RAM usage

The ram usage estimations are very broad. Generally it's difficult to benchmark 
RAM usage of Java applications, due to platform-dependent internal representation of
of classes. It's even more difficult to compare Java with C which use drastically different
memory models. Therefore those benchmarks should only be seen as a broad estimate and taken with 
a grain of salt.

We will measure RAM usage of Solomonoff transducers using 
`MemoryMeter.measureDeep` which under the hood uses `Instrumentation.getSizeOf`. 
This will give us an estimate size of any class.  Moreover, keep in mind that Solomonoff
has two data stuctures for representing transducers. One if mutable and takes up much more memory,
whereas the other is immutable, more compact and is optimised for execution. To replicate our 
results you would need to

```
OptimisedHashLexTransducer compiler = new OptimisedHashLexTransducer(...);
RangedGraph<Pos, Integer, E, P> optimisedTransducer = compiler.getOptimisedTransducer("nameOfFunction");
compiler = null;
System.gc(); // let GC remove mutable transducers that were stored in compiler
//now we are only left with optimisedTransducer, which is fair, because this is the only thing that
//you need when you decide to ship your code for production.
``` 

According to `measureDeep`, the transducer compiled from the same file as above  takes up

```
738296 bytes
```

This transducer has 19898 states. 

Now in order to benchmark Thrax, we first compiled a very small transducer

```
export f = "a":"b";
```
the we ran

```
thraxrewrite-tester --far=dummy.far --rules=f
```

and using UNIX `pmap` command we queried the memory usage of `thraxrewrite-tester`.
We got the total of `37848K`. Next we compiled the actual grammar using

```
export f = StringFile['orth.map'];
```

and ran `pmap` again. This time we got `31512K`. Assuming all other things being constant,
and being hopeful that Thrax manages its memory in best possible way (has no memory leaks and no logical memory leaks,
that is, chunks of data that are stored even though logically they are not used anymore),   
 we can conclude that the memory usage of transducer itself is around `37848K - 31512K = 6336K` in Thrax. 
Comparing with Solomonoff's `738K` it's a huge difference. And let's not forget that Java 
is in greatly disadvantaged position, because every class we store has some extra overhead, 
that C wouldn't need to pay.

## Third: benchmarks with a simple(r) regex but large input

The previous dictionary benchmarks exploited the pessimistic case for the size of regular expression, but the performance measurements
were made based on simple short input strings. Here we investigate the opposite. Consider the Solomonoff expression

```
@r = (:<0> . -1 |'and':'&&'|'or':'||'|'to':'->'|'a':'A'|'an':'AN')* ; (:<0> . -1 | 'b':'B' | 'br':'BR' | 'ba':'BA' | 'bro':'BRO' | 'bac':'BAC' | 'back':'BACK')* ; (:<0> .)* ; (:<0> .)* ; (:<0> .)*
```

The equivalent grammar in Thrax looks like follows. (Note that there is no `.` equivalent in Thrax and hence we need `kBytes`).

```
export kBytes = Optimize[
  "[1]" |   "[2]" |   "[3]" |   "[4]" |   "[5]" |   "[6]" |   "[7]" |   "[8]" |   "[9]" |  "[10]" |
 "[11]" |  "[12]" |  "[13]" |  "[14]" |  "[15]" |  "[16]" |  "[17]" |  "[18]" |  "[19]" |  "[20]" |
 "[21]" |  "[22]" |  "[23]" |  "[24]" |  "[25]" |  "[26]" |  "[27]" |  "[28]" |  "[29]" |  "[30]" |
 "[31]" |  "[32]" |  "[33]" |  "[34]" |  "[35]" |  "[36]" |  "[37]" |  "[38]" |  "[39]" |  "[40]" |
 "[41]" |  "[42]" |  "[43]" |  "[44]" |  "[45]" |  "[46]" |  "[47]" |  "[48]" |  "[49]" |  "[50]" |
 "[51]" |  "[52]" |  "[53]" |  "[54]" |  "[55]" |  "[56]" |  "[57]" |  "[58]" |  "[59]" |  "[60]" |
 "[61]" |  "[62]" |  "[63]" |  "[64]" |  "[65]" |  "[66]" |  "[67]" |  "[68]" |  "[69]" |  "[70]" |
 "[71]" |  "[72]" |  "[73]" |  "[74]" |  "[75]" |  "[76]" |  "[77]" |  "[78]" |  "[79]" |  "[80]" |
 "[81]" |  "[82]" |  "[83]" |  "[84]" |  "[85]" |  "[86]" |  "[87]" |  "[88]" |  "[89]" |  "[90]" |
 "[91]" |  "[92]" |  "[93]" |  "[94]" |  "[95]" |  "[96]" |  "[97]" |  "[98]" |  "[99]" | "[100]" |
"[101]" | "[102]" | "[103]" | "[104]" | "[105]" | "[106]" | "[107]" | "[108]" | "[109]" | "[110]" |
"[111]" | "[112]" | "[113]" | "[114]" | "[115]" | "[116]" | "[117]" | "[118]" | "[119]" | "[120]" |
"[121]" | "[122]" | "[123]" | "[124]" | "[125]" | "[126]" | "[127]" | "[128]" | "[129]" | "[130]" |
"[131]" | "[132]" | "[133]" | "[134]" | "[135]" | "[136]" | "[137]" | "[138]" | "[139]" | "[140]" |
"[141]" | "[142]" | "[143]" | "[144]" | "[145]" | "[146]" | "[147]" | "[148]" | "[149]" | "[150]" |
"[151]" | "[152]" | "[153]" | "[154]" | "[155]" | "[156]" | "[157]" | "[158]" | "[159]" | "[160]" |
"[161]" | "[162]" | "[163]" | "[164]" | "[165]" | "[166]" | "[167]" | "[168]" | "[169]" | "[170]" |
"[171]" | "[172]" | "[173]" | "[174]" | "[175]" | "[176]" | "[177]" | "[178]" | "[179]" | "[180]" |
"[181]" | "[182]" | "[183]" | "[184]" | "[185]" | "[186]" | "[187]" | "[188]" | "[189]" | "[190]" |
"[191]" | "[192]" | "[193]" | "[194]" | "[195]" | "[196]" | "[197]" | "[198]" | "[199]" | "[200]" |
"[201]" | "[202]" | "[203]" | "[204]" | "[205]" | "[206]" | "[207]" | "[208]" | "[209]" | "[210]" |
"[211]" | "[212]" | "[213]" | "[214]" | "[215]" | "[216]" | "[217]" | "[218]" | "[219]" | "[220]" |
"[221]" | "[222]" | "[223]" | "[224]" | "[225]" | "[226]" | "[227]" | "[228]" | "[229]" | "[230]" |
"[231]" | "[232]" | "[233]" | "[234]" | "[235]" | "[236]" | "[237]" | "[238]" | "[239]" | "[240]" |
"[241]" | "[242]" | "[243]" | "[244]" | "[245]" | "[246]" | "[247]" | "[248]" | "[249]" | "[250]" |
"[251]" | "[252]" | "[253]" | "[254]" | "[255]"
];
star = kBytes*;
export r = CDRewrite[("and":"&&")
        | ("or":"||")
        | ("to":"->")
        | ("a":"A")
        | ("an":"AN"), "", "", star] @
    CDRewrite[ ("b":"B")
        | ("br":"BR")
        | ("ba":"BA")
        | ("bro":"BRO")
        | ("bac":"BAC")
        | ("back":"BACK"), "", "", star] @
    CDRewrite[ "", "", "", star ] @
    CDRewrite[ "", "", "", star ] @
    CDRewrite[ "", "", "", star ] ;
```

We downloaded a large file from 
https://github.com/mariomka/regex-benchmark/blob/master/input-text.txt .
In both cases we will read the input line by line and evaluate it only one line at a time. 
In Solomonoff it is done using the command
```
/eval_file @r input-text.txt
```
which results in
```
Took 7457 milliseconds (966 was consumed by I/O, 6491 was spent on evaluation). Number of lines: 206215
```
(remember that due to JIT, the first run is always slower, hence we run the command twice and take the second result)

If we use `/eval_tabular` this result gets further optimised into

```
/eval_tabular 65536 @r input-text.txt
Took 3972 milliseconds (891 was consumed by I/O, 3081 was spent on evaluation). Number of lines: 206215
```

In Thrax the same can be achieved with
```
time cat input-text.txt | thraxrewrite-tester  --rules=r --far=t.far
```
which results in 
```
real	25m55.602s
user	24m58.568s
sys	0m12.393s
```

Solomonoff is a clear winner by a several magnitudes

