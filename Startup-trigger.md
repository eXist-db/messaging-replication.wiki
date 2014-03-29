With the module it is possible to start xquery scripts during the startup of eXist-db. For this a ```StartupTrigger``` is used, which can be specified as:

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

please note:
* This functionality will be merged into the eXist-db core (with different package name)
* Thie functionality is not available when running from a XAR file.
