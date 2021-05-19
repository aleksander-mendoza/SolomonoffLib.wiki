Solomonoff supports various machine learning algorithms. Unlike statistical learning approaches (like linear regression, principal component analysis, singular value decomposition, Markov chains, neural networks, support vector machines), learning of finite state automata is based on more logical approaches (Kolmogorov complexity and grammatical inductive inference).


### Compression

There is a compression method based on OSTIA algorithm. The only twist is that, while standard OSTIA merges states in way that expands recognised formal language, here the language stays constant. This is achieved by treating every neutral state as if it was a rejecting state.

Here is an example

```
>f = ostiaMaxDeepOverlapCompress!('zéro':'0','un':'1','deux':'2','trois':'3','quatre':'4','cinq':'5','six':'6','sept':'7','huit':'8','neuf':'9','dix':'10','onze':'11','douze':'12','treize':'13','quatorze':'14','quinze':'15','seize':'16','dix-sept':'17','dix-huit':'18','dix-neuf':'19','vingt':'20','vingt et un':'21','vingt-deux':'22','vingt-trois':'23','vingt-quatre':'24','vingt-cinq':'25','vingt-six':'26','vingt-sept':'27','vingt-huit':'28','vingt-neuf':'29','trente':'30','Trente et un':'31','Trente-deux':'32','Trente-trois':'33','Trente-quatre':'34','Trente-cinq':'35','Trente-six':'36','Trente-sept':'37','Trente-huit':'38','Trente-neuf':'39','quarante':'40','quarante et un':'41','quarante-deux':'42','quarante-trois':'43','quarante-quatre':'44','quarante-cinq':'45','quarante-six':'46','quarante-sept':'47','quarante-huit':'48','quarante-neuf':'49','cinquante':'50','cinquante et un':'51','cinquante-deux':'52','cinquante-trois':'53','cinquante-quatre':'54','cinquante-cinq':'55','cinquante-six':'56','cinquante-sept':'57','cinquante-huit':'58','cinquante-neuf':'59','soixante':'60','soixante et un':'61','soixante-deux':'62','soixante-trois':'63','soixante-quatre':'64','soixante-cinq':'65','soixante-six':'66','soixante-sept':'67','soixante-huit':'68','soixante-neuf':'69','soixante-dix':'70','soixante-et-onze':'71','soixante-douze':'72','soixante-treize':'73','soixante-quatorze':'74','soixante-quinze':'75','soixante-seize':'76','soixante-dix-sept':'77','soixante-dix-huit':'78','soixante-dix-neuf':'79','quatre-vingts':'80','quatre-vingt-un':'81','quatre-vingt-deux':'82','quatre-vingt-trois':'83','quatre-vingt-quatre':'84','quatre-vingt-cinq':'85','quatre-vingt-six':'86','quatre-vingt-sept':'87','quatre-vingt-huit':'88','quatre-vingt-neuf':'89','quatre-vingt-dix':'90','quatre-vingt-onze':'91','quatre-vingt-douze':'92','quatre-vingt-treize':'93','quatre-vingt-quatorze':'94','quatre-vingt-quinze':'95','quatre-vingt-seize':'96','quatre-vingt-dix-sept':'97','quatre-vingt-dix-huit':'98','quatre-vingt-dix-neuf':'99','cent':'100')
Took 1498 miliseconds
>/size f
112
```

It tries to exploit regularities in french numerals, which yields much smaller automata. Compare it with naively performing union

