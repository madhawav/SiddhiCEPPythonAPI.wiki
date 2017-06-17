Siddhi CEP can be installed as a Python Library from Source Code. No binary releases are available as of now.

# Prerequisites
The current version is tested with Unix/Linux based operating systems. 

The following dependencies should be installed prior to installation of library.
- Python 2.7 or 3.x (Python 3.5+ recommended)
- Cython (sudo apt-get install cython)
- Python Developer Package (sudo apt-get install python-dev python3-dev)
- Pyjnius (sudo pip install pyjnius)
- PIP Package Manager for Python (for installation)
- Java 8.0 and Maven (maven is required for installation from source)
- libboost for Python (`sudo apt-get install libboost-python-dev`)
- g++ and other development tools
  - `sudo apt-get install build-essential g++ autotools-dev libicu-dev build-essential libbz2-dev libboost-all-dev`

# Installation
This is the easiest method to install Siddhi CEP Python API to quickly try-out its features. Alternatively, you may download the source code and install from local copy if you are looking forward to contribute to the code.

Before installation, make sure all the prerequisites (dependencies) are resolved. 

## Install from Online Code
Using the following PIP command, Siddhi CEP Python API can be directly installed from online code available in GitHub.
```
pip3 install git+https://github.com/madhawav/SiddhiCEPPythonAPI.git
```
*Note: In case of permission errors, use `sudo`*

## Install from Downloaded Code
Navigate to source code root and execute the following PIP command.
```
pip3 install .
```
*Note the period (.) at end of command. In case of permission errors, use `sudo`*

## Uninstall
If the library has been installed as explained above, it could be uninstalled using the following pip command.
```
pip3 uninstall siddhi-cep
```
