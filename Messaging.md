# Send message

```xquery
jms:send(
        $content as item(), $jmsMessageProperties as map(*)?, 
        $jmsConfiguration as map(*)
    )
```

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

# Manage receivers