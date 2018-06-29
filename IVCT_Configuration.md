# Introduction

After checking out the IVCT and test suites out from GitHub, and using gradle build, the IVCT needs some information to adapt to the local environment. There are several options to provide this information. 

## Environment Variables

The user may provide initialisation information via environment variables.

## Default Settings

For each configuration parameter, there is a default setting encoded in the IVCT software.

## Properties file

The IVCT user interfaces (UI and GUI) are using a property file called IVCT.properties to configure the location of the definition files. An example of this file looks like:


    #IVCT Properties File
    #Mon May 08 14:06:01 CEST 2017
    RTI_ID=pRTI
    IVCT_SUT_HOME_ID=C:/IVCT_Runtime/IVCTsut
    IVCT_TS_HOME_ID=C:/IVCT_Runtime/TS_HOME
    IVCT_BADGE_HOME_ID=C:/IVCT_Runtime/Badges

    ivctcommander.queue=commands
    messaging.user=admin
    messaging.pahttps://github.com/marketplacessword=password
    messaging.host=localhost
    messaging.port=61616
    jmstestrunner.queue=commands

Please note, if you want to use the Windows style file separator '\\', you need to use the escape char (e.g. C:\\\\IVCT_Runtime\\\\Badges).

See [IVCT_Runtime](https://github.com/MSG134/IVCT_Runtime) for more information on the following

RTI_ID is a nickname for the RTI being used

The IVCT_SUT_HOME_ID is the folder where the SUT descriptions are located.

The IVCT_TS_HOME_ID is the folder where the IVCT test suites are installed.

The IVCT_BADGE_HOME_ID is the folder where the badges are located.

