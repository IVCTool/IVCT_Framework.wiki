# Command Line Tool
## Purpose
To accept requests from the IVCT operator and send them to JMS bus via the IVCT Commander, and to display data returned from the IVCT Commander based on a IVCT operator request or a IVCT generated status information. This interface is intended to be simple and provides a basic means to operate the IVCT. The IVCT Commander interface is open for other uses and allows for either a more sophisticated Graphical User Interface or a Web Interface as an extension in the future (neither are part of the IVCT project).
## Configuration
The tool read the global variable _IVCT_HOME_ to locate its configuration file. The  tool gets any parameters (e.g. pathnames) it needs from the _IVCTconfig.xml_ configuration file. For example the _testSuites_ path is the location where the test suite folders are located and where the _IVCTtestsuites.xml_ file is found.
A new test suite should not mean any code changes to this tool: a new test suite is added by editing the IVCTtestsuites.xml which specifies the currently valid test suites.
## Status Information
The tool should display information that helps the IVCT operator to follow the test session. This includes announcing that a test schedule is being started, a test schedule has finished, a test case is being started, the verdict when a test case has finished etc.
## Commands
### Set Test Suite
Set the name of the test suite (e.g. TS_HelloWorld) internally. The commands involving test cases and test schedules will use the name of the test suite to locate the corresponding files.
### Set Conformance Test
Set system into a restricted mode to reduce the IVCT operator’s control of the system. Provide a defined running order of the conformance test. Log files will state that a conformance test was performed.
### Unset Conformance Test
Set system into an open mode to allow the IVCT operator to run test schedules and test cases in any order as needed. Log files will state that the tests do not meet the conformance test standard.
### Start Test Case
Accept test case name from user and send it to the JMS bus via the IVCT Commander in order to start a specific test case for a specific SUT.
There are two concepts to consider:
1.	A known folder is used for every SUT
2.	For each SUT, a folder is created to store the SUT specific files
If a known folder is used, the IVCT operator must take care that the current SUT files are loaded to this folder. The IVCT operator only needs to enter the test case name in order to execute the test case. The receiving module only needs to extract the test case name from the JMS message and start the test case.
If an SUT specific folder is used, the IVCT operator must be able to enter both the SUT name and the test case name in order to execute the test case. A Json message with the specified parameters will be sent to the receiving module. In this case the receiving module must be able to interpret the Json message and start the test case with parameters to locate the SUT specific files.
At the end of the test case the verdict should be displayed.
### Start Test Schedule
Same logic as with Start Test Case, except that the name of a schedule of test cases is used. Each test case name should be displayed when started. At the end of each test case the verdict should be displayed. At the end of the test schedule, the message that the test schedule is completed should be displayed.
### Abort Test Case
Will abort the currently running test case. The verdict for the test case should be inconclusive with the message “user aborted”. If a test schedule is running, the next test case will be executed.
### Abort Test Schedule
Will abort the currently running test case (the verdict for the test case should be inconclusive with the message “user aborted”) and end the test schedule by not executing any further test cases of the test schedule.
### List Test Cases
Provides a list of test cases which the IVCT operator can start. This list is specific to the test suite currently being used.
### List Test Schedules
Provides a list of test schedules which the IVCT operator can start. This list is specific to the test suite currently being used.
### List Test Suites
Provides a list of test suites which the IVCT operator can choose.
### Set Log Level
Sets the log level for filtering log messages created by the test case. In case of a conformance test, the level should be fixed.
### Display Log
Get logging information from the JMS and display it in the command line tool. To stop the display it would be useful to react to a simple  <return>  or a  ‘.’  followed by a  <return>.
### Help
A list of available commands and parameters will be shown.
The following commands only apply when SUT specific folders are used
### Add SUT
Create a SUT specific folder to hold the SUT specific parameter files, log files etc. …
### List SUTs
Give the list of SUT specific folders currently available.
### Delete SUT
Delete the SUT specific folder only after a warning that when the command is completed the files are no longer available to the IVCT tool. Allow the IVCT operator to abort the command after reading the warning.

# Internal Structure
There are two threads:
1.	A thread waiting to read user input. The user data will be parsed and checked for any errors before being passed to the IVCT Commander. The Help command can be dealt with locally.
2.	A thread to receive data to display via the IVCT Commander from the JMS bus. The data will be displayed as received unless it required to format it otherwise.

# Appendix
## JSON Examples

{
    "commandType": "startTestCase",
    "testCaseId": "T0001",
    "parameterFile": "C:\\IVCTdata\\SUT01\\parameter.xml"
}

{
    "commandType": "abortTestCase"
}

