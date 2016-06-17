## Events

In Bncl you create a Event like a normal element. For example if you want to create a _Start Event_:

    with startevent signed event1

And the full valid Bncl statement would be:

    lets create a process with startevent signed event1 called Message incoming

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<definitions id="definitions_be9ecb98-386d-4631-9396-a98bb3e6c49f" targetNamespace="http://camunda.org/examples" xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL">
  <process id="pid-985873ed-fbe3-461b-91a9-23acd0b3f68f">
    <startEvent id="event1" name="message incoming"/>
  </process>
</definitions>
```

Following bpmn event types are currently supported by bncl:

 - startevent
 - endevent
 - catchevent (Simple Intermediate)
 - throwevent (Simple Intermediate)
 - messagestartevent
 - messageendevent
 - messagethrowevent
 - messagecatchevent
 - timerevent
 - timerstartevent
 - errorevent
 - errorstartevent
 - signalcatchevent
 - signalthrowevent
 - signalstartevent
 - signalendevent
 - escalationcatchevent
 - escalationthrowevent
 - escalationstartevent
 - escalationendevent
 - terminationevent
 - compensationcatchevent
 - compensationthrowevent
 - compensationstartevent
 - compensationendevent
 - cancelevent
 - cancelendevent