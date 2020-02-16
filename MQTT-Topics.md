# MQTT Topics explanations

## Overview

MQTT is a **publish/subscribe** protocol and perform message exchanges through communication channels, called **topics**, managed by a central entity, called a **broker**.

It allows devices, called _clients_ to publish and receive data from many sources on defined channels (topics).

When publishing on a topic a client does not know how many other client are subscribed to this topic. For subscription, a client does not know either if any other client will be publishing on this topic.

> 📝 A topic **does not need** to be created by the client, the broker will handle it.

```text
                          +----------+
+--------+    PUB: a/b    |          |
| Client | -------------> |          |
+--------+                |          |    SUB: a/b    +--------+ 
                          |  Broker  | -------------> | Client | 
+--------+    SUB: a/b    |          |                +--------+
| Client | <------------- |          |
+--------+                |          |
                          +----------+
```

## Topics

A topic follows a pretty simple construction. It is made by parts separated by a `/`.

> 📝 `/` alone is a valid MQTT topic

Here are some valid topics:

- `house/rooms/1/light/3`
- `house/rooms/1/`
- `garden/path/light/`

However, there is some restrictions about it:

- ❌ A topic can **not be blank** (including null character, blank spaces or just empty)
- ❌ A topic can **not contains more that one multi level wildcard** (see below)
- ❌ A topic can **not contains less than 1 and more than [10 240 characters](https://www.ibm.com/support/knowledgecenter/en/SSFKSJ_7.5.0/com.ibm.mq.dev.doc/q029120_.htm)**

### Wildcards

**When subscribing** a client may need to shadow many other topics. For example, if several sensors are publishing data regarding the light in each of your 3 rooms on: `house/rooms/<room_id>/light` it can be a little bit repetitive to subscribe to: `house/rooms/1/light`, `house/rooms/2/light`, `house/rooms/3/light`. Instead, you can use **wildcards**:

#### Single level wildcard `+`

A single level wildcard allows a subscribing client to **shadow one, and only one, level** in a topic.  

For example, subscribing to:
- `house/rooms/+/light`  

Is the same as subscribing to you three topics:
- `house/rooms/1/light`
- `house/rooms/2/light`
- `house/rooms/3/light`

> ⚠️ If any device publish on `house/rooms/4/light` and you subscribed with `house/rooms/+/light`, you will also receive its data. You may need to manage yourself which data you want to exploit.

You can use more than one of this wildcard in your topic:

- `house/+/+/light`
- `+/+`

#### Multi level/Global wildcard `#`

A global wildcard will **shadow its level and all the following**. For this reason, **nothing can be added after a global wildcard**.

For example, this time you want to subscribe to everything in your rooms, not only the light but also every other topic. You will be willing to match:

- `house/rooms/<room_id>/light` 
- `house/rooms/<room_id>/heat`
- `house/rooms/<room_id>/water/tap/<tap_id>`
- `house/rooms/<room_id>/water/shower`
- etc.

Instead of subscribing to an unknown (and huge) number of different topics you can subscribe to `house/rooms/+/#`.

In MQTT topics, `#` can be understand as "everything starting from this level. It can be seen as a `*` in regex in some way.

> 📝 `#` can also be replaced by blank.
> `a/#` will cover `a`, `a/b`, `a/b/c`, etc. 

## Good practices

- **Never use a leading forward slash** since this will add a blank, unnecessary topic level.  
  Instead of `/a/b` prefer `a/b`, this will be much more efficient !
- **Do not use spaces**, hyphens or non-printable characters as this will be harder to maintain. Prefer `a/b` as `a/ b`;
- **Think your topic structure**, this will be way easier to upgrade in the future.
  Using `house/room/1/light/1` will be more extensible to add temperature management in all rooms than `kitchen/light/main_spot`;
- **Keep it short and concise** in the IoT field, every byte count. Having shorter topics will help you to save some;
- **Have specified and customizable topics**. By embedding an ID in a specific context, you will have more a more flexible usage of your topics and can easily shadow the parts you want.  
  For example `rooms/<id>/<data_type>/<id>` allows you to easily reach all rooms (`rooms/#`), all lights in a room (`rooms/1/light/+`) or even all data regarding lights in all rooms (`rooms/+/light/#`).  

## Going further

If you want to dig a little more on this subject, you can consult the following resources (which I also used as sources):

- [HiveMQ Best practices](https://www.hivemq.com/blog/mqtt-essentials-part-5-mqtt-topics-best-practices/)
- [HiveMQ Introduction to MQTT 5](https://www.hivemq.com/blog/mqtt5-essentials-part1-introduction-to-mqtt-5/)
- [mqtt.org](http://mqtt.org/)
- [MQTTNet project](https://github.com/chkr1011/MQTTnet)
- [Mosquitto MQTT man page](https://mosquitto.org/man/mqtt-7.html)
- [Wikipedia MQTT page](https://en.wikipedia.org/wiki/MQTT)