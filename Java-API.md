
Solomonoff library has two packages:

- `net.alagris.lib` - this one is meant to be used by end users and it forms stable, user-friendly API.
- `net.alagris.core` - this one is made public for more advanced users, but it's not stable. There is not backward-compatibility guaranteed. Breaking changes may appear without prior notice and the overall API is far from being user-friendly.

In order to initialise the compiler you need to specify which implementation you need. There are (as of now) two choices

```
ArrayBacked compiler = new ArrayBacked(Config.config());
// or
HashMapBacked compiler = new HashMapBacked(Config.config());
```

In order to parse some regular expression you need to run

```
compiler.parse(CharStreams.fromString("some code here"));
```
Alternatively you may parse code from file
```
compiler.parse(CharStreams.fromFileName("path/to/file.mealy"));
```
It's possible to parse multiple sources one by one.
```
compiler.parse(CharStreams.fromString("x = '1'"));
compiler.parse(CharStreams.fromString("y = x '2'"));
compiler.parse(CharStreams.fromString("z = y '3'"));
```
In order to run any transducer using the below snippet
```
String output = compiler.run("transducerName", "input string");
```
You may also use integer sequences instead of plain strings
```
IntSeq input = new IntSeq("input string");
IntSeq output = compiler.run("transducerName", input);
```
This feature comes in handy when you want to have a custom 
mapping between integers and some other objects.
For example you suppose there is some Java class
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
and then run
```
C[] stringOfObjects;
int[] stringOfInts = new int[stringOfObjects.length];
for(int i=0;i<stringOfObjects.length;i++)stringOfInts[i] = stringOfObjects[i].encode();
IntSeq output = compiler.run("transducerName", new IntSeq(stringOfInts));
C[] outputStringOfObjects = new C[output.size()];
for(int i=0;i<output.size();i++)outputStringOfObjects[i] = new C(output.at(i));
```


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
		<version>1.5</version>
	</dependency>
   </dependencies>   
```

Gradle

```

    repositories {
        maven { url "https://raw.github.com/aleksander-mendoza/SolomonoffLib/repository/" }
    }
    
    dependencies {
        compile group: 'solomonoff', name: 'solomonoff', version:'1.2'
        compile group: 'org.antlr', name: 'antlr4-runtime', version:'4.7.1'
    }

```

### Advanced

If you want to use do something extraordinary feel free to dive into `net.alagris.core`. Solomonoff follows a bit unusual convention. Almost everything is made public. We are not preventing the user
from accessing internals and we absolutely ignore the very concept of encapsulation. In fact Solomonoff
ignores existence of object-oriented programming, despite being written in Java. This code follows primarily
functional paradigm with mix of imperative. More details can be found in our [technical documentation](/aleksander-mendoza/SolomonoffLib/blob/master/docs/technical_documentation.pdf).

  

