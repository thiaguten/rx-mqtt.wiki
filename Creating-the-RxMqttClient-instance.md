It all starts by using one of the methods below to create an instance of PahoRxMqttClient class.

```java
String clientId = "clientId";
String brokerUri = "ws://broker.hivemq.com:8000";
MqttClientPersistence clientPersistence = new MemoryPersistence();
IMqttAsyncClient mqttAsyncClient = new MqttAsyncClient(brokerUri, clientId, clientPersistence);

// Simple example:

RxMqttClient client = PahoRxMqttClient.builder(brokerUri).build();
RxMqttClient client = PahoRxMqttClient.builder(brokerUri, clientId).build();
RxMqttClient client = PahoRxMqttClient.builder(brokerUri, clientId, clientPersistence).build();
RxMqttClient client = PahoRxMqttClient.builder(mqttAsyncClient).build();

// More complete example:

MqttConnectOptions mqttConnectOptions = new MqttConnectOptions();
mqttConnectOptions.setAutomaticReconnect(true);

RxMqttClient client = PahoRxMqttClient.builder(brokerUri)
  // set a custom mqtt connection options
  .setConnectOptions(mqttConnectOptions)
  // set a different top level backpressure strategy
  .setBackpressureStrategy(BackpressureStrategy.BUFFER)
  // set a client callback listener
  .setCallbackListener(PahoRxMqttCallback.create(
    cause -> {
      System.err.println("connection lost");
      cause.printStackTrace();
    },
    (reconnect, serverUri) ->
      System.out.printf(
        "connect complete to [%s] by reconnection [%s]\n", serverUri, reconnect ? "yes" : "no")))
  .build();
```