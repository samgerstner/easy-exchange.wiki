# Docker Installation

Follow the steps below to setup and install the project. Please ensure that you have installed any required dependencies before proceeding. 

## Prerequisites
1. Java 8+ Development Kit [[download]](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html)
2. Apache Maven [[download]](https://maven.apache.org/download.cgi)
3. Docker [[download]](https://docs.docker.com/get-docker/)

## Customizing Application Settings
See the [application settings](https://github.com/samgerstner/easy-exchange/wiki/Application-Settings) page for more details.

## Building the Container
After you have modified the application settings to fit your needs, you are ready to start building the container. This consists of two parts: building the Maven project and building the Dockerfile. Follow the steps below the setup the container:

1. Navigate to the directory where you have cloned the project respoitory.
2. Compile the project with Maven by running the `mvn clean package` command. This may take several minutes depending on your machine. At the end, you should see a build successful message.
3. Compile the Dockerfile by running `docker build --tag=easy-exchange:latest .`

## Running the Container
Now that you have built the Docker container image, you can run it like any other Docker container. Get started by running `docker run -p 8080:8080 easy-exchange:latest`