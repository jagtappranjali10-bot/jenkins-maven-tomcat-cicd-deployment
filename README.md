# jenkins-maven-tomcat-cicd-deployment
Automated CI/CD pipeline using Jenkins, Maven, and Apache Tomcat 10 to build and deploy a Java WAR application.

## Project Overview

In this hands-on project, I worked on building and deploying a Java web application using Jenkins, Maven, and Apache Tomcat. The main purpose was to understand the application build and deployment process. 
First, I configured Java, Maven, Jenkins, and Tomcat. 
Then, I reviewed the pom.xml file to understand the project dependencies and build configuration. 
I manually executed the Maven build command to generate a WAR file in the target directory. 
After that, I configured the WAR file path in Jenkins and used the configured deployment step to deploy the application to Apache Tomcat. 
Finally, I verified that the application was accessible through the browser. 
During this activity, I also investigated and resolved a Jenkins file-permission issue, which helped me gain practical experience in 
application builds, deployment configuration, and troubleshooting.

## Technologies Used

- Linux
- Java
- Jenkins
- Apache Maven
- Apache Tomcat
- WAR File

## Implementation Steps

### Step 1: Environment Setup

Configured the required tools:

- Java JDK
- Apache Maven
- Jenkins
- Apache Tomcat

### Step 2: Maven Project Configuration

Prepared the Java web application and configured the `pom.xml` file.
The project used WAR packaging to generate a deployable Java web application.

### Step 3: Jenkins Build Configuration

Configured Jenkins to execute the Maven build.

The build process included:

1. Reading the Maven project configuration.
2. Downloading required dependencies.
3. Compiling Java source code.
4. Running tests.
5. Generating the WAR file.

Maven command:

```bash
mvn clean package
```

### Step 4: WAR File Generation

After the Maven build completed successfully, the WAR file was generated in the `target` directory.

Example:

```text
target/myapp.war
```

### Step 5: Application Deployment

Deployed the generated WAR file on Apache Tomcat.
Verified that the application was accessible through the browser.

## Issue Faced: Jenkins Build Permission Error

### Problem

During the Maven build, Jenkins failed to delete a previously generated class file.

Error:

```text
Failed to delete AppTest.class
```

### Root Cause

The Jenkins user did not have the required permissions to modify or delete files in the build directory.

### Troubleshooting

Checked the Jenkins workspace permissions.

Example command:

```bash
sudo -u jenkins test -w target/test-classes/com/fresco/play
```

The permission check indicated that Jenkins did not have write access.

### Solution

Corrected the required file ownership and permissions.
Reran the Jenkins Maven build.

### Result

- Jenkins build completed successfully.
- Maven generated the WAR file.
- The WAR file was deployed on Tomcat.
- Application accessibility was verified.

## Screenshots

1. Jenkins build configuration.
2. Maven build execution.
3. Permission error.
4. Successful Jenkins build.
5. Generated WAR file.
6. Application running on Tomcat.

## What I Learned

- Jenkins build execution
- Maven project configuration
- Java WAR packaging
- Apache Tomcat deployment
- Linux file ownership and permissions
- Jenkins troubleshooting
- Application deployment validation
