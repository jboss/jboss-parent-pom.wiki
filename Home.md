Welcome to the jboss-parent-pom wiki!

These pages provide some basic information about what the jboss parent POM is, and how you can use it.

What is it?
-----------
The JBoss parent POM provides default configuration for JBoss Maven builds.
 
* Default versions for the most commonly used Maven plugins
* Manifest configuration for the jar and assembly plugins
* Profiles for generating source jars, and enforcing a minimum Maven version
* Distribution Management configuration for deploying to the JBoss.org Maven repositories

How to use it?
--------------
Start out by adding the parent configuration to your pom.
    <parent>
        <groupId>org.jboss</groupId>
        <artifactId>jboss-parent</artifactId>
        <version>6-beta-2</version>
    </parent>

Depending on the needs of your build, you can customize the plugins and other settings using properties.


