# Integration examples

Since this tool helps to build topics, ultimately represented as strings, you can still use your favorite other libraries to work with MQTT without breaking changes.

Bellow are some examples on the integration of MqttTopicBuilder among them.

> 📝 Those are really simple examples and do not reflect good coding practices or usages, the goal of the following snippets is only to provide minimal working examples

## [MQTTnet](https://github.com/chkr1011/MQTTnet)

```csharp
// Configuration data
const string broker = "mqtt.eclipse.org";
const int brokerPort = 1883;
const string message = "Hello from MqttTopicBuilder";

// Topic creation using the `TopicBuilder`
var topic = new TopicBuilder()
    .AddTopic("Hello")
    .AddTopic("GitHub")
    .Build();

// Creating the client
var client = new MqttFactory().CreateMqttClient();

var options = new MqttClientOptionsBuilder()
    .WithTcpServer(broker, brokerPort)
    .Build();

// Sending a message
var mqttMessage = new MqttApplicationMessageBuilder()
    .WithTopic(topic.Value)  // <- `.ToString()` will also work
    .WithPayload(message)
    .Build();

await client.ConnectAsync(options, CancellationToken.None);
await client.PublishAsync(mqttMessage , CancellationToken.None);
```

## [M2Mqtt](https://github.com/eclipse/paho.mqtt.m2mqtt)

```csharp
// Configuration data
const string broker = "mqtt.eclipse.org";
const int brokerPort = 1883;
const string message = "Hello from MqttTopicBuilder";

// Topic creation using the `TopicBuilder`
var topic = new TopicBuilder()
    .AddTopic("Hello")
    .AddTopic("GitHub")
    .Build();

// Creating the client
var client = new MqttClient(broker);
client.Connect("MqttTopicBuilderId");

// Sending a message
client.Publish(topic.Value, Encoding.UTF8.GetBytes(message));  // <- `.ToString()` will also work
```