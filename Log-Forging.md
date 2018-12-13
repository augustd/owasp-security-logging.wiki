A key function of any security logging library is to prevent attackers from [forging log entries](https://www.owasp.org/index.php/Log_Injection) by submitting input containing CRLF characters. 

**Log4J:**

For Log4J, we recommend using the built-in `%encode` function with the CRLF encoding scheme in your PatternLayout: 

```
<PatternLayout pattern="%d{HH:mm:ss.SSS} %marker [%t] %-5level %logger{36} - %encode{%msg}{CRLF}%n"/>
```

**Logback:**

Logback does not have a built-in CRLF encoder, so the library provides the `CRLFConverter` class. First you must initialize it in your configuration: 

```
<conversionRule conversionWord="crlf"
                converterClass="org.owasp.security.logging.mask.CRLFConverter">
```

Then use the `%crlf` function in the PatternLayout: 

```
<layout class="ch.qos.logback.classic.PatternLayout">
    <Pattern>STDOUT %d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %crlf(%msg) %n
    </Pattern>
</layout> 
```