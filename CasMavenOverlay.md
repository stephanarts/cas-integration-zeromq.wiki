Include the following dependencies in the pom.xml of your cas overlay:
```
<!--
CAS ZeroMQ Integration
-->
<dependency>
    <groupId>com.github.stephanarts</groupId>
    <artifactId>cas-server-integration-zeromq</artifactId>
    <type>jar</type>
    <scope>runtime</scope>
    <version>0.0.4</version>
</dependency>
<dependency>
    <groupId>org.zeromq</groupId>
    <artifactId>jeromq</artifactId>
    <version>0.3.4</version>
</dependency>
<dependency>
    <groupId>org.json</groupId>
    <artifactId>json</artifactId>
    <version>20140107</version>
</dependency>
```