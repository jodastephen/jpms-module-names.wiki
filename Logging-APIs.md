There are six major logging projects that need to be resolved for Java 9 modules (JPMS):

* JUL (Java Util Logging)
* JCL (Commons Logging)
* Log4J v1.x
* Log4J v2.x
* SLF4J
* Logback

## APIs

A library must be written against one or these (more than one is possible, but not sensible). Packages from these modules will be exported.

| Team  | Jar             | Module name | Notes |
|-------|-----------------|-------------|-------|
| Java  | java-logging    | `java.logging` | Part of the JDK |
| JCL   | commons-logging | `org.apache.commons.logging` | |
| L4J1  | log4j           | `org.apache.log4j` | v1.x API |
| L4J2  | log4j-api       | `org.apache.logging.log4j` | v2.x API |
| SLF4J | slf4j-api       | `org.slf4j`| |

## Replacers

These replace the API of another project. As such, they must have the same package and module name as the original API.

| Team  | Jar                | Module name | Depends on | Notes |
|-------|--------------------|-------------|------------|-------|
| L4J2  | log4j-1.2-api      | `org.apache.log4j` | log4j-core, log4j-api | Send messages to L4J2 |
| SLF4J | jcl-over-slf4j     | `org.apache.commons.logging` | slf4j-api | Send messages to SLF4J  |
| SLF4J | log4j-over-slf4j   | `org.apache.log4j` | slf4j-api | Send messages to SLF4J |

## Bridges

These use the API of another project to forward messages to a different API. These depend on the original API jar file. These do not export any packages.

Jar files like this, that perform a task if present but have no API, are a bit of a pain, because they need to be added to the dependency tree somehow. Realistically, this can only be done by the application's `module-info`, so they must have a unique module name.

| Team  | Jar                | Module name | Depends on | Notes |
|-------|--------------------|-------------|------------|-------|
| L4J2  | log4j-jul          | `org.apache.logging.log4j.jul` | log4j-api | Send messages to Log4J 2.x |
| L4J2  | log4j-jcl          | `org.apache.logging.log4j.jcl` | commons-logging, log4j-api | Send messages to Log4J 2.x |
| SLF4J | jul-to-slf4j       | `org.slf4j.bridge` | slf4j-api | Send messages to SLF4J  |

## Log4J2 Implementations

These implement the `log4j-api` API. There are two module naming options:

1) All modules have the same name (deployer can change logging implementation without recompiling application)
2) All modules have different names (application locks in the implementation)

Discussion favoured option 2. See [here](http://mail.openjdk.java.net/pipermail/jigsaw-dev/2017-October/013283.html) and [here](http://mail.openjdk.java.net/pipermail/jigsaw-dev/2017-October/013285.html).

#### Option 1:

| Team  | Jar                | Module name | Depends on | Notes |
|-------|--------------------|-------------|------------|-------|
| L4J2  | log4j-core         | `org.apache.logging.log4j.impl` | many optional deps | |
| L4J2  | log4j-to-slf4j     | `org.apache.logging.log4j.impl` | slf4j-api | |

#### Option 2:

| Team  | Jar                | Module name | Depends on | Notes |
|-------|--------------------|-------------|------------|-------|
| L4J2  | log4j-core         | `org.apache.logging.log4j.core` | many optional deps | |
| L4J2  | log4j-to-slf4j     | `org.apache.logging.slf4j` | slf4j-api | |

## SLF4J Implementations

These implement the `slf4j-api` API. There are two module naming options:

1) All modules have the same name (deployer can change logging implementation without recompiling application)
2) All modules have different names (application locks in the implementation)

Discussion favoured option 2. See [here](http://mail.openjdk.java.net/pipermail/jigsaw-dev/2017-October/013283.html) and [here](http://mail.openjdk.java.net/pipermail/jigsaw-dev/2017-October/013285.html).

#### Option 1:

| Team  | Jar                | Module name | Depends on | Notes |
|-------|--------------------|-------------|------------|-------|
| SLF4J | slf4j-jcl          | `org.slf4j.impl` | commons-logging | |
| SLF4J | slf4j-jdk14        | `org.slf4j.impl` | | |
| SLF4J | slf4j-log4j12      | `org.slf4j.impl` | log4j | Also includes package `org.apache.log4j` |
| SLF4J | slf4j-nop          | `org.slf4j.impl` | |
| SLF4J | slf4j-simple       | `org.slf4j.impl` | |
| L4J2  | log4j-sl4j-impl    | `org.slf4j.impl` | log4j-api | Also includes package `org.apache.logging.slf4j` |
| LB    | logback-classic    | `org.slf4j.impl` | slf4j-api, logback-core | Also includes package `ch.qos.logback.classic` |

#### Option 2:

| Team  | Jar                | Module name | Depends on | Notes |
|-------|--------------------|-------------|------------|-------|
| SLF4J | slf4j-jcl          | `org.slf4j.impl.jcl` | commons-logging | |
| SLF4J | slf4j-jdk14        | `org.slf4j.impl.jul` | | |
| SLF4J | slf4j-log4j12      | `org.slf4j.impl.log4j12`  | log4j | Also includes package `org.apache.log4j` |
| SLF4J | slf4j-nop          | `org.slf4j.impl.nop` | |
| SLF4J | slf4j-simple       | `org.slf4j.impl.simple` | |
| L4J2  | log4j-sl4j-impl    | `org.apache.logging.slf4j` | log4j-api | |
| LB    | logback-classic    | `ch.qos.logback.classic`| slf4j-api, logback-core | |

## Other jar files

* slf4j-log4j12 - package name clash
* osgi-over-slf4j - OSGi and JPMS clash
* slf4j-ext - package name clash
* slf4j-migrator - separate tool
* log4j-appserver - Forward Tomcat messages
* log4j-flume-ng - write out to Flume
* log4j-iostreams - write out to IO
* log4j-jmx-gui - GUI
* log4j-nosql - write out to NoSql database
* log4j-osgi - OSGi and JPMS clash
* log4j-taglib - taglibs
* log4j-web - web application integration
