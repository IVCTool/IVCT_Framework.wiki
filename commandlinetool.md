# Command Line Tool
## Purpose
To accept requests from the IVCT operator, send them to JMS bus via the IVCT Commander and to display data returned from the IVCT Commander based on a IVCT operator request or a IVCT generated status information. This interface is intended to be simple and provides a basic means to operate the IVCT. The IVCT Commander interface is meant to be open for other user tools and allows for either a sophisticated Graphical User Interface or a Web Interface as an extension in the future (neither are part of the IVCT project).
## Configuration
The tool reads the global variable _IVCT_HOME_ to locate its configuration file. The tool gets any parameters (e.g. pathnames) it needs from the _IVCTconfig.xml_ configuration file. For example the _testSuites_ path is the location where the test suite folders are located and where the _IVCTtestsuites.xml_ file is found.
A new test suite should not mean any code changes to this tool: a new test suite is added by editing the IVCTtestsuites.xml which specifies the currently valid test suites.

### Example: IVCTconfig.xml

`<?xml version="1.0" encoding="UTF-8"?>`

`<ivctConfig>`

  `<pathNames>`

  `<sutDir>C:\IVCT\SutFolder</sutDir>`

  `<testSuites>C:\IVCT\TestSuitesFolder</testSuites>`

  `</pathNames>`

`</ivctConfig>`

The _SutFolder_ will be used to store the SUT specific information used during the test. The name of the SUT will be that of the name of SUT folder within the _SutFolder_.

The _TestSuitesFolder_ contains the various test suites available. There is a configuration file within this folder to specify which test suites are eligible for use by the test system (see the _IVCTtestsuites.xml_ example below).

### Example: IVCTtestsuites.xml

`<?xml version="1.0" encoding="UTF-8"?>`

`<ivctConfig>`

  `<testSuites>`

    `<testSuite>`

      `<name>TS_HelloWorld</name>`

      `<packageName>de.fraunhofer.iosb.tc_helloworld</packageName>`

    `</testSuite>`

    `<testSuite>`

      `<name>TS_NETN_2.0</name>`

      `<packageName>de.fraunhofer.iosb.tc_netn_2.0</packageName>`

    `</testSuite>`

    `<testSuite>`

      `<name>TS_RPR_FOM_2.0</name>`

      `<packageName>de.fraunhofer.iosb.tc_rpr_fom_2.0</packageName>`

    `</testSuite>`

  `</testSuites>`

`</ivctConfig>`

This file specifies that the three test suites: _TS_HelloWorld_, _TS_NETN_2.0_ and _TS_RPR_FOM_2.0_ are currently available for use by the test system. For each test suite, the corresponding java package name is entered. The package name with the test case name make up the fully qualified name to start a test case. Normally this file will only need to be changed when a new test suite is added to the system.

## Status Information
The tool should display information that helps the IVCT operator to follow the test session. This includes announcing that a test schedule is being started, a test schedule has finished, a test case is being started, the verdict when a test case has finished etc.

## Preparation
In order to use the IVCT and be able to execute commands (The commands are specified below in more detail), it is necessary to set the _IVCT_HOME_ global variable, have the _TestSuitesFolder_ correctly installed and have at least one SUT in the _SutFolder_. After starting the IVCT, the installation can be checked by executing the following two commands: _listTestSuites_ and _listSUT_. Both commands should give a list of one or more items.

It is necessary to set the name of a test suite and a SUT to be able to run any test cases or test suites.

## Commands
### List SUT
Give the list of SUT specific folders currently available. The SUT files and folders are expected to be copied into the folder specified by the _SutFolder_ in the _IVCTconfig.xml_ file using a standard file management tool. The name of the folder will be used as the reference to the SUT during testing.
### Set SUT
Sets the name of the SUT within the IVCT in order to get the corresponding parameter files and provide a name for the location for writing the log files. It is necessary to set the SUT before running any tests.
### List Test Suites
Provides a list of test suites which the IVCT operator can choose. The list of test suites available is dependent on the Conformance Statement of the SUT.
### Set Test Suite
Set the name of the test suite (e.g. _TS_HelloWorld_) internally. The commands involving test cases and test schedules will use the name of the test suite to locate the corresponding files.
### Start Conformance Test
Start the conformance test using a pre-defined running order of the test suites. Set system into a restricted mode to reduce the IVCT operator’s control of the system. The log files will state that a conformance test was performed.
### Abort Conformance Test
Abort the conformance test. Set system back into an open mode to allow the IVCT operator to run test schedules and test cases in any order as needed. The log files will state that the tests do not meet the conformance test standard.
### List Test Schedules
Provides a list of test schedules which the IVCT operator can start. This list is specific to the currently active test suite.
### Start Test Schedule
Same logic as with Start Test Case, except that the name of a schedule of test cases is used. Each test case name should be displayed when started. At the end of each test case the verdict should be displayed. At the end of the test schedule, the message that the test schedule is completed should be displayed.
### Abort Test Schedule
Will abort the currently running test case (the verdict for the test case should be inconclusive with the message “user aborted”) and end the test schedule by not executing any further test cases of the test schedule.
### List Test Cases
Provides a list of test cases which the IVCT operator can start. This list is specific to the currently active test suite.
### Start Test Case
Accept test case name from user and send it to the JMS bus via the IVCT Commander in order to start a specific test case for a specific SUT. A Json message with the specified parameters will be sent to the receiving module. In this case the receiving module must be able to interpret the Json message and start the test case with parameters to locate the SUT specific files.
At the end of the test case the verdict should be displayed.
### Abort Test Case
Will abort the currently running test case. The verdict for the test case should be inconclusive with the message “user aborted”. If a test schedule is running, the next test case will be executed.
### Set Log Level
Sets the log level for filtering log messages created by the test case. In case of a conformance test, the level should be fixed.
### List Verdicts
List the verdicts of the current session. A chronologically ordered list of test case verdicts will be displayed. Duplicate test cases will appear as run. Where a comment was assigned in a test case for the verdict, the comment will also be displayed. 
### Quit
End the command line program.
### Help
A list of available commands and parameters will be shown.

