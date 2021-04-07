List of contents

- [Quick guide](#quick-guide)
- [Artifacts and dependencies](#artifacts-and-dependencies)
- [Advanced](#advanced)

### Quick guide

While REPL is the most comfortable interface for quick and easy experimenting, Solomonoff can also be integrated into any existing software using Java code. There is also an experimental Rust implementation but it's still in an early stage of development.

Solomonoff library has two packages:

- `net.alagris.lib` - this one is meant to be used by end users and it forms stable, user-friendly API.
- `net.alagris.core` - this one is made public for more advanced users, but it's not stable. There is no backward-compatibility guaranteed. Breaking changes may appear without prior notice and the overall API is far from being user-friendly.

In order to initialise the compiler we need to specify, which implementation to use. There are (as of now) two choices

```
ArrayBacked compiler = new ArrayBacked(Config.config());
// or
HashMapBacked compiler = new HashMapBacked(Config.config());
```
This specifies which data structure should be used to store the outgoing transitions of each edge. The `ArrayBacked` implementation is much faster and consumes less memory. `HashMapBacked` is a good choice only in the scenarios when we wish to do more advanced operations and manually lookup transitions. Most likely `HashMapBacked` will become deprecated in the future.

In order to parse some regular expression we need to run

```
compiler.parse(CharStreams.fromString("some code here"));
```
Alternatively we may parse code from file
```
compiler.parse(CharStreams.fromFileName("path/to/file.mealy"));
```
It's possible to parse multiple sources one by one.
```
compiler.parse(CharStreams.fromString("x = '1'"));
compiler.parse(CharStreams.fromString("y = x '2'"));
compiler.parse(CharStreams.fromString("z = y '3'"));
```
It works equivalently to concatenating all the strings/files into one
```
compiler.parse(CharStreams.fromString("x = '1' y = x '2' z = y '3'"));
```


Once the source code has been compiled, any defined transducer can be executed using the below snippet
```
String output = compiler.run("transducerName", "input string");
```
It's possible to directly use integer sequences instead of Java strings
```
IntSeq input = new IntSeq("input string");
IntSeq output = compiler.run("transducerName", input);
```

In some cases, it might be necessary to obtain the instance of transducer itself. This can be done using
```
Var<?,?> var = compiler.getTransducer("transducerName");
```
The `Var` class contains the intermediate transducer `var.graph` as well as position of its definition `var.pos`.
The optimised transducer can be obtained by calling 
```
Specification.RangedGraph<Pos, Integer, E, P> ranged = tr.getOptimisedTransducer("transducerName");
```
Lazy pipelines an be obtained in a similar way

```
Pipeline<Pos, Integer, E, P, ?, ?> pipeline = tr.getPipeline("pipelineName");
```
It's important to specify the name without `@` prefix. The `@` symbol is implied by calling `getPipeline` function.
In order to evaluate a lazy pipeline, run
```
Seq<Integer> output = Pipeline.eval(compiler.specs, pipeline, new IntSeq("input"));
```
Sequence of integer can be turned back to a string using
```
String str = IntSeq.toUnicodeString(output);
```


Solomonoff has been designed with high extensibility in mind. 
In particular if there exists a mapping between integers and some other objects, then
the regular expressions could be easily used to work on such objects.
For example suppose there is some Java class
```
public class C{
   public C(int integer){
      // decode the class from integer
   }
   int encode(){
      // encode the class into an integer
   }
}
```
Then objects of such class could be converted into strings as follows
```
C[] stringOfObjects;
int[] stringOfInts = new int[stringOfObjects.length];
for(int i=0;i<stringOfObjects.length;i++)stringOfInts[i] = stringOfObjects[i].encode();
IntSeq output = compiler.run("transducerName", new IntSeq(stringOfInts));
C[] outputStringOfObjects = new C[output.size()];
for(int i=0;i<output.size();i++)outputStringOfObjects[i] = new C(output.at(i));
```

### Artifacts and dependencies

Maven

```
    <repositories>
        <repository>
            <id>solomonoff</id>
            <url>https://raw.github.com/aleksander-mendoza/SolomonoffLib/repository/</url>
        </repository>
    </repositories>
    
    <dependencies>
        <dependency>
		<groupId>org.antlr</groupId>
		<artifactId>antlr4-runtime</artifactId>
		<version>4.7.1</version>
	</dependency>
	<dependency>
		<groupId>solomonoff</groupId>
		<artifactId>solomonoff</artifactId>
		<version>2.8</version>
	</dependency>
   </dependencies>   
```

Gradle

```

    repositories {
        maven { url "https://raw.github.com/aleksander-mendoza/SolomonoffLib/repository/" }
    }
    
    dependencies {
        compile group: 'solomonoff', name: 'solomonoff', version:'2.8'
        compile group: 'org.antlr', name: 'antlr4-runtime', version:'4.7.1'
    }

```

### Advanced

If you wish to do something extraordinary, feel free to dive into `net.alagris.core`. Solomonoff follows a bit unusual convention. Almost everything is made public. There is no point in preventing the user
from accessing internals. Most of the functions are pure and do not have any associated state. 
Solomonoff's code ignores the concept of encapsulation or even the very existence of object-oriented programming.
The primary paradigm guiding compiler's development is functional with some inspiration from 
linear types. More details can be found in our [technical documentation](/aleksander-mendoza/SolomonoffLib/blob/master/docs/technical_documentation.pdf).
The code also makes heavy use of Hoare logic and tries to use assertions to validate all preconditions,
 postconditions and invariants.

  

