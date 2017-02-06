# MQTT Topic management
## Source page
Original documentation regarding the topics control could be found [there](http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html#_Toc398718106).

## Topic system
In order to exchange short message, the MQTT clients connect to message broker. The message broker transfers read messages on topic from a single client and then broadcast it to the other clients which have subscribed to the same topic.
A topic could be seen as stream where message are exchanged and the message broker controls which client should receive the stream. A topic is composed of different levels that enables a more detailed control on the type of message. The different topics are split with the character '/'.
```
level1               : Single level topic
level1/level2        : Two levels topic
level1/level2/level3 : Three levels topic
❗️ /level != level   : The '/level' is a two levels topic ('empty' and 'level') whereas 'level' is a single level topic.
```

## Wildcards
As same as the separator character '/', the character '#', '+' and '$' should not be used in the topic's name. There are used for a wildcard features which role would be detailed in the next part.

### Multi-level wildcard: #
The message broker support the subscribe to a bunch of topic and the usage of the multi-level wildcard '#' enable to only specify the beginning of the subscription. The following line describe how to use the '#' symbol.  
```    
✅ #         : match all topics  
✅ level1/#  : match all topics starting with level1, including the single level topic 'level1'  
❎ #/level1  : invalid format, '#' must be an ending character  
❎ level1#   : invalid format, '#' stand for one or more topic level and should be separated with '/'  
```

### Single level wildcard: +
Another wildcard enables to escape a single topic level, this is the symbol '+'. The following line detail the usage of the single level wildcard.  
```
✅ +                : match all single level topics  
✅ drone/position/+ : match all three level topics where the two first topics are 'drone' and 'position'  
✅ +/position/+     : match all three level topics where the second level level is  'position'  
✅ drone/+/+/+      : match all four level topics where the first level is 'drone'  
```

### Prevent wildcard and custom management: $
The '$' prevent to match topics starting with a wildcard. And topics name staring with $ cannot be followed with a '#' or '+' symbol.
```
✅ #        : does not match with $level
✅ $level/# : match all topic starting with $level
✅ $level/+ : match all two level topic starting with $level
❎ $#       : invalid format
❎ $+/level : invalid format
```
The topics starting with '$' are widely used as reserved topics for specific tasks. For example `$SYS` or in a drone uses case `$ardupilot/copter/quad/drone/DRONE_ID/#` might be used to send commands to quadricopter drone type controlled with ardupilot and owning the id 'DRONE_ID'. 