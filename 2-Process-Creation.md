## Process Creation

Start writing a process with bncl is very simple. Just type this Sequence at the beginning of your statement:

    lets create a process

After parsing this statement, the generated XML has the minimal content for a valid bpmn 2.0 file:


```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<definitions id="definitions_82972209-8996-404e-9d8a-69020edb44c5" targetNamespace="http://camunda.org/examples" xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL">
  <process id="pid-dce1866e-a220-4e8e-ad92-1f4a7c5360ca"/>
</definitions>
```

Of course our first generated BPMN file has no content in it. Lets see how we can create BPMN elements in our process with Bncl on the next pages.