The security logging framework supports 2 well-known logging formats : [syslog](https://en.wikipedia.org/wiki/Syslog) and [CEF(pdf)](https://kc.mcafee.com/resources/sites/MCAFEE/content/live/CORP_KNOWLEDGEBASE/78000/KB78712/en_US/CEF_White_Paper_20100722.pdf)

## syslog
`May 11 10:40:48 scrooge disk-health-nurse[26783]: [ID 702911 user.error] m:SY-mon-full-500 c:H : partition health measures for /var did not suffice - still using 96% of partition space`

Use Log4j2 [SyslogAppender](https://github.com/apache/logging-log4j2/blob/master/log4j-core/src/main/java/org/apache/logging/log4j/core/appender/SyslogAppender.java) or QOS [SyslogAppender](https://github.com/qos-ch/logback/blob/master/logback-classic/src/main/java/ch/qos/logback/classic/net/SyslogAppender.java)

## CEF - Common Event Format
`May 18 11:07:22 dsmhost CEF:0|Secure Company|Security Manager|5.4|600|Administrator Signed In|4|suser=Master `

Specify [CEFLoggingLayout](https://github.com/javabeanz/owasp-security-logging/blob/master/owasp-security-logging-logback/src/main/java/org/owasp/security/logging/layout/cef/CEFLoggingLayout.java) as the layout for your logger.

NOTE : this feature are only available for logback, not yet for log4j.

For more audit and forensic logging, see https://docs.pingidentity.com/bundle/pf_sm_managePingfederateLogs_pf83/page/concept/securityAuditLogging.html