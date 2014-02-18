As the name of the extension suggests, this module provides two features for the [eXist-db](/eXist-db/exist) database/application server:

* [Document replication](wiki/Document replication)
* [Messaging](wiki/Messaging)

With the '[document replication](wiki/Document replication)' feature it is possible to automatically transparently synchronise documents and document updates into a network of eXist-db instances. 
The '[messaging](wiki/Messaging)' feature allows to exchange '[messages](http://en.wikipedia.org/wiki/Message_passing)' with a (enterprise) [message broker](http://en.wikipedia.org/wiki/Message_broker). Both features share the set of (JMS) [configuration parameters](wiki/Configuration).

![ActiveMQ](http://activemq.apache.org/images/activemq-logo.png)

Both features use [Java Message Service](http://en.wikipedia.org/wiki/Java_Message_Service) (JMS) technology for the reliable transport of the data. The extension has been developed with the excellent [Apache ActiveMQ](http://activemq.apache.org) open source messaging server.


**Please note that this extension requires significant knowledge about JMS, ActiveMQ and related technologies. I'd recommend to buy a [book](http://activemq.apache.org/books.html) about these subjects or contact [eXist Solutions GmbH](http://www.existsolutions.com) for assistance and advice.**


A binary distribution is available via the [releases](../releases) section. Build instructions are available [here](wiki/Build). Please report issues to the extension [issue tracker](../issues) but I prefer to accept [pull requests](../pulls)!

> The extension has been developed and tested with recent eXist-db builds (built from develop/git). The extension can either work or not work with the latest released version (2.1 at the time of writing). The reason for a potential compatibility is a recent (incompatible) change in the Trigger-classes.

An interesting video is available on the [Community](Community) page.