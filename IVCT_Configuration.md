# Introduction

After checking out the IVCT and test suites out from GitHub, and using gradle build, the IVCT needs some information to adapt to the local environment. This necessary to be able to locate all components required.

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

## Configuration

The bat files for the test case engine (e.g. TC-0-3.1) need to be extended by the test suite and the RTI libraries. In a given example configuration this would look like:

    set RTI=C:\Program Files\prti1516e\lib\prti1516e.jar
    set IVCT_TS_HOME=c:\IVCT_Runtime\TS_HOME
    set ETC_FRA_Common=%IVCT_TS_HOME%\ETC-Common\ETC_FRA_Common\ETC_FRA_Common\build\libs\ETC_FRA_Common-0.0.1.jar;%IVCT_TS_HOME%\ETC-Common\ETC_FRA_Common\ETC_FRA_Common\libs\*
    set TS_CS_Verification=%IVCT_TS_HOME%\TS_CS_Verification\TS_CS_Verification\build\libs\TS_CS_Verification-0.0.1.jar
    set TS_HLA_Declaration=%IVCT_TS_HOME%\TS_HLA_Declaration\TS_HLA_Declaration\build\libs\TS_HLA_Declaration-0.0.1.jar
    set TS_HLA_Object=%IVCT_TS_HOME%\TS_HLA_Object\TS_HLA_Object\build\libs\TS_HLA_Object-0.0.1.jar
    set TS_HLA_Services=%IVCT_TS_HOME%\TS_HLA_Services\TS_HLA_Services\build\libs\TS_HLA_Services-0.0.1.jar

    set CLASSPATH=%APP_HOME%\lib\TC-0.3.1.jar;%RTI%;%APP_HOME%\lib\MessagingHelpers-0.3.1.jar;%APP_HOME%\lib\slf4j-api-1.7.10.jar;%APP_HOME%\lib\json-simple-1.1.1.jar;%APP_HOME%\lib\activemq-client-5.12.0.jar;%APP_HOME%\lib\logback-classic-1.1.3.jar;%APP_HOME%\lib\logback-core-1.1.3.jar;%APP_HOME%\lib\jcl-over-slf4j-1.7.10.jar;%APP_HOME%\lib\jul-to-slf4j-1.7.10.jar;%APP_HOME%\lib\log4j-over-slf4j-1.7.10.jar;%APP_HOME%\lib\junit-4.10.jar;%APP_HOME%\lib\geronimo-jms_1.1_spec-1.1.1.jar;%APP_HOME%\lib\hawtbuf-1.11.jar;%APP_HOME%\lib\geronimo-j2ee-management_1.1_spec-1.0.1.jar;%APP_HOME%\lib\hamcrest-core-1.1.jar;%ETC_FRA_Common%;%TS_CS_Verification%;%TS_HLA_Declaration%;%TS_HLA_Object%;%TS_HLA_Services%
