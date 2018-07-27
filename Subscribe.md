You can achieve this by using the following example approaches:

```java
Consumer<RxMqttToken> doOnComplete = token ->
        System.out.println(token.getClientId() + " successfully subscribed to the topics) " + Arrays
            .toString(token.getTopics()) + " with QoS " + Arrays.toString(token.getGrantedQos()));

rxMqttClient.on(topic, doOnComplete).subscribe(System.out::println, Throwable::printStackTrace);

// or

rxMqttClient.on(topic).subscribe(
        message -> {
          // arrived message
        }, error -> {
          // ops! something goes wrong
        });
```

The client API provides the following methods for subscriptions:

```java
  Flowable<RxMqttMessage> on(String topic);

  Flowable<RxMqttMessage> on(String topic, Consumer<RxMqttToken> doOnComplete);

  Flowable<RxMqttMessage> on(String[] topics);

  Flowable<RxMqttMessage> on(String[] topics, Consumer<RxMqttToken> doOnComplete);

  Flowable<RxMqttMessage> on(String topic, RxMqttQoS qos);

  Flowable<RxMqttMessage> on(String topic, RxMqttQoS qos, Consumer<RxMqttToken> doOnComplete);

  Flowable<RxMqttMessage> on(String[] topics, RxMqttQoS[] qos);

  Flowable<RxMqttMessage> on(String[] topics, RxMqttQoS[] qos, Consumer<RxMqttToken> doOnComplete);

  Flowable<RxMqttMessage> on(String topic, BackpressureStrategy strategy);

  Flowable<RxMqttMessage> on(String topic, BackpressureStrategy strategy,
      Consumer<RxMqttToken> doOnComplete);

  Flowable<RxMqttMessage> on(String topic, RxMqttQoS qos, BackpressureStrategy strategy);

  Flowable<RxMqttMessage> on(String topic, RxMqttQoS qos, BackpressureStrategy strategy,
      Consumer<RxMqttToken> doOnComplete);

  Flowable<RxMqttMessage> on(String[] topics, RxMqttQoS[] qos, BackpressureStrategy strategy);

  Flowable<RxMqttMessage> on(String[] topics, RxMqttQoS[] qos, BackpressureStrategy strategy,
      Consumer<RxMqttToken> doOnComplete);
```