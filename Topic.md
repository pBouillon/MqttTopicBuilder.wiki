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

### Constructors

Here are the ways of creating your TopicBuilder:

- `TopicBuilder(int maxLength = Topics.MaxDepth)`  
  Where `maxLength` will be the maximum of staged topic that the builder will handle;
- `TopicBuilder(string topicBase, int maxLength = Topics.MaxDepth)`  
  Where `topicBase` will be an already built MQTT topic from which the builder will set its initial state and staging topics.

### Attributes

You can use several attributes to manage the builder:

- `bool IsEmpty`  
  Allows you to check whether any topic is staged or not;
- `int Level`  
  Allows you to fetch the depth of the topic;
- `Queue<string> StagedTopics`  
  Allows you to fetch the staged topics.

### Methods

The main methods are the following:

- `TopicBuilder AddTopic(string topic)`  
  Which allows you to add several staging topics using the fluent pattern;
- `TopicBuilder AddWildcardSingleLevel()`  
  Which adds a single level [wildcard](https://www.ibm.com/support/knowledgecenter/SSFKSJ_7.5.0/com.ibm.mq.javadoc.doc/WMQMQxrCClasses/wildcard.html) at the end of the topic;
- `TopicBuilder AddWildcardMultiLevel()`  
 Which adds a multi level [wildcard](https://www.ibm.com/support/knowledgecenter/SSFKSJ_7.5.0/com.ibm.mq.javadoc.doc/WMQMQxrCClasses/wildcard.html) at the end of the topic;
- `Topic Build()`  
  Which builds a [Topic](https://github.com/pBouillon/MqttTopicBuilder/wiki/Topic) from the staging topics.
- `Topic Parse(string rawTopic)`  
  Will give you the same result as `new Topic(rawTopic)`
- `bool TryParse(string rawTopic, out Topic result)`  
  Will create a new `Topic` on a valid `rawTopic`. If any
  error occurs, this method will return false and `result` 
  will be null

### Macro commands

[MQTT Wildcards](https://www.hivemq.com/blog/mqtt-essentials-part-5-mqtt-topics-best-practices/) are embedded in macros
to avoid mistakes.

You can add any macro using the following:

```csharp
// Building "hello/+/Github/#" using macros
var topic = new TopicBuilder()
    .AddTopic("hello")
    .AddWildcardSingleLevel()  // Will add '+'
    .AddTopic("GitHub")
    .AddWildcardMultiLevel()   // Will add '#'
    .Build();
```

> Please note that the inner logic will always ensure that no topic is added **after a global wildcard**

```csharp
// Building "hello/+/Github/#" using macros
var topic = new TopicBuilder()
    .AddWildcardMultiLevel()  // Add the multi level wildcard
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

Constants are defindes in `MqttTopicBuilder.MqttUtils` and you can manually add some:

```csharp
var topic = new TopicBuilder()
    .AddTopic(Wildcards.MultiLevel)
    .Build();
```

> No matter the way you add wildcards, no topic can be added after a global wildcard
