```xquery
(: 
 : Example: show information about all receivers
 :)
xquery version "3.0";
import module namespace jms="http://exist-db.org/xquery/messaging" 
                        at "java:org.exist.messaging.xquery.MessagingModule";
                        
for $id in jms:list()
return
    jms:report($id)
```