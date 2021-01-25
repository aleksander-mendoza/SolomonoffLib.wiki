
#### Programmatic usage from java API

You can very easily use the compiler with Java API

    final OptimisedHashLexTransducer compiled = new OptimisedHashLexTransducer(
                    CharStreams.fromFileName("some/file/path.mealy"),true);
    String output = compiled.run("function name","input string");


##### Maven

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

##### Gradle

    repositories {
        maven { url "https://raw.github.com/aleksander-mendoza/SolomonoffLib/repository/" }
    }
    
    dependencies {
        compile group: 'solomonoff', name: 'solomonoff', version:'1.2'
        compile group: 'org.antlr', name: 'antlr4-runtime', version:'4.7.1'
    }
