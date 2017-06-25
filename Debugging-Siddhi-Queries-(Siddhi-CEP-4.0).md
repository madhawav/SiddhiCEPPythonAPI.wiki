Siddhi Debugger is a new addition to Siddhi Library in version 4.0. The following features of Siddhi 4.0 Debugger has been exposed to Python using this API.
* Siddhi Debugger Callbacks
* Siddhi Breakpoints (Acquiring and Releasing)
* Querying details on Siddhi QueryState
* Debugging Multi-threaded Siddhi Apps

# Breakpoints and Siddhi Debugger Callbacks
Using Siddhi Debugger, it is possible to place breakpoints on triggering of Siddhi Events. I.e. it is possible to break the query execution on occurrences of designated events (input or output events) and analyze the state of the query. Placing a breakpoint would cause Siddhi Debugger Callback to be triggered whenever a breakpoint is reached.


