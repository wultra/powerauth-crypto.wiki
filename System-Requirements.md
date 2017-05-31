## PowerAuth 2.0 Server

### Deployment in Java Environment

PowerAuth 2.0 Server primary installation method is running the WAR package in the Java VM environment. This chapter provides detailed system requirements.

Following Java version is required:

- JRE 7 or 8, and
- Correctly installed Bouncy Castle provider, and
- JCE Unlimited Strength Jurisdiction Policy Files 8

It is suggested to deploy PowerAuth 2.0 in it's own instance of a Java Servlet Container. PowerAuth 2.0 Server is currently tested with following container technolgies:

- Apache Tomcat 8 or newer, or
- JBoss Wildfly 9 or newer, or
- IBM WebSphere 8.5.5.10 or newer

PowerAuth 2.0 supports any JPA2 compatible database and it is tested with:

- Oracle Database 11g or 12c, or
- MySQL 5.5 or newer, or
- PostgreSQL 9.5.4 or newer

When deploying the PowerAuth 2.0 Server, plese follow the specifics of your application server.

Of course, you can also run the PowerAuth 2.0 Server without the servler container (as an executable WAR file) - in this case, you need to make sure to place appropriate libraries on Java classpath.

Deployment is described in details in a separate documentation:

- [[Deploying PowerAuth 2.0 Server|Deploying-PowerAuth-2.0-Server]]

### Deployment in Docker

You can also deploy PowerAuth 2.0 Server in Docker. This is especially convenient for development.

You need following software versions:

- Docker 17.3.1 or newer, and
- Docker Compose 1.11.2 or newer, and
- Unix-based operating system, preferrably Mac OS, or any stable Linux distribution

Deployment is described in a separate documentation:

- [Docker Images for PowerAuth 2.0](https://github.com/lime-company/lime-security-powerauth-docker)
