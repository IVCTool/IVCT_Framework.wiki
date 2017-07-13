# Command Line Tool
## Purpose
To accept requests from the IVCT operator, send them to JMS bus via the IVCT Commander and to display data returned from the IVCT Commander based on a IVCT operator request or a IVCT generated status information. This interface is intended to be simple and provides a basic means to operate the IVCT. The IVCT Commander interface is meant to be open for other user tools and allows for either a sophisticated Graphical User Interface or a Web Interface as an extension in the future (neither are part of the IVCT project).

## Configuration

The UI requires a IVCT.properties file, a set of Badge descriptions and a set of SUT folders containing SUT specific information.

A new test suite should not mean any code changes to this tool: a new test suite is added by adding the Badge descriptions for the new test suite. The IVCT tool reads this information to present it to the user.

### Example: IVCT.properties

The IVCT user interfaces (UI and GUI) are using a property file called IVCT.properties to configure the location of the definition files. An example of this file looks like:


    #IVCT Properties File
    #Mon May 08 14:06:01 CEST 2017
    RTI_ID=pRTI
    IVCT_SUT_HOME_ID=C:/IVCT_Runtime/IVCTsut
    IVCT_TS_HOME_ID=C:/IVCT_Runtime/TS_HOME
    IVCT_BADGE_HOME_ID=C:/IVCT_Runtime/Badges

    ivctcommander.queue=commands
    messaging.user=admin
    messaging.password=password
    messaging.host=localhost
    messaging.port=61616
    jmstestrunner.queue=commands

Please note, if you want to use the Windows style file separator '\\', you need to use the escape char (e.g. C:\\\\IVCT_Runtime\\\\Badges).

### Example: HelloWorld.json Badge

The HelloWorld.json file provides the runtime folder, dependent Badges and fully qualified test case names in the test suite. The test scheduler does not internally know the package names for the test cases, it dynamically obtains this information through the Badges.

    {
        "id"              : "HelloWorld",
        "name"            : "HelloWorld Tutorial Badge",
        "description"     : "This is a simple example for capability badge to thest the compliance of an federate to the hello world federation.",
        "graphics"        : "some/icon.png",
        "tsRunTimeFolder" : "TS_HelloWorld/TS_HelloWorld/bin",
        "dependency"      : ["HLA-BASE-2016"],
        "requirements"    : [
            {
                "id"            : "IR-HW-0001",
                "description"   : "Test population growing rate",
                "TC"            : "de.fraunhofer.iosb.tc_helloworld.TC0001"
            },
            {
                "id"            : "IP-HW-0002",
                "description"   : "Test inter-country communication",
                "TC"            : "de.fraunhofer.iosb.tc_helloworld.TC0002"
            }
        ]
    }

This badge has 2 explicitly defined interoperability requirements ("IR-HW-0001" and "IR-HW-0002") and the implicitly defined requirements from the dependend badge ("HLA-BASE-2016).

Please note that this is a serialized JSON representation. That means that escape characters need to be quoted. Each interoperability requirement is defined by a unique identification ("id"), a description of the requirement ("description") and the fully qualified name of the executable test case class to test the requirement ("TC"). 

It is necessary to set the name of a SUT and a test suite to be able to run any test cases or test schedules.

## SUT Folder Structure
The _IVCTsut_ folder (found via the %IVCT_CONF\IVCTconfig.xml file) is read by the Command Line Tool and has the following structure: e.g.

`sut1\badge1\TcParam.json`

`sut1\badge2\TcParam.json`

`sut2\badge1\TcParam.json`

`sut2\badge2\TcParam.json`

`sut2\badge3\TcParam.json`

In the `sut1` level, a simple version of the report summary files is written. The name of the file is built as follows: Report_yyyy-MM-dd_hh-mm.txt where the time of creation determines the name.
In a further development stage, the log files will also be stored for in the corresponding testsuite folder.

To test the IVCT: have at least one SUT in the sut folder. After starting the UI, the installation can be checked by executing the following two commands: _listSUT_ to display the SUTs, load one of the SUTs with _setSUT_ and then _listTestSuites_. Both list commands should give a list of one or more items.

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
### Start Conformance Test
Starts the conformance test using a pre-defined running order of the test suites. Set system into a restricted mode to reduce the IVCT operator’s control of the system. The summary log files will state that a conformance test was performed. Once the conformance test has been run the ICVT automatically returns to the non-conformance mode. **Not implemented yet.**
### Abort Conformance Test
Aborts the conformance test. Any summary log files generated will state that the tests do not meet the conformance test standard. Sets the system back into a non-conformance mode to allow the IVCT operator to run test schedules and test cases in any order as needed. **Not implemented yet.**
### List Test Schedules
Provides a list of test schedules which the IVCT operator can start. This list is specific to the currently active test suite.
### Start Test Schedule
Accept a test schedule name from user and start specific test cases for a specific SUT. Each test case name should be displayed when started. At the end of each test case the verdict should be displayed. At the end of the test schedule, the message that the test schedule is completed should be displayed.
### Abort Test Schedule
Will abort the currently running test case (the verdict for the test case should be inconclusive with the message “user aborted”) and end the test schedule by not executing any further test cases of the test schedule.
### List Test Cases
Provides a list of test cases which the IVCT operator can start. This list is specific to the currently active test suite.
### Start Test Case
Accept **test schedule name** and a **test case name** from user and send them to the JMS bus via the IVCT Commander in order to start a specific test case in a specific test schedule for a specific SUT. A Json message with the specified parameters will be sent to the receiving module. In this case the receiving module must be able to interpret the Json message and start the test case with parameters to locate the SUT specific files.
At the end of the test case the verdict should be displayed.
### Abort Test Case
Will abort the currently running test case. The verdict for the test case should be inconclusive with the message “user aborted”. If a test schedule is running, the next test case will be executed. **Not implemented yet.**
### Set Log Level
Sets the log level for filtering log messages created by the test case. In case of a conformance test, the level should be fixed.
### List Verdicts
List the verdicts of the current session. A chronologically ordered list of test case verdicts will be displayed. Duplicate test cases will appear in the sequence in the order they were run. Where a comment was assigned in a test case for the verdict, the comment will also be displayed. 
### Status
Displays currently available information about the test session e.g. SUT name, test suite name, test schedule / case name.
### Terse
Display only important session information of command execution
### Verbose
Display detailed session information of command execution
### Quit
End the command line program. A force quit dialogue has been implemented to allow the UI to be exited when a test case crashes.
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

`quit (q) - quit the program.`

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
