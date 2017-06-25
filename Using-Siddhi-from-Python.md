# Key Points
The Siddhi CEP Python API is a wrapper on Siddhi CEP Java Library, exposing it's core features to Python.  It is important to keep following points in mind when using Siddhi CEP Python API.
* __It is a wrapper. Not a port.__ - Whenever you use the Siddhi CEP Python API, the [Siddhi CEP Java Library](https://github.com/wso2/siddhi) is loaded in background using Java Virtual Machine.
* __The wrapper is focused on functionality provided by [siddhi-core](https://github.com/wso2/siddhi/tree/master/modules/siddhi-core/src/main/java/org/wso2/siddhi/core)__ which is found in package `org.wso2.siddhi.core`. The future versions of API may have the ability to load Siddhi Extesions directly from Java Packages and use them in Siddhi Queries. However, the individual Java classes of extensions will not be wrapped. 
* __Only the classes that are required for API users will be wrapped.__  Classes which are designed to be used by Siddhi CEP Java Library for its internal work will not be wrapped. 
* __Python doesn't differentiate _Integer_ from _Long_. But Siddhi do.__ Python 3 does not differentiate _Integer_ and _Long_ Data Types. All Python _Integers_ fed into Siddhi (via _InputHandler_) are converted into Java _Integers_. To feed Java _Long_ to Siddhi (via _InputHandler_), use _[DataTypes.LongType](https://github.com/madhawav/SiddhiCEPPythonAPI/blob/master/SiddhiCEP4/DataTypes/LongType.py)_. All _Long_ outputs received from Siddhi (via callbacks) will also be converted to _DataTypes.LongType_.
  - Example: `inputHandler.send(["IBM",700.0,LongType(100)])`
* __Clean up everything when you are done.__ Remember to call *shutdown* of *SiddhiManager* and *SiddhiExecutionPlanRuntime* (or *SiddhiAppRuntime*).

# Python Mappings for Siddhi 4.0 (Development Version)
The wrapper is focused on functionality provided by [siddhi-core](https://github.com/wso2/siddhi/tree/master/modules/siddhi-core/src/main/java/org/wso2/siddhi/core). The classes in Java package `org.wso2.siddhi.core` are mapped to `SiddhiCEP3.core` using hand written logic. This is not an auto-generated wrapper. The follow table demonstrates major mappings of wrapper.

| Java Class    | Python Import       |
| ------------- |---------------------|
| [org.wso2.siddhi.core.SiddhiManager](https://github.com/wso2/siddhi/tree/master/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/SiddhiManager.java) | ```from SiddhiCEP4.core.SiddhiManager import SiddhiManager```|
| [org.wso2.siddhi.core.ExecutionPlanRuntime](https://github.com/wso2/siddhi/tree/master/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/SiddhiAppRuntime.java) | ```from SiddhiCEP4.core.SiddhiAppRuntime import SiddhiAppRuntime```|
| [org.wso2.siddhi.core.event.Event](https://github.com/wso2/siddhi/blob/master/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/event/Event.java)| ```from SiddhiCEP4.core.event.Event import Event```|
| [org.wso2.siddhi.core.event.ComplexEvent](https://github.com/wso2/siddhi/blob/master/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/event/ComplexEvent.java)| ```from SiddhiCEP4.core.event.ComplexEvent import ComplexEvent```|
| [org.wso2.siddhi.core.stream.input.InputHandler](https://github.com/wso2/siddhi/tree/master/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/stream/input/InputHandler.java) | ```from SiddhiCEP4.core.stream.input.InputHandler import InputHandler``` |
| [org.wso2.siddhi.core.stream.output.StreamCallback](https://github.com/wso2/siddhi/tree/master/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/stream/output/StreamCallback.java) | ```from SiddhiCEP4.core.stream.output.StreamCallback import StreamCallback```|
|[org.wso2.siddhi.core.query.output.callback.QueryCallback](https://github.com/wso2/siddhi/tree/master/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/query/output/callback/QueryCallback.java)| ```from SiddhiCEP4.core.query.output.callback.QueryCallback import QueryCallback``` |
|[org.wso2.siddhi.core.debugger.SiddhiDebugger](https://github.com/wso2/siddhi/blob/master/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/debugger/SiddhiDebugger.java)|```from SiddhiCEP4.core.debugger.SiddhiDebugger import SiddhiDebugger```|
|[org.wso2.siddhi.core.debugger.SiddhiDebuggerCallback](https://github.com/wso2/siddhi/blob/master/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/debugger/SiddhiDebuggerCallback.java) | ```from SiddhiCEP4.core.debugger.SiddhiDebuggerCallback import SiddhiDebuggerCallback``` |
|[org.wso2.siddhi.core.util.EventPrinter](https://github.com/wso2/siddhi/tree/master/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/util/EventPrinter.java) | ```import SiddhiCEP4.core.util.EventPrinter```|

# Python Mappings for Siddhi 3.1
The wrapper is focused on functionality provided by [siddhi-core](https://github.com/wso2/siddhi/tree/3.1.x/modules/siddhi-core/src/main/java/org/wso2/siddhi/core). The classes in Java package `org.wso2.siddhi.core` are mapped to `SiddhiCEP3.core` using hand written logic. This is not an auto-generated wrapper. The follow table demonstrates major mappings of wrapper.

| Java Class    | Python Import       |
| ------------- |---------------------|
| [org.wso2.siddhi.core.SiddhiManager](https://github.com/wso2/siddhi/blob/3.1.x/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/SiddhiManager.java) | ```from SiddhiCEP3.core.SiddhiManager import SiddhiManager```|
| [org.wso2.siddhi.core.ExecutionPlanRuntime](https://github.com/wso2/siddhi/blob/3.1.x/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/ExecutionPlanRuntime.java) | ```from SiddhiCEP3.core.ExecutionPlanRuntime import ExecutionPlanRuntime```|
| [org.wso2.siddhi.core.event.Event](https://github.com/wso2/siddhi/blob/3.1.x/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/event/Event.java)| ```from SiddhiCEP3.core.event.Event import Event```|
| [org.wso2.siddhi.core.event.ComplexEvent](https://github.com/wso2/siddhi/blob/3.1.x/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/event/ComplexEvent.java)| ```from SiddhiCEP3.core.event.ComplexEvent import ComplexEvent```|
| [org.wso2.siddhi.core.stream.input.InputHandler](https://github.com/wso2/siddhi/blob/3.1.x/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/stream/input/InputHandler.java) | ```from SiddhiCEP3.core.stream.input.InputHandler import InputHandler``` |
| [org.wso2.siddhi.core.stream.output.StreamCallback](https://github.com/wso2/siddhi/blob/3.1.x/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/stream/output/StreamCallback.java) | ```from SiddhiCEP3.core.stream.output.StreamCallback import StreamCallback```|
|[org.wso2.siddhi.core.query.output.callback.QueryCallback](https://github.com/wso2/siddhi/blob/3.1.x/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/query/output/callback/QueryCallback.java)| ```from SiddhiCEP3.core.query.output.callback.QueryCallback import QueryCallback``` |
|[org.wso2.siddhi.core.util.EventPrinter](https://github.com/wso2/siddhi/blob/3.1.x/modules/siddhi-core/src/main/java/org/wso2/siddhi/core/util/EventPrinter.java) | ```import SiddhiCEP3.core.util.EventPrinter```|