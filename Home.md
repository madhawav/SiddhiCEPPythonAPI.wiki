Welcome to the **Siddhi Complex Event Processor Python API** wiki.

Siddhi is a *Query Language* and a *Library* developed by WSO2 Inc. for **Real-time Streaming Complex Events Processing**. Siddhi CEP Library is currently used in *WSO2 Data Analytics Server*, an Enterprise Grade Open Source Data Analytics Solution.

The Siddhi CEP Library is originally written in Java 8.0. This is a Python wrapper on Siddhi CEP Java Library.

The following versions of Siddhi CEP is covered by this Python wrapper.
- Siddhi CEP 3.1.0 (Released Version)
- Siddhi CEP 4.0-M7 (In Development Version)

*Note: Siddhi CEP Python API is __work in progress__, as a project for Google Summer of Code 2017 Program.*

# Content
* Introduction (this page)
* [Installation Guide](https://github.com/madhawav/SiddhiCEPPythonAPI/wiki/Installation-Guide)
* Full Quick Demo
  - [For Siddhi 4.0](https://github.com/madhawav/SiddhiCEPPythonAPI/wiki/Quick-Demo-(Siddhi-4.0))
  - [For Siddhi 3.1](https://github.com/madhawav/SiddhiCEPPythonAPI/wiki/Quick-Demo-(Siddhi-3.1))
* [Using Siddhi from Python](https://github.com/madhawav/SiddhiCEPPythonAPI/wiki/Using-Siddhi-from-Python)
* [Debugging Siddhi Queries](https://github.com/madhawav/SiddhiCEPPythonAPI/wiki/Debugging-Siddhi-Queries-(Siddhi-4.0)) _(only applicable for Siddhi 4.0)_

# Quick Demo
The following is a demo code on Python wrapper for Siddhi CEP 3.1. For a demo on Siddhi CEP 4.0 (Snapshot-M7), refer [this link](https://github.com/madhawav/SiddhiCEPPythonAPI/wiki/Quick-Demo-(Siddhi-4.0)).

**Step 1** - Define your query using Siddhi.
```sql
define stream cseEventStream (symbol string, price float, volume long);
@info(name = 'query1') from cseEventStream[volume < 150] select symbol,price insert into outputStream;
```
For more details on Siddhi Query Language, refer [Siddhi Query Language Guide](https://docs.wso2.com/display/CEP420/SiddhiQL+Guide+3.1) in WSO2 Docs.

**Step 2** - Feed input events using Input Handler.
```python
inputHandler.send(["IBM",700.0,LongType(100)])
inputHandler.send(["WSO2", 60.5, LongType(200)])
...
```
**Step 3** - Receive callbacks on output events.
```python
class QueryCallbackImpl(QueryCallback):
    def receive(self, timestamp, inEvent, outEvent):
        PrintEvent(timestamp, inEvents, outEvents)
executionPlanRuntime.addCallback("query1",ConcreteQueryCallback())
```

**Receive Outputs**
```log
INFO  EventPrinter - Events{ @timestamp = 1497708406678, inEvents = [Event{timestamp=1497708406678, id=-1, data=[IBM, 700.0], isExpired=false}], RemoveEvents = null }
...
```
Refer [Full Quick Demo](https://github.com/madhawav/SiddhiCEPPythonAPI/wiki/Quick-Demo-(Siddhi-3.1)) for complete code on above example.

# Installation
Siddhi CEP can be installed as a Python Library from Source Code. No binary releases are available as of now.

Refer [Installation Guide](https://github.com/madhawav/SiddhiCEPPythonAPI/wiki/Installation-Guide) for installation prerequisites and other details. Using the following PIP command, it is possible to directly install Siddhi CEP Python API from online GitHub Repository.
```
pip3 install git+https://github.com/madhawav/SiddhiCEPPythonAPI.git
```



