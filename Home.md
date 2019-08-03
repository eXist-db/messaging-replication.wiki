As the name of the extension suggests, this module provides two features for the [eXist-db](/eXist-db/exist) database/application server:

* [Document replication](Document-replication)
* [Messaging](Messaging)

With the [document replication](Document-replication) feature it is possible to automatically and transparently synchronize documents and document updates into a network of eXist-db instances. 

The [messaging](Messaging) feature allows the exchange of [messages](http://en.wikipedia.org/wiki/Message_passing) with an enterprise [message broker](http://en.wikipedia.org/wiki/Message_broker). Both features share the set of (JMS) [configuration parameters](Configuration).

![ActiveMQ](https://activemq.apache.org/assets/img/activemq_logo_black_small.png)

Both features use [Java Message Service](http://en.wikipedia.org/wiki/Java_Message_Service) (JMS) technology for the reliable transport of the data. The extension has been developed with the excellent [Apache ActiveMQ](http://activemq.apache.org) open source messaging server.

### Download, Build, Bug Reporting & Patches 

A binary distribution is available via the [releases](../releases) section. 

Build instructions are available [here](Build). Please report issues with the extension specific [issue tracker](../issues) but I prefer to accept [pull requests](../pulls)!

### Install

Instructions on how to install the extension can can be found on the [Installation](Installation) page. Also consult the [compatibility page](Compatibility) to verify your system/database configuration.

How to [get started](ActiveMQ) with [ActiveMQ](ActiveMQ) is [described here](ActiveMQ). 

### Notes 

> The extension has been developed and tested with recent eXist-db builds (built from git/develop). The extension can either work or not work with the latest released version (2.1 at the time of writing). The reason for a potential compatibility is a recent (incompatible) change in the Trigger classes.

**Please alse note that this extension requires significant knowledge about JMS, ActiveMQ and related technologies. I'd recommend to buy a [book](http://activemq.apache.org/books.html) about these subjects or contact [eXist Solutions GmbH](http://www.existsolutions.com) for assistance and advice.**

Interesting videos are linked on the [Community](Community) page.