You can achieve this by using the following example approaches:

```java
rxMqttClient.publish(topic, PahoRxMqttMessage.create("message")).subscribe();

// or

rxMqttClient.publish(topic, PahoRxMqttMessage.create("message")).subscribe(
        deliveryToken -> {
          
        }, error -> {
          
        });
```