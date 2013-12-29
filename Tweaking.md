### connection pooling

Enable connection pooling by setting the "exist.connection.pool" parameter:

`"exist.connection.pool" := "yes"`

This will enable the reuse of JMS objects which are for the JVM rather expensive to create.

About the potential performance improvements: In the provided demonstration scripts I increased the nr of repetitional sends to 10000. Without buffering it takes 130 seconds (77 messages/sec), with connection buffering it only takes 22.6 seconds (443 messages/sec).  That is an improvement of a factor of (almost) 6!

> note: this only works when using the ActiveMQ jars (provided in the XAR files)