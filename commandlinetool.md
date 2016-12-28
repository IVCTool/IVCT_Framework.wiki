# Command Line Tool
## Purpose
To accept requests from the IVCT operator, send them to JMS bus via the IVCT Commander and to display data returned from the IVCT Commander based on a IVCT operator request or a IVCT generated status information. This interface is intended to be simple and provides a basic means to operate the IVCT. The IVCT Commander interface is meant to be open for other user tools and allows for either a sophisticated Graphical User Interface or a Web Interface as an extension in the future (neither are part of the IVCT project).
## Installation
1) Checkout IVCT_Framework, TS_HelloWorld and DemoFolders from GitHub. 
Keep note that TS_HelloWorld's content must be put into the "TS_HelloWorld" subdir of <DemoFolders>/IVCTtestSuites.

2) Use the following sequence of gradlew commands to compile and install the IVCT test system and test suites:

`gradlew clean`

`gradlew cleanEclipse`

`gradlew eclipse`

`gradlew conpileJava`

`gradlew install`

`gradlew installDist`

3) The global variable _IVCT_HOME_ must be set to the path of test tool IVCT_Framework folder (inclusive).

4) The global variable _IVCT_TS_HOME_ must be set to the path where the test suite sources are located (parent folder of TS_HelloWorld, TS_NETN_2.0, TS_RPR_FOM_2.0, etc.).

5) The global variable _IVCT_CONF_ must be set to the path of the _IVCTconfig.xml_ file. This file contains important values necessary to run the IVCT. The locations of the _sutDir_ and the _testSuites_ folders are specified within this file.

6) The _sutDir_ has the following structure:

`sut1\testsuite1\TcParam.json`

`sut1\testsuite2\TcParam.json`

`sut2\testsuite1\TcParam.json`

`sut2\testsuite2\TcParam.json`

In a further development stage, the log files will also be stored for in the corresponding testsuite folder.

7) The testSuites folder has the following structure:

`IVCTtestsuites.xml`

`TS_HelloWorld`

`TS_NETN_2.0`

`TS_RPR_FOM_2.0`

The _IVCTtestsuites.xml_ file serves as the official list of testsuites and provides the package name for the test cases in the test suite. The test scheduler does not internally know the package names for the test cases, thus this provides the way to provide the information.

In the folders _TS_HelloWorld_, _TS_NETN_2.0_ and _TS_RPR_FOM_2.0_ are the testsuites which are lists of test cases corresponding to the IVCT Badges. The SUT Conformance Statement will state will Badges are supported and thus have to be run for the compliance test.

## Preparation
In order to use the IVCT it is necessary to change the %APP_HOME%\lib\IEEE1516e-0.1.0.jar in the classpath to an installed RTI jar in the following files:

%IVCT_TS_HOME%\TS_HelloWorld\HelloWorld\build\install\HelloWorld\bin\HelloWorld.bat

%IVCT_HOME%\UI\build\install\UI\bin\UI.bat file

Also add

%IVCT_TS_HOME%\TS_HelloWorld\TS_HelloWorld\build\libs\TS_HelloWorld-0.0.1.jar

and

%IVCT_HOME%\TC\build\install\TC\lib\TC-0.3.0.jar

to the classpath in the

%IVCT_HOME%\UI\build\install\UI\bin\UI.bat file.

Have at least one SUT in the sut folder. After starting the IVCT, the installation can be checked by executing the following two commands: _listSUT_ to display the SUTs, load one of the SUTs with _setSUT_ and then _listTestSuites_. Both list commands should give a list of one or more items.

## Configuration
The tool reads the global variable _IVCT_TS_HOME_ to locate the checked-out test suite source folders. The tool reads the global variable _IVCT_CONF_ to locate its _IVCTconfig.xml_ configuration file. The tool gets certain parameters (e.g. pathnames) it needs from the _IVCTconfig.xml_ configuration file. The _IVCTconfig.xml_ configuration file must be edited to reflect the location of the folders installed: 1) the _sutDir_ is where the SUT specific files are located 2) the _testSuites_ path_ is the location where the test suite data folders are located and where the _IVCTtestsuites.xml_ file is found.

A new test suite should not mean any code changes to this tool: a new test suite is added by editing the IVCTtestsuites.xml which specifies the currently valid test suites with the new test suite. Then adding the relevant data files for the new test suite which the IVCT tool reads to present to the user.

### Example: IVCTconfig.xml

`<?xml version="1.0" encoding="UTF-8"?>`

`<ivctConfig>`

  `<pathNames>`

  `<sutDir>C:\IVCT\SutFolder</sutDir>`

  `<testSuites>C:\IVCT\TestSuitesFolder</testSuites>`

  `</pathNames>`

`</ivctConfig>`

The _sutDir_ will be used to store the SUT specific information used during the test. The name of the SUT will be that of the name of SUT folder within the _sutDir_.

