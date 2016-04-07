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

### Ok, upon comparing with pure appengine project, where _ah_session objects are persistet by appengine container, there is no such front end intelligence on flxible environment deployments.
Hence, need to implement a custom fileter, e.g. [Spring Session - Spring Boot](http://docs.spring.io/spring-session/docs/current/reference/html5/guides/boot.html) example. More details about this are at [Spring Session](http://docs.spring.io/spring-session/docs/current/reference/html5/) and [Next Generation Session Management with Spring Session](http://www.infoq.com/articles/Next-Generation-Session-Management-with-Spring-Session). We will need to use that example to implement something for GAE/memcache solution.

Using xmemcached client, with memcached daemon for saving/reading http session, including security context.

* need adding spring-session depenency
* need implementing memcache based session repository

### ERRR - memcache is not shared cache, so it does not help with multi instances
Tries using datastore, but then Objectify cannot be used because that requires google sdk API, which is not available with flex environment.

Trying out with native low level direct datastore access now, just to see.

### com.google.datastore.v1beta3.client.DatastoreException: The Cloud Datastore API is not enabled for the project if-idp-services, code=FAILED_PRECONDITION
Currently stuck at this. As per API management on google clout console, datastore API only has v1beta1 and v1beta2. There is no mention on v1beta3, so still searching.

Also, gcloud sdk utility has too many bugs, for e.g., name of env variable set by it for local datastore is different from what actual JAVA Datastore library expects.