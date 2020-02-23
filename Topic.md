# `Topic` object usage

The `Topic` class allows you to have a better representation of an already built topic.

This class is a wrapper for most information you would like to retrieve from an MQTT topic.

## Usage

### Constructors

The creation of a `Topic` is made from its constructor `Topic(string rawTopic)` as in this example:

```csharp
var myTopic = "Hello GitHub";
var topic = new Topic(myTopic);
```

### Attributes

You can check several properties of the `Topic` with those attributes:

- `bool IsPathEmpty`  
  Which check if the represented topic is empty or not;
- `int Level`  
  Which give you the depth of the current Topic;
- `string Path`  
  To fetch the MQTT topic represented by the Topic.

### Methods

`Topic` come along with a method to help you build a valid topic. You can also use it in the builder when adding a staging topic:

- `static string Normalize(string toNormalize)`  
  Will remove any undesired char from a string to sanitize it.

Here is an example of its usage:

```csharp
var dirtyTopic = "My Aweful+Mqtt/Topic#";
var cleanTopic = Topic.Normalize(dirtyTopic);
// Will result in: MyAwefulMqttTopic
```

You can also use the following static methods to create a new `Topic`:

- `Topic Parse(string rawTopic)`  
  Will give you the same result as `new Topic(rawTopic)`
- `bool TryParse(string rawTopic, out Topic result)`  
  Will create a new `Topic` on a valid `rawTopic`. If any
  error occurs, this method will return false and `result` 
  will be null

### Edge cases

On its creation, the `Topic` will ensure that it can safely create a topic from the provided string.

In order to do so, it will check:

- Does this topic differs from `string.empty` or white spaces ?
- Does this topic contain any null level topic ? (i.e. `//`)
- Are any of the sub-topics in the required range ? (see [range specifications](https://www.ibm.com/support/knowledgecenter/en/SSFKSJ_7.5.0/com.ibm.mq.dev.doc/q029120_.htm))
- Does this topics contains more that one multi level wildcard ?

In practice:

```csharp
// Will throw an `IllegalTopicConstructionException`
var multipleWildcards = new Topic("a/#/b/#"); 

// Will throw an `EmptyTopicException`
var emptyTopic = new Topic("a//b");
var blankTopic = new Topic("a/ /b");
var nullCharTopic = new Topic($"{(char) 0}");

// Will throw a `TooLongTopicException`
var tooLongString = new string('*', Topics.MaxSliceLength + 1);
var tooLongTopic = new Topic($"a/{tooLongString}");
```
