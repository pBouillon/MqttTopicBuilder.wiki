# `Topic` object usage

The `Topic` class allows you to have a better representation of an already built topic.

This class is a wrapper for most information you would like to retrieve from an MQTT topic instead of using raw strings.

## Usage

### Constructors

The creation of a `Topic` is made from its constructor `Topic(string rawTopic)` as in this example:

```csharp
    var myTopic = "Hello GitHub";
    var topic = new Topic(myTopic);
```

On construction, trailing separators will be removed (`a/b/` -> `a/b`)

> Creation is also possible using the class method: `Topic.FromString(string rawTopic)`

Building a `Topic` from a raw string will trigger a bunch of checks that will raise exceptions
if the raw string provided was not valid.

### Attributes

You can check several properties of the `Topic` with those attributes:

- `int Levels`  
  Which give you the depth of the current Topic;
- `string Value`  
  To fetch the MQTT topic.
