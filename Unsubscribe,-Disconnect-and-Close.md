You can achieve this by using the following example approaches:

```java
rxMqttClient.offAndClose(topic, topic2...).doOnComplete(() -> System.out.println("bye!")).subscribe();

// or

rxMqttClient.offAndClose(topic).subscribe(
        () -> {
          
        }, error -> {
          
        });
```