# Internal Structure
There are two threads:
1.	A thread waiting to read user input. The user data will be parsed and checked for any errors before being passed to the IVCT Commander. The Help command can be dealt with locally.
2.	A thread to receive data to display via the IVCT Commander from the JMS bus. The data will be displayed as received unless it required to format it otherwise.

# Appendix
## JSON Examples

`{`

    `"commandType": "startTestCase",`

    `"testCaseId": "de.fraunhofer.iosb.tc_helloworld.T0001",`

    `"parameterFile": "C:\\IVCT\SutFolder\\SUT01\\parameter.xml"`

`}`

`{`

    `"commandType": "abortTestCase"`

`}`

## Installation

1) The global variable IVCT_HOME must be set to the location of the IVCTconfig.xml file. This file contains important values necessary to run the IVCT. A sample of this file is shown here:

`<?xml version="1.0" encoding="UTF-8"?>`

`<ivctConfig>`

`<pathNames>`

`<sutDir>H:\Projects\Hla\MSG-134\IVCTsuts</sutDir>`

`<testSuites>H:\Projects\Hla\MSG-134\IVCTtestSuites</testSuites>`

`</pathNames>`

`</ivctConfig>`

The sutDir is the root folder where the SUTs are located.
The testSuites are where the testsuites and corresponding badges are located.

2) The sutDir has the following structure:

`sut1\testsuite1\TcParam.json`

`sut1\testsuite2\TcParam.json`

`sut2\testsuite1\TcParam.json`

`sut2\testsuite2\TcParam.json`

In a further development stage, the log files will also be stored for in the corresponding testsuite folder.

3) The testSuites folder has the following structure:

`IVCTtestsuites.xml`

`TS_HelloWorld`

`TS_NETN_2.0`

`TS_RPR_FOM_2.0`

The IVCTtestsuites.xml file has the following contents:

`<?xml version="1.0" encoding="UTF-8"?>`

`<ivctConfig>`

`<testSuites>`

`<testSuite>`

`<name>TS_HelloWorld</name>`

`<packageName>de.fraunhofer.iosb.tc_helloworld</packageName>`

`</testSuite>`

`<testSuite>`

`<name>TS_NETN_2.0</name>`

`<packageName>de.fraunhofer.iosb.tc_netn_2.0</packageName>`

`</testSuite>`

`<testSuite>`

`<name>TS_RPR_FOM_2.0</name>`

`<packageName>de.fraunhofer.iosb.tc_rpr_fom_2.0</packageName>`

`</testSuite>`

`</testSuites>`

`</ivctConfig>`

This file serves as the official list of testsuites and provides the package name for the test cases in the test suite. The test scheduler does not internally know the package names for the test cases, thus this provides the way to provide the information.

In the folders TS_HelloWorld, TS_NETN_2.0 and TS_RPR_FOM_2.0 are the testsuites which are lists of test cases corresponding to the IVCT Badges. The SUT Conformance Statement will state will Badges are supported and thus have to be run for the compliance test.



## Run Environment for the TS_HelloWorld Testsuite

(Path names are often example only - real values depend on the environment where the IVCT is installed)

1) Require an RTI (see RTI documentation to install and start) to run the HLA federation.

2) Require an Activemq Process to support the JMS communication. In the apache-activemq root folder, use the bin\activemq start command.

3) Require an SUT, use the HelloWorld demo. Either start in Eclipse or in the folder TS_HelloWorld\HelloWorld\bin, use a command similar to:

java -classpath .;"C:\Program Files\prti1516e\lib\prti1516e.jar" de.fraunhofer.iosb.helloworld.HelloWorld

to start the program. A dialogue will then ask for host (RETURN means localhost), country name (enter A),
initial population (RETURN means 100) and number of cycles (RETURN means 1000).

4) Require the test case scheduler: start (Run As) in Eclipse TC/src/main/java/de.fraunhofer.iosb.testrunner.JMSTestRunner.java as a Java Application

5) Require the CmdLineTool: start (Run As) in Eclipse UI/src/main/java/de.fraunhofer.iosb.ivct.CmdLineTool.java as a Java Application and continue by using the commands explained earlier in this document.

## Sample Test Session

A Test Session may look as follows: a command (**shown in bold**) is entered, "-->" means return the following value using the sample data available


Command

--> Response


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
