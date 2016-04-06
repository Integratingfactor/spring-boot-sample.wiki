## Need to use flexible environment
Spring boot apps can run in flexible environment, using custom app configuration as following:
* pom.xml should still build a war file (to package everything together)  
_(documented option to use thick/all-in-one jar does not works)_
* app.yaml should specify runtime as custom:  
```
runtime: custom
vm: true
threadsafe: true
health_check:
  enable_health_check: False
```
* Dockerfile should specify custizations to deploy and run spring boot app on top of google's JDK8 flavored container:
```
FROM gcr.io/google_appengine/openjdk8
VOLUME /tmp
ADD spring-boot-sample-0.1.0.war app.war
ENTRYPOINT [ "java","-Djava.security.egd=file:/dev/./urandom","-jar","/app.war"]
```

## Need to add log4j logging to stdout
Logs are available at usual location, just look for "stdout" instead of "request_log"

## Figure out session ID and Cache issues
It seems authentication information is not getting persisted with http session.  
Also, CSRF token is getting error.

So, it seems like some caching is happening, need to figure that out and disable that.
