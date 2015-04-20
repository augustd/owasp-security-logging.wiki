The OWASP Security Logging API was built on top of Logback. Logback is intended as a successor to the popular Log4j project, picking up where Log4j leaves off. 

The OWASP Security Logging API is compatible with projects that use Log4j. However, certain features of the API may not work: 

* Filters
* Masks

We are actively developing Log4j-native versions of this functionality. This functionality should become available around April-May 2015. 

In order to use OWASP Security Logging with a Log4j based project, add the following Maven dependency (you will need to provide your own Log4J dependency): 

```xml
    <dependency>
        <groupId>org.owasp</groupId>
        <artifactId>security-logging</artifactId>
        <version>LATEST</version>
        <exclusions>
            <exclusion>
                <groupId>ch.qos.logback</groupId>
                <artifactId>logback-classic</artifactId>
            </exclusion>
            <exclusion>
                <groupId>ch.qos.logback</groupId>
                <artifactId>logback-access</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
```