With the module it is possible to start xquery scripts during the startup of eXist-db. For this a `XQueryStartupTrigger` is used, which can be specified as (per 2014-03-29 in develop/2.2) as:

```xml
 <startup>
    <triggers>
      <trigger class="org.exist.collections.triggers.XQueryStartupTrigger">
        <parameter name="xquery" value="/db/script1.xq"/>
        <parameter name="xquery" value="/db/script2.xq"/>
      </trigger>
    </triggers>
  </startup>
```

## Legacy
For older versions of eXist-db the trigger was originally part of the replication/messaging extension; this code will be remove in the future.

```xml
<startup>
    <triggers>     
        <trigger class="org.exist.messaging.receive.XqueryStartupTrigger">
            <parameter name="xquery" value="/db/script1.xq"/>
            <parameter name="xquery" value="/db/script2.xq"/>
        </trigger>      
    </triggers>
</startup>
```

Please note that the `org.exist.messaging.receive.XqueryStartupTrigger` will not work when the extension is executed from a XAR file. For this the JAR files of the XAR must be extracted into `lib/user`