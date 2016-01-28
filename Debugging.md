To look for possible memory leaks, I am using VisualVM (it comes with JDK).

To enable remote connection, I have done the following in the web server:
  * Created a _jstatd.all.policy_ file:
```
grant codebase "file:[path_to_jvm]/lib/tools.jar" {
   permission java.security.AllPermission;
};
```
  * Configure _CATALINA\_OPTS_ in _tomcat.conf_ with something like this:
```
CATALINA_OPTS="-Dcom.sun.management.jmxremote=true -Dcom.sun.management.jmxremote.port=5555 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false -Djava.rmi.server.hostname=192.168.34.202
```
 * Restart tomcat: ``systemctl restart tomcat``
 * Run jstatd: ``jstatd -p 12345 -J-Djava.security.policy=[path]/jstatd.all.policy``