```
>u = 'zéro':'0'|'un':'1'|'deux':'2'|'trois':'3'|'quatre':'4'|'cinq':'5'|'six':'6'|'sept':'7'|'huit':'8'|'neuf':'9'|'dix':'10'|'onze':'11'|'douze':'12'|'treize':'13'|'quatorze':'14'|'quinze':'15'|'seize':'16'|'dix-sept':'17'|'dix-huit':'18'|'dix-neuf':'19'|'vingt':'20'|'vingt et un':'21'|'vingt-deux':'22'|'vingt-trois':'23'|'vingt-quatre':'24'|'vingt-cinq':'25'|'vingt-six':'26'|'vingt-sept':'27'|'vingt-huit':'28'|'vingt-neuf':'29'|'trente':'30'|'Trente et un':'31'|'Trente-deux':'32'|'Trente-trois':'33'|'Trente-quatre':'34'|'Trente-cinq':'35'|'Trente-six':'36'|'Trente-sept':'37'|'Trente-huit':'38'|'Trente-neuf':'39'|'quarante':'40'|'quarante et un':'41'|'quarante-deux':'42'|'quarante-trois':'43'|'quarante-quatre':'44'|'quarante-cinq':'45'|'quarante-six':'46'|'quarante-sept':'47'|'quarante-huit':'48'|'quarante-neuf':'49'|'cinquante':'50'|'cinquante et un':'51'|'cinquante-deux':'52'|'cinquante-trois':'53'|'cinquante-quatre':'54'|'cinquante-cinq':'55'|'cinquante-six':'56'|'cinquante-sept':'57'|'cinquante-huit':'58'|'cinquante-neuf':'59'|'soixante':'60'|'soixante et un':'61'|'soixante-deux':'62'|'soixante-trois':'63'|'soixante-quatre':'64'|'soixante-cinq':'65'|'soixante-six':'66'|'soixante-sept':'67'|'soixante-huit':'68'|'soixante-neuf':'69'|'soixante-dix':'70'|'soixante-et-onze':'71'|'soixante-douze':'72'|'soixante-treize':'73'|'soixante-quatorze':'74'|'soixante-quinze':'75'|'soixante-seize':'76'|'soixante-dix-sept':'77'|'soixante-dix-huit':'78'|'soixante-dix-neuf':'79'|'quatre-vingts':'80'|'quatre-vingt-un':'81'|'quatre-vingt-deux':'82'|'quatre-vingt-trois':'83'|'quatre-vingt-quatre':'84'|'quatre-vingt-cinq':'85'|'quatre-vingt-six':'86'|'quatre-vingt-sept':'87'|'quatre-vingt-huit':'88'|'quatre-vingt-neuf':'89'|'quatre-vingt-dix':'90'|'quatre-vingt-onze':'91'|'quatre-vingt-douze':'92'|'quatre-vingt-treize':'93'|'quatre-vingt-quatorze':'94'|'quatre-vingt-quinze':'95'|'quatre-vingt-seize':'96'|'quatre-vingt-dix-sept':'97'|'quatre-vingt-dix-huit':'98'|'quatre-vingt-dix-neuf':'99'|'cent':'100'
Took 396 miliseconds
>/size u
1217
```

or with a dictionary

