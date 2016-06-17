## User Tasks

In Bncl you create a User Task like a normal element. For example if you want to create a _User Task_:

    with usertask signed task1

And the full valid Bncl statement would be:

    lets create a process with usertask signed task1 called do something

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<definitions id="definitions_e5503ee9-cf0d-4079-a5e8-d27684053a0a" targetNamespace="http://camunda.org/examples" xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL">
  <process id="pid-510bd245-49e5-4ff0-b898-91f93d3f0d6c">
    <userTask id="task1" name="do something"/>
  </process>
</definitions>
```

Following bpmn task types are currently supported by bncl:

 - usertask
 - sendtask (Message)
 - receivetask (Message)
 - scripttask
 - manualtask
 - businessruletask
 - servicetask