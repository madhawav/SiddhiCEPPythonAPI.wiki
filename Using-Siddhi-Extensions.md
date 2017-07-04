# Obtaining Siddhi Extensions
Compiled versions of Siddhi Extensions can be downloaded from [WSO2 Releases Maven Repository](http://maven.wso2.org/nexus/content/repositories/releases/org/wso2/extension/siddhi/). The sources are available at [WSO2 Extensions GitHub Repository](https://github.com/wso2-extensions/). 
* Maths Siddhi Extension - [JAR - Siddhi CEP 4.x](http://maven.wso2.org/nexus/content/repositories/releases/org/wso2/extension/siddhi/execution/math/siddhi-execution-math/4.0.0/) | [JAR - Siddhi CEP 3.1](http://maven.wso2.org/nexus/content/repositories/releases/org/wso2/extension/siddhi/execution/math/siddhi-execution-math/3.2.0/)
* Strings Siddhi Extension - [JAR - Siddhi CEP 4.x](http://maven.wso2.org/nexus/content/repositories/releases/org/wso2/extension/siddhi/execution/string/siddhi-execution-string/4.0.0/) | [JAR - Siddhi CEP 3.1](http://maven.wso2.org/nexus/content/repositories/releases/org/wso2/extension/siddhi/execution/string/siddhi-execution-string/3.2.0/) 
* [Complete list of Ready Made Siddhi Extensions](https://docs.wso2.com/display/CEP400/SiddhiQL+Guide+3.0#SiddhiQLGuide3.0-SiddhiExtensions)

Alternatively, [custom extensions](https://docs.wso2.com/display/CEP400/SiddhiQL+Guide+3.0#SiddhiQLGuide3.0-WritingCustomExtensions) can be written to suite users needs.
# Loading Siddhi Extensions to Python Wrapper
**All the required Siddhi extensions should be loaded prior to calling any methods  in Siddhi CEP Library**. 

The above statement excludes method _SiddhiLoader.addExtensionsPath()_ which is used to load extensions. Therefore, as the very first step, load all the extensions you wish to use in your Python Program. 

The extensions are loaded by providing the path of the extension JAR file to _SiddhiLoader.addExtensionsPath()_ as follows.
```python
SiddhiLoader.addExtensionPath("path_to_extension_jar")
```
It is possible to include all the extension JARs in a directory by specifying the location of directory followed by `/*`.
```python
SiddhiLoader.addExtensionPath("path_of_directory_with_extension_jars/*")
```
For loading most of the extensions, the above mentioned procedure is sufficient. However, for certain rare cases, it is required to manually configure the loaded extension with Siddhi Manager. In such cases, after loading the Siddhi Extension JAR as mentioned before, call `SiddhiManager.setExtension("Extension Name", "Fully Qualified Type Name of Extension-Class")` to configure the loaded extension with Siddhi Manager.

For more details and potential use cases of extensions, refer [Extensions Tests for Siddhi 3.1](https://github.com/madhawav/SiddhiCEPPythonAPI/blob/master/Tests/SiddhiCEP3Tests/ExtensionsTest.py) and [Extensions Tests for Siddhi 4.x](https://github.com/madhawav/SiddhiCEPPythonAPI/blob/master/Tests/SiddhiCEP4Tests/ExtensionsTest.py).