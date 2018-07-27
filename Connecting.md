You can achieve this by using the following example approaches:

```java
rxMqttClient.connect().doOnSuccess(token -> System.out.println(token.getClientId() + " connected!")).subscribe();

//or

rxMqttClient.connect().subscribe(
        token -> {
          // connected
          System.out.printf("client id [%s] connected!\n", token.getClientId());
        },
        e -> {
          // ops! something goes wrong
        });
```