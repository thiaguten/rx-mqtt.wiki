You can achieve this by using the following example approaches:

```java
rxMqttClient.close().subscribe();

// or

rxMqttClient.close().subscribe(
        () -> {
          
        }, error -> {
          
        });
```