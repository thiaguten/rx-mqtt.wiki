You can achieve this by using the following example approaches:

```java
rxMqttClient.off(topic).subscribe();

// or

rxMqttClient.off(topic, topic2, topic3).subscribe(
        token -> {
          
        }, error -> {
          
        });
```