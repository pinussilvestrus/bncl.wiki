## Sequence Flows

In bpmn sequence flows connect different elements to get the process working. In Bncl you simply create a sequence flow with:

    with sequenceflow comesfrom e1 goesto e2

The _sequenceflow_ keyword tells the parser that a new connection between two elements should be created. With _comesfrom_ you give the _id_ of the leftern connection partner, with _goesto_ you give the _id_ of the rightern connection partner. It is important, that the sequenceflow is created _after_ the two corresponding elements were created.

A full Bncl statement with sequence flows would be:

    lets create a process with startevent signed s1 with endevent signed e1 with sequenceflow comesfrom s1 goesto e1

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<definitions id="definitions_da8ed95b-687e-40f9-a8a8-9af686d54934" targetNamespace="http://camunda.org/examples" xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL">
  <process id="pid-2c5564c8-f23c-4a44-a5b5-4fd8bb4ac3c2">
    <startEvent id="s1">
      <outgoing>s1-e1</outgoing>
    </startEvent>
    <endEvent id="e1">
      <incoming>s1-e1</incoming>
    </endEvent>
    <sequenceFlow id="s1-e1" sourceRef="s1" targetRef="e1"/>
  </process>
</definitions>
```