Welcome to the **Siddhi Complex Event Processor Python API** wiki.

Siddhi is a *Query Language* and a *Library* developed by WSO2 Inc. for **Real-time Streaming Complex Events Processing**. Siddhi CEP Library is currently used in *WSO2 Data Analytics Server*, an Enterprise Grade Open Source Data Analytics Solution.

The Siddhi CEP Library is originally written in Java 8.0. This is a Python wrapper on Siddhi CEP Java Library.

# Quick Demo

1. Define your query using Siddhi.
```sql
define stream cseEventStream (symbol string, price float, volume long);
@info(name = 'query1') from cseEventStream[volume < 150] select symbol,price insert into outputStream;
```
2. Feed input events using Input Handler.
```python
inputHandler.send(["IBM",700.0,LongType(100)])
inputHandler.send(["WSO2", 60.5, LongType(200)])
...
```
3. Receive callbacks on output events.
```python
class QueryCallbackImpl(QueryCallback):
    def receive(self, timestamp, inEvent, outEvent):
        PrintEvent(timestamp, inEvents, outEvents)
executionPlanRuntime.addCallback("query1",ConcreteQueryCallback())
```

Refer [Complete Quick Demo](https://github.com/madhawav/SiddhiCEPPythonAPI/wiki/Complete-Quick-Demo) for complete code on above example.