```
>d = dict!('zéro':'0','un':'1','deux':'2','trois':'3','quatre':'4','cinq':'5','six':'6','sept':'7','huit':'8','neuf':'9','dix':'10','onze':'11','douze':'12','treize':'13','quatorze':'14','quinze':'15','seize':'16','dix-sept':'17','dix-huit':'18','dix-neuf':'19','vingt':'20','vingt et un':'21','vingt-deux':'22','vingt-trois':'23','vingt-quatre':'24','vingt-cinq':'25','vingt-six':'26','vingt-sept':'27','vingt-huit':'28','vingt-neuf':'29','trente':'30','Trente et un':'31','Trente-deux':'32','Trente-trois':'33','Trente-quatre':'34','Trente-cinq':'35','Trente-six':'36','Trente-sept':'37','Trente-huit':'38','Trente-neuf':'39','quarante':'40','quarante et un':'41','quarante-deux':'42','quarante-trois':'43','quarante-quatre':'44','quarante-cinq':'45','quarante-six':'46','quarante-sept':'47','quarante-huit':'48','quarante-neuf':'49','cinquante':'50','cinquante et un':'51','cinquante-deux':'52','cinquante-trois':'53','cinquante-quatre':'54','cinquante-cinq':'55','cinquante-six':'56','cinquante-sept':'57','cinquante-huit':'58','cinquante-neuf':'59','soixante':'60','soixante et un':'61','soixante-deux':'62','soixante-trois':'63','soixante-quatre':'64','soixante-cinq':'65','soixante-six':'66','soixante-sept':'67','soixante-huit':'68','soixante-neuf':'69','soixante-dix':'70','soixante-et-onze':'71','soixante-douze':'72','soixante-treize':'73','soixante-quatorze':'74','soixante-quinze':'75','soixante-seize':'76','soixante-dix-sept':'77','soixante-dix-huit':'78','soixante-dix-neuf':'79','quatre-vingts':'80','quatre-vingt-un':'81','quatre-vingt-deux':'82','quatre-vingt-trois':'83','quatre-vingt-quatre':'84','quatre-vingt-cinq':'85','quatre-vingt-six':'86','quatre-vingt-sept':'87','quatre-vingt-huit':'88','quatre-vingt-neuf':'89','quatre-vingt-dix':'90','quatre-vingt-onze':'91','quatre-vingt-douze':'92','quatre-vingt-treize':'93','quatre-vingt-quatorze':'94','quatre-vingt-quinze':'95','quatre-vingt-seize':'96','quatre-vingt-dix-sept':'97','quatre-vingt-dix-huit':'98','quatre-vingt-dix-neuf':'99','cent':'100')
Took 37 miliseconds
>/size d
434
```

It is also possible to compress large datasets that are generated procedurally. [Here for example we have a script](/aleksander-mendoza/SolomonoffLib/blob/master/library/src/test/resources/f/fr_numerals.py) that generates french numbers from 1 to 999. This is the beginning of its output:
```
$ python3 library/src/test/resources/f/fr_numerals.py 1000 | head
un	1
deux	2
trois	3
quatre	4
cinq	5
six	6
sept	7
huit	8
neuf	9
dix	10
```
We can easily use this to train automata using the following command:
```
>f = activeLearningFromDataset!('algorithm':'ostia_compress','firstBatchCount':'-1','batchSize':'5','datasetPath':'library/src/test/resources/f/fr_numerals.py','arg':'1000')
Learning iteration 1 took 53 miliseconds and used 1090 examples
Learning used 1090 example(s)
Validated against 0 remaining example(s)
Total number of examples is 1090
Learning used 100.0% of examples
The model might have a very large generalization error
You should consider providing more examples
Took 330 miliseconds
>/size f
137
```
The parameter `algorithm` tells us which method to use for inference. In this case we take a simple compression algorithm based on OSTIA.
The `firstBatchCount` tells how much input to load for the first iteration. By default it's `0`, which does not pre-load. Here we put `-1` which tells to load everything (and so the total number of possible iterations will be 1). Here we can see that all 1090 samples have been
used at start (there are 1090 instead of 999 because french number `100` can be written either as `cent` or `un cent`).
If we had taken `'firstBatchCount':'30'`, then the first iteration would use `30` and then the second one would take `firstBatchCount+batchSize=35`. Third one would be `40`, fourth `45` and so on, until all samples were successfully inferred.  

Here is another example showing compression of a million french numerals
```
f = activeLearningFromDataset!('algorithm':'ostia_compress','firstBatchCount':'-1','batchSize':'5','datasetPath':'library/src/test/resources/f/fr_numerals.py','arg':'1000000')
Learning iteration 1 took 10961 miliseconds and used 1190281 examples
Learning used 1190281 example(s)
Validated against 0 remaining example(s)
Total number of examples is 1190281
Learning used 100.0% of examples
The model might have a very large generalization error
You should consider providing more examples
Took 18041 miliseconds
>/size f
294
```
