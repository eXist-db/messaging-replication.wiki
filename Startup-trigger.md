With the module it is possible to start xquery scripts during the startup of eXist-db. For this a ```StartupTrigger``` is used, which can be specified as (per 2014-03-29 in develop/2.2)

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

In older versions of eXist-db the trigger was part of the replication/messaging extension:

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
please note the latter might not work when running from a XAR file.