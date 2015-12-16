#The JMSTestRunner

The JMSTestRunner allows to start a test case via sending the classname of the test case via the JMS-Queue named "commands".

Since there is no plugin mechanism for the JMSTestRunner at the moment, you will have to add the jar containing the Test case to the classpath of the TestRunner.

If you are using eclipse you can simply add the eclipse-project containing the test case to the launch configuration of the JMSTestRunner.

After setting up the classpath and starting the JMSTestRunner, you open the webfrontend of activemq and navigate to Queues. There you should find a "commands" queue. By clicking on "Send to" a window will open where you can type in the classname of the TestCase (e.g. de.fraunhofer.iosb.tc_helloworld.TC0001).
By receiving this message, the JMSTestRunner will instantiate the test case and execute it.

![](images/activeMQ_001.PNG)
![](images/activeMQ_002.PNG)
![](images/activeMQ_003.PNG)
![](images/activeMQ_004.PNG)
![](images/activeMQ_005.PNG)