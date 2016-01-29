This page describes interesting tools and articles to fix bugs or improve the web performance.

# Java memory
* [10 points about Java Heap Space or Java Heap Memory](http://javarevisited.blogspot.co.uk/2011/05/java-heap-space-memory-size-jvm.html)
* [OutOfMemory](http://www.kdgregory.com/index.php?page=java.outOfMemory)
* [Simple procedure to debug memory leaks](http://stackoverflow.com/a/10636703)
* [Book recommended in different articles](http://www.amazon.com/Java-Performance-Definitive-Scott-Oaks-ebook/dp/B00JLTOZVQ/ref=mt_kindle?_encoding=UTF8&me=)

# jmap and jhat

They both come with new JDKs.

* Make heap snapshot with _jmap_: 
```
 $ ps -ax | grep "tomcat"
 $ # Let us imagine that it is running in PID 29868
 $ sudo -u tomcat jmap -dump:file=dump.txt,format=b 29868
```
* Analyse it with _jhat_:
```
 $ # change the permissions of the file if necessary
 $ jhat -port 7000 /tmp/dump.txt
```
1. Open the host with the port you specified (by default, 7000) in the browser and explore data.


# VisualVM

VisualVM comes with new JDKs.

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

## Visual GC
 1. Open VisualVM
 1. Go to Tools > Plugins and install _Visual GC_
 1. You might need to reestart VisualVM