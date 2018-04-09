
### Build requirements:

* Java 8 JDK: [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) or [OpenJDK](http://openjdk.java.net/install/)
* Projects needed in adjacent directories:
  * [nshmp-haz](https://github.com/usgs/nshmp-haz)
  * nshmp-haz-ws (this project)
  * [2014 NSHM for the Conterminous U.S.](https://github.com/usgs/nshm-cous-2014)
  * [2008 NSHM for the Conterminous U.S.](https://github.com/usgs/nshm-cous-2008)
  * [2007 NSHM for Alaska](https://github.com/usgs/nshm-ak-2007)
* Dependencies (managed by [Gradle](https://gradle.org)):
  * Java servlet support (e.g. [Apache Tomcat 8](https://tomcat.apache.org))
  * [Guava](http://code.google.com/p/guava-libraries/)
  * [Gson](https://code.google.com/p/google-gson/)

### Running:

Running *nshmp-haz-ws* services locally requires installation of a Java Servlet 3.1 container (e.g. [Apache Tomcat 8](https://tomcat.apache.org)). Once configured, executing:

```bash
cd /path/to/nshmp-haz-ws
./gradlew war
```

... creates a deployable [WAR](https://en.wikipedia.org/wiki/WAR_(file_format)) file in `nshmp-haz-ws/build/libs`.

#### To build, run, and test web applications using Eclipse, install:
* [Eclipse IDE for Java EE Developers](https://www.eclipse.org/downloads/eclipse-packages/)
* [Apache Tomcat 8.0](https://tomcat.apache.org)

Please see [`build.gradle`](https://github.com/usgs/nshmp-haz-ws/blob/master/build.gradle) for additional details on configuring paths to model directories.

#### Eclipse configuration and execution:
* Set the Java 8 JDK installation as the default: `Preferences > Java > Installed JREs`  
* Set up a Tomcat server: `Preferences > Server > Runtime Environments > Add...`  
* Import *nshmp-haz*: `File > Import > Gradle > Existing Gradle Project`  
* Import *nshmp-haz-ws*, also as a Gradle project.  
* `Window > Perspective > Open Perspective > Java Browsing`  
* Select *nshmp-haz-ws* in the `Package Explorer` tab.  
* `Run > Run As > Run on Server`  
