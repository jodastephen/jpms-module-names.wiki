There are six major logging projects that need to be resolved for Java 9 modules (JPMS):

* JUL (Java Util Logging)
* JCL (Commons Logging)
* Log4J v1.x
* Log4J v2.x
* SLF4J
* Logback

## APIs

| Team | Jar             | Module name | Notes |
|------|-----------------|-------------|----|
| Java | java-logging    | `java.logging` | Part of the JDK |
| JCL  | commons-logging | `org.apache.commons.logging` | |
| L4J1 | log4j           | `org.apache.log4j` | v1.x API |
| L4J2 | log4j-api       | `org.apache.logging.log4j` | v2.x API |
| SL4J | slf4j-api       | `org.slf4j`| |

## Replacers

These replace the API of another project. As such, they must have the same package and module name as the original API.

| Team | Jar                | Module name | Depends on | Notes |
|------|--------------------|-------------|----|----|
| L4J2 | log4j-1.2-api      | `org.apache.log4j` | log4j-core, log4j-api | Send messages to Log4J v2.x |
| SL4J | jcl-over-slf4j     | `org.apache.commons.logging` | slf4j-api | Send messages to SLF4J  |
| SL4J | log4j-over-slf4j   | `org.apache.log4j` | slf4j-api | Send messages to SLF4J |

## Bridges

These use the API of another project to forward messages to a different API. These depend on the original API jar file.

| Team | Jar                | Module name | Depends on | Notes |
|------|--------------------|-------------|----|----|
| L4J2 | log4j-jul          | `org.apache.logging.log4j.jul` | log4j-api | Send messages to Log4J 2.x |
| L4J2 | log4j-jcl          | `org.apache.logging.log4j.jcl` | commons-logging, log4j-api | Send messages to Log4J 2.x |
| L4J2 | log4j-to-slf4j     | `org.apache.logging.log4j.to.slf4j` | slf4j-api, log4j-api | Send messages to SLF4J |
| SL4J | jul-to-slf4j       | `org.slf4j.bridge` | slf4j-api | Send messages to SLF4J  |

## Log4J2 Implementations

| Team | Jar                | Module name | Notes |
|------|--------------------|-------------|----|
| L4J2 | log4j-core         | `org.apache.logging.log4j.core` | |

## SLF4J Implementations

| Team | Jar                | Module name | Notes |
|------|--------------------|-------------|----|
| slf4j-android      | | |
| slf4j-jcl          | | |
| slf4j-jdk14        | | |
| slf4j-nop          | | |
| slf4j-simple       | | |
| log4j-sl4j-impl    | | Package `org.apache.logging.log4j.slf4j` & `org.slf4j.impl` |
| logback-classic    | | |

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
