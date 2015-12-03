# Using the framework with a 3rd-party RTI implementation
In most cases you will want to use the IVCT-Framework together with a RTI-implementation, e.g. the Pitch RTI.
Since such an implementation can not be included in this open-source project, you will have to install that RTI by yourself and afterwards do some adjustments to the configuration of the IVCT_Framework.
These adjustments should be described here.

## Removing the IEEE1516e project/library from the classpath
Since the IEEE1516e project inside the IVCT_Framework acts as a placeholder for the IEEE1516e classes delivered with most of the RTI implementations, you will have to remove this project or the generated library from the classpath.
If you are using eclipse, you will have to go to the "Run configurations" settings to do that. If you are using the distributions built by gradle, then you will have to update the batch scripts of that distributions.

## Adding the necessary RTI libraries to the classpath
To be able to use such a 3rd-party RTI you will have to include its jars to the classpath. 
If you are using eclipse, you will have to go to the "Run configurations" settings to do that. If you are using the distributions built by gradle, then you will have to update the batch scripts of that distributions.

