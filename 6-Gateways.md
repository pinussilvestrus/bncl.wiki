## Gateways

In Bncl you create a Gateway like a normal element. For example if you want to create a _Parallel Gateway_:

    with parallelgateway signed p1

And the full valid Bncl statement would be:

    lets create a process with parallelgateway signed p1

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<definitions id="definitions_259e5e85-b587-4229-8e1e-16f50bceb094" targetNamespace="http://camunda.org/examples" xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL">
  <process id="pid-8b626062-37b4-49d1-a595-ec23c4f5c4db">
    <parallelGateway id="p1"/>
  </process>
</definitions>
```

Following bpmn gateway types are currently supported by Bncl:
- parallelgateway
- exclusivegateway
- inclusivegateway
- eventbasedgateway