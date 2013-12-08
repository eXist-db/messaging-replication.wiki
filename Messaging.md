# Send message

```xquery
jms:send(
        $content as item(), $jmsMessageProperties as map(*)?, 
        $jmsConfiguration as map(*)
    )
```

[Example](Example send message)
[Example](Example: send message)

# Receive message

```xquery
jms:register(
            $callback as function(*), $additionalParameters as item()*, 
            $jmsConfiguration as map(*)
        )
```

```xquery
handleMessage(
            $content as item(), $additionalParameters as item()*,  
            $messageProperties as map(*), $jmsConfiguration as map(*)
        )
```

[Example](Example receive messages)

# Manage receivers

```xquery
jms:list() as xs:string*
```

```xquery
jms:report($id as xs:string) as node()
```

```xquery
jms:start($id as xs:string)
```

```xquery
jms:stop($id as xs:string)
```

```xquery
jms:close($id as xs:string)
```