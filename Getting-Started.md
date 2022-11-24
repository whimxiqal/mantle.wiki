Mantle allows you to create an ANTLR grammar file and generate most of the code that will parser users' commands. Your job will to be to write the grammar file and then to implement the specific "visitor" class that defines all the different commands that a user can actually type.

# Add Mantle to Your Project

For `[platform]`, current options are:
* `common`: For all core Mantle functionality. For multi-platform projects, this should be in your "common" equivalent project. For single-platform project, include this in your build file along with the platform-specific dependency.
* `bukkit`: For bukkit/spigot/paper projects.
* `sponge8`: For sponge projects using API 8

> Note: You must include the `common` Mantle library and the platform-specific library in your final JAR. Use a shading tool to do this.

> For multi-platform projects, you should use the `common` library versus the platform-specific libraries in your appropriate subprojects.

## Gradle

**build.gradle**
```
plugins {
  id 'antlr'
  id 'com.github.johnrengelman.shadow' version '7.0.0'
}

repositories {
  mavenCentral()
}

dependencies {
  antlr 'org.antlr:antlr4:4.9.3'
  implementation 'me.pietelite.mantle:[platform]:[version]'
}

generateGrammarSource {
  arguments += ["-visitor", "-lib", "src/main/antlr/path/to/antlr/file/", "-package", "your.project.package"]
}

shadowJar {
  relocate 'me.pietelite.mantle', 'me.pietelite.journey.libs.mantle'
  relocate 'org.antlr', 'me.pietelite.journey.libs.antlr'
}
```

## Maven
**pom.xml**: Work in progress. Gradle is recommended.
```
<project ...>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>3.1.1</version>
                <configuration>
                    <dependencyReducedPomLocation>${project.build.directory}/dependency-reduced-pom.xml
                    </dependencyReducedPomLocation>
                    <relocations>
                        <relocation>
                            <pattern>me.pietelite.mantle</pattern>
                            <shadedPattern>com.yourplugin.lib.mantle</shadedPattern>
                        </relocation>
                        <relocation>
                            <pattern>org.antlr</pattern>
                            <shadedPattern>com.yourplugin.lib.antlr</shadedPattern>
                        </relocation>
                    </relocations>
                </configuration>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <configuration>
                            <minimizeJar>true</minimizeJar>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

    <repositories>
        ...
        <repository>
            <id>sonatype</id>
            <url>https://oss.sonatype.org/content/groups/public/</url>
        </repository>
    </repositories>

    <dependencies>
        ...
        <dependency>
            <groupId>me.pietelite.mantle</groupId>
            <artifactId>[platform]</artifactId>
            <version>[version]</version>
            <scope>compile</scope>
        </dependency>
        <dependency>
            <groupId>org.antlr</groupId>
            <artifactId>antlr4</artifactId>
            <version>4.9.3</version>
            <scope>compile</scope>
        </dependency>
    </dependencies>
</project>
```

# Create Grammar File
> [Look here](https://github.com/antlr/antlr4/blob/master/doc/index.md) to get a detailed education on ANTLR4; this tutorial will only touch on a few relevant topics.

Start by creating your grammar file in your project at `yourproject/src/main/antlr/com/your/artifict/id/PluginName.g4`. If your artifact id was `net.minecraft`, and your project was called `Creeper`, you may put the file at `creeper/src/main/antlr/net/minecraft/Creeper.g4`.

The actual file will contain a series of definitions of rules. Each rule basically defines what kind of other rules or "tokens" can come after it, where tokens are just text.

Unless you already know how to use ANTLR, put this at the *end* of your file:
```
// MANTLE NODES
identifier: ID | SINGLE_QUOTE ID+ SINGLE_QUOTE | DOUBLE_QUOTE ID+ DOUBLE_QUOTE;
ID: [a-zA-Z0-9\-_]+;
ID_SET: ID (COMMA ID)+;
COMMA: ',';
SINGLE_QUOTE: '\'';
DOUBLE_QUOTE: '"';
WS : [ \t\r\n]+ -> channel(HIDDEN); // skip spaces, tabs, newlines
// END MANTLE NODES
```

These are good rules and tokens to have for your custom rules and will also setup the ANTLR parsing appropriately. Use the `identifier` rule wherever there is a custom parameter.

[Look at the test module](https://github.com/pietelite/mantle/blob/main/common/src/test/antlr/me/pietelite/mantle/common/Crust.g4) of the project to see what a possible ANTLR file may look like.

# Generate Code
Use ANTLR processes to "generate grammar source". The generated code should appear in `build/generated-src/`.

# Implement command connector
Implement a Mantle `CommandConnector`. You can use `CommandConnector.builder()`. Use the generated lexer and parser to populate those fields in the command connector. It is recommended that you implement the executor in a separate file. Implement your grammar's generated "BaseVisitor" class to return from the executor.

# Register your command connector
Use the platform-specific command registrar to register your command connector. Then you are done!
