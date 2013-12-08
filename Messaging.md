# Send message

A JMS message can be sent by calling the `jms:send()` function with three parameters:

```xquery
jms:send(
        $content as item(), $jmsMessageProperties as map(*)?, $jmsConfiguration as map(*)
    )
```

- `$content` is the actual data that must be sent. This can be an XML fragment or a XSD type
- `$jmsMessageProperties` are additional key-value pairs which can be used as meta-data
- `$jmsConfiguration` are the [JMS configuration parameters](Configuration).

Check the complete [example](Example send message) for inspiration.

# Receive message

```xquery
jms:register(
            $callback as function(*), $additionalParameters as item()*, $jmsConfiguration as map(*)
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