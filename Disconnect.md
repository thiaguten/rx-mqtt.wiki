You can achieve this by using the following example approaches:

```java
rxMqttClient.disconnect.subscribe();

// or

rxMqttClient.disconnect().subscribe(
        token -> {
          
        }, error -> {
          
        });

// or

rxMqttClient.disconnectForcibly().subscribe()
```