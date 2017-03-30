# Introduction

After checking out the IVCT and test suites out from GitHub, the IVCT needs some information to adapt to the local environment. This necessary to be able to locate all components required.

## Environment Variables

The environment variable IVCT_HOME must be set to the path of test tool IVCT_Framework folder (inclusive).

The environment variable IVCT_TS_HOME must be set to the path where the test suite sources are located (parent folder of TS_HelloWorld, TS_NETN_2.0, TS_RPR_FOM_2.0, etc.).

The environment variable IVCT_CONF must be set to the path of the IVCTconfig.xml file. The location of the sutDir is specified within this file.
## Configuration

After running the Gradle commands described in _Building the IVCT_Framework with Gradle_, it is necessary to change the %APP_HOME%\lib\IEEE1516e-0.3.1.jar in the classpath to an installed RTI jar in the following files:

    %IVCT_TS_HOME%\TS_HelloWorld\HelloWorld\build\install\HelloWorld\bin\HelloWorld.bat
    %IVCT_HOME%\UI\build\install\UI\bin\UI.bat file

Also add

    %IVCT_TS_HOME%\TS_HelloWorld\TS_HelloWorld\build\libs\TS_HelloWorld-0.3.1.jar

and

    %IVCT_HOME%\TC\build\install\TC\lib\TC-0.3.1.jar

to the classpath in the

    %IVCT_HOME%\UI\build\install\UI\bin\UI.bat file.

Have at least one SUT in the sut folder. After starting the IVCT, the installation can be checked by executing the following two commands: lsut (listSUT) to display the SUTs, load one of the SUTs with ssut (setSUT) and then lt (listTestSuites). Both list commands should give a list of one or more items.

## Files Required

In the folder %IVCT_TS_HOME% there needs to be a file with the name IVCTtestsuites.xml with user selected test suites in the form:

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

Where the tsRunFolder is the location the the bin folder created by Eclipse and the packageName is the java package name relative to the bin folder.

## Folders Required

In the folder %IVCT_TS_HOME%\ \<test suite name> there must be a folder with the name _TestSchedules_ containing the test schedule files (formerly located in DemoFolders\IVCTtestSuites\TS_HelloWorld\ \<test suite name>). This folder will be read by the UI to list the test schedules.