The _testSuites_ contains the various test suites available. There is a configuration file within this folder to specify which test suites are eligible for use by the test system (see the _IVCTtestsuites.xml_ example below).

### Example: IVCTtestsuites.xml

`<?xml version="1.0" encoding="UTF-8"?>`

`<ivctConfig>`

  `<testSuites>`

    `<testSuite>`

      `<name>TS_HelloWorld</name>`

      `<packageName>de.fraunhofer.iosb.tc_helloworld</packageName>`

      `<tsRunFolder>TS_HelloWorld\TS_HelloWorld\bin</tsRunFolder>`

    `</testSuite>`

    `<testSuite>`

      `<name>TS_NETN_2.0</name>`

      `<packageName>de.fraunhofer.iosb.tc_netn_2.0</packageName>`

      `<tsRunFolder>TS_NETN_2.0\TS_NETN_2.0\bin</tsRunFolder>`

    `</testSuite>`

    `<testSuite>`

      `<name>TS_RPR_FOM_2.0</name>`

      `<packageName>de.fraunhofer.iosb.tc_rpr_fom_2.0</packageName>`

      `<tsRunFolder>TS_RPR_FOM_2.0\TS_RPR_FOM_2.0\bin</tsRunFolder>`

    `</testSuite>`

  `</testSuites>`

`</ivctConfig>`

This file specifies that the three test suites: _TS_HelloWorld_, _TS_NETN_2.0_ and _TS_RPR_FOM_2.0_ are currently available for use by the test system. For each test suite, the corresponding java package name is entered. The package name together with the test case name make up the fully qualified name to start a test case. The _IVCT_TS_HOME_ + tsRunFolder describes the folder where the HLA federation XML files are located for the use by the test cases. This is used as the working folder of the test case. Normally this file will only need to be changed when a new test suite is added to the system.

It is necessary to set the name of a SUT and a test suite to be able to run any test cases or test schedules.

## Run Environment for the TS_HelloWorld Demo Testsuite

These commands lead to a folder structure that is described below. If a user wishes to use other tools or folder structure, he must be prepared to adjust the configuration to match. (Path names maybe an example only - real values depend on the environment where the IVCT is installed)

1) Require an RTI (see RTI documentation to install and start) to run the HLA federation.

2) Require an _Activemq_ Process to support the JMS communication. In the _apache-activemq_ root folder, use the _bin\activemq start_ command.

3) Require an SUT, use the _HelloWorld_ demo. In the folder _%IVCT_TS_HOME%\TS_HelloWorld\HelloWorld\build\install\HelloWorld\bin_, use the command:

HelloWorld.bat

to start the program. A dialogue will then ask for host (RETURN means localhost), country name (enter A),
initial population (RETURN means 100) and number of cycles (RETURN means 1000).

4) Require the LogSink module: go to the folder _%IVCT_HOME%\LogSink\build\install\LogSink\bin_, use the command:

LogSink.bat

to start the program.

5) Require the CmdLineTool: go to the folder _%IVCT_HOME%\UI\build\install\UI\bin_, use the command:

UI.bat file

to start the program. Continue by using the commands explained below.

## Commands
### List SUT
Give the list of SUT specific folders currently available. The SUT files and folders are expected to be copied into the folder specified by the _sutDir_ in the _IVCTconfig.xml_ file using a standard file management tool. The name of the folder will be used as the reference to the SUT during testing.
### Set SUT
Sets the name of the SUT within the IVCT in order to get the corresponding parameter files and provide a name for the location for writing the log files. It is necessary to set the SUT before running any tests.
### List Test Suites
Provides a list of test suites which the IVCT operator can choose. The list of test suites available is dependent on the Conformance Statement of the SUT.
### Set Test Suite
Set the name of the test suite (e.g. _TS_HelloWorld_) internally. The commands involving test cases and test schedules will use the name of the test suite to locate the corresponding files.
### Start Conformance Test
Starts the conformance test using a pre-defined running order of the test suites. Set system into a restricted mode to reduce the IVCT operator’s control of the system. The summary log files will state that a conformance test was performed. Once the conformance test has been run the ICVT automatically returns to the non-conformance mode. **Not implemented yet.**
### Abort Conformance Test
Aborts the conformance test. Any summary log files generated will state that the tests do not meet the conformance test standard. Sets the system back into a non-conformance mode to allow the IVCT operator to run test schedules and test cases in any order as needed. **Not implemented yet.**
### List Test Schedules
Provides a list of test schedules which the IVCT operator can start. This list is specific to the currently active test suite.
### Start Test Schedule
Accept a test schedule name from user and start specific test cases for a specific SUT. Each test case name should be displayed when started. At the end of each test case the verdict should be displayed. At the end of the test schedule, the message that the test schedule is completed should be displayed.
### Abort Test Schedule
Will abort the currently running test case (the verdict for the test case should be inconclusive with the message “user aborted”) and end the test schedule by not executing any further test cases of the test schedule. **Not implemented yet.**
### List Test Cases
Provides a list of test cases which the IVCT operator can start. This list is specific to the currently active test suite.
### Start Test Case
Accept test case name from user and send it to the JMS bus via the IVCT Commander in order to start a specific test case for a specific SUT. A Json message with the specified parameters will be sent to the receiving module. In this case the receiving module must be able to interpret the Json message and start the test case with parameters to locate the SUT specific files.
At the end of the test case the verdict should be displayed.
### Abort Test Case
Will abort the currently running test case. The verdict for the test case should be inconclusive with the message “user aborted”. If a test schedule is running, the next test case will be executed. **Not implemented yet.**
### Set Log Level
Sets the log level for filtering log messages created by the test case. In case of a conformance test, the level should be fixed. **Not implemented yet.**
### List Verdicts
List the verdicts of the current session. A chronologically ordered list of test case verdicts will be displayed. Duplicate test cases will appear in the sequence in the order they were run. Where a comment was assigned in a test case for the verdict, the comment will also be displayed. 
### Status
Displays currently available information about the test session e.g. SUT name, test suite name, test schedule / case name.
### Quit
End the command line program.
### Help
A list of available commands and parameters will be shown.

