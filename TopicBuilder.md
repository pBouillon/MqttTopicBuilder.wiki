# Create new topics using the `TopicBuilder`

The `TopicBuilder` class will allow you to safely create topics from several strings.

You can see it as a `StringBuilder` but for MQTT topics and coming with some embedded macros for wildcards.

## Usage

This object is extremely simple to use:

```csharp
// (0) Using directive
using MqttTopicBuilder;

// (1) Object creation
var builder = new TopicBuilder();

// (2) Adding topic content
builder.AddTopic("hello")
    .AddTopic("GitHub");

// (3) Generating the MQTT topic
var topic = builder.Build();

Console.WriteLine(topic);
// output: hello/GitHub
```

### Macro commands

[MQTT Wildcards](https://www.hivemq.com/blog/mqtt-essentials-part-5-mqtt-topics-best-practices/) are embedded in macros
to avoid any typing mistake.

You can add any of the macro using the following:

```csharp
// Single level macro: "hello/+/Github"
```
