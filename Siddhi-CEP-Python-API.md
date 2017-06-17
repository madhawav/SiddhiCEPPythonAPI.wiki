# Introduction
Welcome to the **Siddhi Complex Event Processor Python API** wiki.

Siddhi is a *Query Language* and a *Library* developed by WSO2 Inc. for **Real-time Streaming Complex Events Processing**. Siddhi CEP Library is currently used in *WSO2 Data Analytics Server*, an Enterprise Grade Open Source Data Analytics Solution.

The Siddhi CEP Library is originally written in Java 8.0. This is a Python wrapper on Siddhi CEP Java Library.

# Quick Demo
The following example demonstrates a streaming events filter to detect stock records with volume exceeding 150.

**Step 1** - Define filter using Siddhi Query
```python
siddhiManager = SiddhiManager()
# Siddhi Query to filter events with volume less than 150 as output
executionPlan = "define stream cseEventStream (symbol string, price float, volume long); " + \
"@info(name = 'query1') from cseEventStream[volume < 150] select symbol,price insert into outputStream;"

# Generate runtime
executionPlanRuntime = siddhiManager.createExecutionPlanRuntime(executionPlan)
```
**Step 2** - Define a listener for filtered events.
```python
# Add listener to capture output events
class QueryCallbackImpl(QueryCallback):
    def receive(self, timestamp, inEvent, outEvent):
        PrintEvent(timestamp, inEvents, outEvents)
executionPlanRuntime.addCallback("query1",ConcreteQueryCallback())
```
**Step 3** - Test filter using sample input events
```python
# Retrieving input handler to push events into Siddhi
inputHandler = executionPlanRuntime.getInputHandler("cseEventStream")

# Starting event processing
executionPlanRuntime.start()

# Sending events to Siddhi
inputHandler.send(["IBM",700.0,LongType(100)])
inputHandler.send(["WSO2", 60.5, LongType(200)])
inputHandler.send(["GOOG", 50, LongType(30)])
inputHandler.send(["IBM", 76.6, LongType(400)])
inputHandler.send(["WSO2", 45.6, LongType(50)])

# Wait for response
sleep(0.1)
siddhiManager.shutdown()
```
**Output**

The 3 events with volume less than 150 are printed in log.
```log
INFO  EventPrinter - Events{ @timestamp = 1497708406678, inEvents = [Event{timestamp=1497708406678, id=-1, data=[IBM, 700.0], isExpired=false}], RemoveEvents = null }
INFO  EventPrinter - Events{ @timestamp = 1497708406685, inEvents = [Event{timestamp=1497708406685, id=-1, data=[GOOG, 50], isExpired=false}], RemoveEvents = null }
INFO  EventPrinter - Events{ @timestamp = 1497708406687, inEvents = [Event{timestamp=1497708406687, id=-1, data=[WSO2, 45.6], isExpired=false}], RemoveEvents = null }
```