# Internal Structure
There are three threads:

1.	A thread waiting to read user input. The user data will be parsed and checked for any errors before being passed to thread 3. below.

2.	A thread to receive data to display via the IVCT Commander from the JMS bus. The data will be displayed as it was received unless it required to format it otherwise.

3.	A thread to process commands entered asynchronously. The main thread is thus free to accept a restricted range of commands.

## Sample Test Session

A command is shown in **shown in bold**, "-->" means the following value was returned ie.


**_Command_**

--> _Response_



An extract of an actual Test Session is shown below:

**h**

`-->	listSUT (lsut) - list SUT folders`

`setSUT (ssut) - set active SUT`

`listTestSuites (lt) - list the available test suites`

`setTestSuite (st) - set the name of the test suite to be used`

`startConformanceTest (sct) - start conformance test`

`abortConformanceTest (act) - abort conformance test`

`listTestSchedules (lts) - list the available test schedules for the test suite`

`startTestSchedule (sts) - start the named test schedule`

`abortTestSchedule (ats) - abort the running test schedule`

`listTestCases (ltc) - list the available test cases for the test suite`

`startTestCase (stc) - start the named test case`

`abortTestCase (atc) - abort the running test case`

`setLogLevel (sll) - set the log level for logging - error, warning, debug, info`

`listVerdicts (lv) - list the verdicts of the current session`

`quit (q) - quit the program`

`help (h) - display the help information`

**lsut**

`-->	The SUTs are:`

`fed2`

`fed1`

**ssut fed2**

`-->	{`

`"commandType" : "setSUT",`

`"sequence" : "4",`

`"sut" : "fed2"`

`}`

**lt**

`-->	TS_NETN_2.0`

`TS_HelloWorld`

`TS_RPR_FOM_2.0`

**st TS_HelloWorld**

`-->	{`

`"commandType" : "setTestSuite",`

`"sequence" : "5",`

`"testSuiteName" : "TS_HelloWorld"`

`}`

**lts**

`-->	Badge22`

`Badge12`

`Badge2`

`Badge1`

**sts Badge1**

`-->	de.fraunhofer.iosb.tc_helloworld`

`Start Test Case: TC0001`

`{`

`"commandType" : "startTestCase",`

`"sequence" : "6",`

`"testCaseId" : "de.fraunhofer.iosb.tc_helloworld.TC0001",`

`"tcParam" : {`

`"federationName" : "HelloWorld",`

`"rtiHostName" : "localhost",`

`"sutFederateName" : "A"`

`}`

`}`

`The commandType name is: announceVerdict`

`The test case name is: TC0001`

`The test case verdict is: PASSED`

`The test case verdict text is: ok`

`de.fraunhofer.iosb.tc_helloworld`

`Start Test Case: TC0002`

`{`

`"commandType" : "startTestCase",`

`"sequence" : "7",`

`"testCaseId" : "de.fraunhofer.iosb.tc_helloworld.TC0002",`

`"tcParam" : {`

`"federationName" : "HelloWorld",`

`"rtiHostName" : "localhost",`

`"sutFederateName" : "A"`

`}`

`}`

`The commandType name is: announceVerdict`

`The test case name is: TC0002`

`The test case verdict is: PASSED`

`The test case verdict text is: ok`

`Test schedule finished: Badge1`

The above expands the help command, lists the SUTs, sets the SUT fed2, lists the test suites, sets the test suite as TS_HelloWorld and starts the test schedule Badge1.
