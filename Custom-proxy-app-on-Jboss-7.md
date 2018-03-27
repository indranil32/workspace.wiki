# Background Proxy app definition

1. Take requests from one fixed end
2. Contact a sequence of other services
3. Collate the responses
4. Respond back either in sync or async mode

Mostly proxies by definition should not maintain STATE of requests. But there can be requirements by virtue of which one request may end up having residues long after it has been served e.g KeepAlive/Heartbeat of some form. Also queuing up requests is something(most times a pitfall) which we tend to start designing with in this case.

In Java we can choosing REST, JMS or EJB, Thread Executors, pooling resources to implement such applications

But way before all these the most important thing we need to consider for High Performance Proxy design should be :

1. Number of services that the proxy needs to contact for collating the response
Something like this is always true :
 f(n) =  K.1/f(s) + ... where f(n) is the number of requests served per second and f(s) is the number of systems.
2. Responsiveness of each of the individual systems (f(s))
 f(n) = K.1/f(s) + E(s) + ...  where E(s) is the summation of per second responsiveness of all f(s).
3. Component Service (f(s)) failure handling flow-chart
Prepare a detailed flow-chart and have it peer-reviewed for service component failure workflow in your proxy, for each service.
4. When to say NO
There is always a good reason to say no to new requests when you are busy, when you system is working at edge of it max potential, etc. Always device a work-flow to enable your incoming-end to reject requests with proper reasons rather than timing them out(504).
5. Don't expect much from your CONTAINER
Now most modern day web/app containers, in Java, such as Tomcat, Jboss, Weblogic etc. have hidden treasures which if falls in good hands can do wonders e.g. JCA, Advanced Sync/Async Blocking/Non-Blocking Protocol Connectors, Clustering, HA and many more... You can take there help but do not depend on them. The day it stops working the way you expected is the day you have to rewrite the entire logic.


We used domain mode and hence I will be taking about the domain.xml. Is equally applies for the standalone (standalone-full-ha.xml) mode.

1. Remove all unnecessary modules you are not using.
    e.g. We had not use of Mail, JDBC Datasource etc. modules, so we removed them from the xml.
2. Familiarize yourself with the configuration XML schema.
    e.g. Start here [Jboss configuration schema](http://www.jboss.org/schema/jbossas/). This will be of great help. There are lot of non-default values of different configuration element/attributes which can be of great help in multi-threaded environment.
3. Plan your services and libraries upfront. 
    e.g. Say you are using JMS and hence embedded HornetQ. Are you "ok" with the embedded version?
    Note: Are you going to use Spring's JMSTemplate [Its somewhat an anti-pattern]. Decide on JCA defaults etc.
4. Disk mounts are important.
    e.g. Have the logs in a separate partition. Logging in high-performance applications can be a real pain. Although log4J handles the asyn write beautifully still at the end of day disk I/O requires CPU cycles. On top of that if the disk partition and other tune able H/W parameters are not in place your app through-put will suffer.