## Basic Element Creation

In Bncl, every bpmn element start with the keyword

	with

This keywords tells the parser, that a new Element begins. Every element can have attributes, which a also parsed into xml. Following attributes are currently supported by Bncl (in braces the equivalent bpmn attribute):

* signed (BPMN id, **required**)
* called (BPMN name)

In Bncl everything is case sensitive, so you're also welcome to write the whole statement in upper case. In your attribute values you can write more than one word, for example for the name attribute:

    called do something

The Bncl parser allows attribute values with more than one word. It is also possible to put an indefinite article before an element, e.g. 'with a startevent signed ... '

If you're not familiar with the BPMN 2.0 syntax, please see this for inspiration: [Here](https://docs.camunda.org/manual/7.4/reference/bpmn20/) and [Here](http://www.bpmb.de/images/BPMN2_0_Poster_DE.pdf)
