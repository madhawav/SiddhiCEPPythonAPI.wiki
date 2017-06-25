The Siddhi CEP Python API is a wrapper on Siddhi CEP Java Library, exposing it's core features to Python.  It is important to keep following in mind when using Siddhi CEP Python API.
* __It is a wrapper. Not a port.__ - Whenever you use the Siddhi CEP Python API, the [Siddhi CEP Java Library](https://github.com/wso2/siddhi) is loaded in background using Java Virtual Machine.
* __The wrapper is focused on functionality provided by [siddhi-core](https://github.com/wso2/siddhi/tree/master/modules/siddhi-core/src/main/java/org/wso2/siddhi/core)__ which is found in package `org.wso2.siddhi.core`.
* __Only the classes that are required for API users will be wrapped.__  Classes which are designed to be used by Siddhi CEP Java Library for its internal work will not be wrapped. 
* __Clean up everything when you are done.__ - Remember to call *shutdown* of *SiddhiManager* and *SiddhiExecutionPlanRuntime*.
