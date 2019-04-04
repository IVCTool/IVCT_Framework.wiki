The containerized version of the IVCT consists of several container images. An overview of the container images and the relationships between container images is provided in the following figure.

![IVCT Container Design](images/ContainerDesign.png)

The color coding of the images is:

- **BLUE**: IVCT related container images.
- **GREY**: IVCT data volumes (in a container image or elsewhere).
- **WHITE**: These are outside the scope of the IVCT in this GitHub project. E.g. the HLA RTI related container images. 

The relationships are:

- **links**: container image establishes network connection to other container image at run-time.
- **extends**: container image is based on the other container image (see Dockerfile FROM instruction)
- **mounts**: container image mounts the indicated data volume at run-time

The IVCT container images are described in detail [here](https://github.com/MSG134/IVCT_Framework/wiki/IVCT-Docker-Container-images).

Docker images allow a user to run the IVCT Framework without having to build the IVCT Framework and its dependencies first. All that is required is a functional Docker host. See https://docs.docker.com/install/ for instructions on installing a Docker host.
