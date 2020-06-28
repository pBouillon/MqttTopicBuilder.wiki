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
builder = builder.AddTopic("hello")
             .AddTopic("GitHub");

// (3) Generating the MQTT topic
var topic = builder.Build();

Console.WriteLine(topic);
// output: hello/GitHub
```

> You can also setup dependency injection using your favorite container with the exposed `ITopicBuilder` interface

### Constructors

Here are the ways of creating your TopicBuilder:

- `TopicBuilder(int maxLevel)`  
  Where `maxLevel` will be the maximum of staged topic that the builder will handle;
- `TopicBuilder()`  
  Will build a topic builder with the property `MaxLevel` as its default maximum allowed value.

### Attributes

You can use several attributes to manage the builder:

- `bool IsAppendingAllowed`
  Allows you to peek at the builder to check whether or not a topic can be added;
- `bool IsEmpty`  
  Allows you to check whether any topic is staged or not;
- `int Levels`    
  Allows you to fetch number of topics staged in the builder;
- `int MaxLevel`  
  Allows you to check how many topics can be held by the builder;

### Methods

The main methods are the following:

- `TopicBuilder AddTopic(string topic)`  
  Which allows you to add a topic to the builder;
- `TopicBuilder AddTopics(IEnumerable<string> topics)` or `TopicBuilder AddTopics(params string[] topics)`   
  Which allows you to add several topics to the builder;
- `TopicBuilder AddSingleLevelWildcard()`  
  Which adds a single level [wildcard](https://www.ibm.com/support/knowledgecenter/SSFKSJ_7.5.0/com.ibm.mq.javadoc.doc/WMQMQxrCClasses/wildcard.html) at the end of the topic;
- `TopicBuilder AddMultiLevelWildcard()`  
 Which adds a multi level [wildcard](https://www.ibm.com/support/knowledgecenter/SSFKSJ_7.5.0/com.ibm.mq.javadoc.doc/WMQMQxrCClasses/wildcard.html) at the end of the topic;
- `Topic Build()`  
  Which builds a [Topic](https://github.com/pBouillon/MqttTopicBuilder/wiki/Topic) from the staging topics;
- `void Clone()`  
  Which will create a new `TopicBuilder` holding the same data as the current one.

### Macro commands

[MQTT Wildcards](https://www.hivemq.com/blog/mqtt-essentials-part-5-mqtt-topics-best-practices/) are embedded in macros
to avoid mistakes.

You can add any macro using the following:

```csharp
// Building "hello/+/Github/#" using macros
var topic = new TopicBuilder()
    .AddTopic("hello")
    .AddSingleLevelWildcard()  // Will add '+'
    .AddTopic("GitHub")
    .AddMultiLevelWildcard()   // Will add '#'
    .Build();
```

> Please note that the inner logic will always ensure that no topic is added **after a global wildcard**

```csharp
// Building "hello/+/Github/#" using macros
var topic = new TopicBuilder()
    .AddMultiLevelWildcard()  // Add the multi level wildcard
    .AddTopic("hello")        // Add a topic after the wildcard
    .Build();                 // Will throw an `IllegalTopicConstructionException`
```

### Edge cases

#### Empty `TopicBuilder`

An empty `TopicBuilder` will build the smallest topic possible:

```csharp
var topic = new TopicBuilder().Build();  // Will build "/"
```

#### Add an empty topic

A topic can not be empty, adding an empty (or blank) one will result in an `EmptyTopicException`

```csharp
var topic = new TopicBuilder()
    .AddTopic(string.Empty)
    .Build();  // throw an `EmptyTopicException`
```

#### Adding wildcards without the macro

Constants are defined in `MqttTopicBuilder.Constants.Mqtt` and you can manually add some:

```csharp
var topic = new TopicBuilder()
    .AddTopic(Mqtt.Wildcards.MultiLevel)
    .Build();
```

> No matter the way you add wildcards, no topic can be added after a global wildcard
