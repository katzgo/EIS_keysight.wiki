Here lies the documentation for the setup of several types of machines.
### For every type of machine
The programs installed must be:
* Keysight IO Libraries Suite
* Python and libraries
* Pathwave (Optional): for testing

***
# Machine with internet
## To install Python and libraries with dependencies
### Python
Install the latest version of python (3.13.3) that is compatible with the libraries required. From https://www.python.org/downloads/

### Libraries and dependencies
Run in the terminal 
`pip install [library name]`
For the libraries (in that order):
* numpy
* typing-extensions
* pyvisa

# Machine without internet
## To install Python and libraries with dependencies
### Python
Install the latest version of python (3.13.3) that is compatible with the libraries required.
* To do this download the installer from a machine with internet from the official site https://www.python.org/downloads/ and upload it to the machine without internet. Run it there and modify the installation to be included in the path (it is the last checkbox and in the next step the next one unchecked. NOTE: you should only check two new boxes). Keep the installer in the computer, as it can modify it later.

### Libraries and dependencies
1. In a machine with internet search for the library's whl file with the following considerations:
* The python version should match (e.g. 313 means the 3.13 version, you can check the version with python --version in the terminal)
* The architecture of the machine should match the file's name (e.g. amd64 for a windows machine, you can also download multiple files and check them individually)
NOTE: If the error "[filename].whl is not a supported wheel on this platform" pops up later, then the considerations where not met.
2. Upload the files to the machine without internet in a local folder.
3. Open the terminal in the folder where the files are at and run 
`pip install [filename].whl`
The libraries required are numpy, typing extensions and pyvisa. Perform steps 1 to 3 to install them locally.
These are the links where the files are located and the names of the files that worked in the laboratory computer. typing extensions should be installed before pyvisa because it is its dependency.
* https://pypi.org/project/numpy/#files
numpy-2.2.5-cp313-cp313-win_amd64.whl
* https://pypi.org/project/typing-extensions/#files
typing_extensions-4.13.2-py3-none-any.whl 
* https://pypi.org/project/PyVISA/#files
pyvisa-1.15.0-py3-none-any.whl