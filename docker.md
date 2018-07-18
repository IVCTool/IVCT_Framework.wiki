Docker images allow a user to run the IVCT Framework without having to build the IVCT Framework and its dependencies first. All that is required is a functional Docker host. See https://docs.docker.com/install/ for instructions on installing a Docker host.

# Building Docker images for IVCT Framework Components

Every IVCT Component has a [Dockerfile](https://docs.docker.com/engine/reference/builder/) that describes how to build a Docker image for that component. After building the IVCT Framework using Gradle as described [here](https://github.com/MSG134/IVCT_Framework/wiki/gradleDoc) the Docker image build can be started as follows from the directory of the Dockerfile:

`docker build --build-arg version=<version> -t <image tag> .`

The Dockerfiles for the IVCT Components utilize the distributions created by the gradle install process. The distribution zip is unzipped to the Docker image, and the entry point of the image is configured to start the component.

## TC Runner (TC.exec)

The Testcase Runner component image extends the Pitch LRC image hosted in the **app-docker136.hex.tno.nl** Docker registry. This Pitch LRC image includes some basic funtionality for a HLA federate. The LRC image exposes the LRC libraries at the $LRC_CLASSPATH classpath, and waits for the crc start before starting the TC Runner.

**Environment Variables**

| Environment Variable Name  | Description |
| ------------- | ------------- |
| ACTIVEMQ_HOST | Hostname/IP of the Active MQ host |
| ACTIVEMQ_PORT | Port at which Active MQ can be reached at the host |
| IVCT_CONF | Location of the [IVCT Configuration directory](https://github.com/MSG134/IVCT_Framework/wiki/IVCT_Configuration) |
| LRC_MINSLEEP | Time to sleep before starting the Testcase Runner |
| PITCH_ADVERTISE_ADDRESS | Hostname and port range to expose to the Docker host (for example 100.101.102.103:6100-6110) |

## IVCT GUI

The IVCT GUI extends the official Tomcat JRE8 image. The war files for the GUI Serber and GUI Frontend resulting from the Gradle build are simply added to the tomcat webapps folder.

**Environment Variables**

| Environment Variable Name  | Description |
| ------------- | ------------- |
| ACTIVEMQ_HOST | Hostname/IP of the Active MQ host |
| ACTIVEMQ_PORT | Port at which Active MQ can be reached at the host |
| IVCT_CONF | Location of the [IVCT Configuration directory](https://github.com/MSG134/IVCT_Framework/wiki/IVCT_Configuration) |

## LogSink

LogSink extends the official JRE 8 Alpine image because it is basically a standalone Java application. The distribution zip resulting from the Gradle build is copied to the image filesystem, and the startup script from the distribution is set as the entrypoint of the image.

**Environment Variables**

| Environment Variable Name  | Description |
| ------------- | ------------- |
| ACTIVEMQ_HOST | Hostname/IP of the Active MQ host |
| ACTIVEMQ_PORT | Port at which Active MQ can be reached at the host |
| IVCT_CONF | Location of the [IVCT Configuration directory](https://github.com/MSG134/IVCT_Framework/wiki/IVCT_Configuration) |

