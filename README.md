HMS Drug Association

A Java-based project for HMS Drug Association, built using Apache Maven.

Table of Contents
Prerequisites
Project Installation
Java JDK Setup
Maven Installation
Environment Variables
Build the Project
Run the Application
Troubleshooting
Prerequisites

Make sure the following software is installed:

Software	Version
Java JDK	25.0.5.1
Apache Maven	3.8.9
Operating System	Windows 10 / 11
Command Prompt	Windows CMD
Download links
Java JDK 25: https://www.oracle.com/asean/java/technologies/downloads/#jdk25-windows
Apache Maven 3.8.9: https://archive.apache.org/dist/maven/maven-3/3.8.9/binaries/apache-maven-3.8.9-bin.zip
Project source code: https://github.com/NguyenTungLam411/ML-DRUG-MINING/blob/main/hms-drug-association.zip
Project Installation
Step 1: Download the source code
Download hms-drug-association.zip from the GitHub link above.
Extract the ZIP file.
Move the extracted project folder to your Desktop.

Expected project structure:

text
Desktop/
└── hms-drug-association/
    └── hms-drug-association/
        ├── pom.xml
        └── ...

Step 2: Install Java JDK
Download the Windows x64 Installer for JDK 25.
Run the installer.
Complete the installation.

Java installation directory:

text
C:\Program Files\Java\jdk-25.0.5.1


Verify Java installation:

cmd
java -version
javac -version

Step 3: Install Apache Maven 3.8.9
Download the Maven ZIP archive.
Extract the downloaded archive.
Move the extracted Maven folder into:
text
C:\Users\LAM NGUYEN\Apache


Expected Maven installation directory:

text
C:\Users\LAM NGUYEN\Apache\apache-maven-3.8.9-bin\apache-maven-3.8.9


Verify that the Maven directory contains:

text
bin/
boot/
conf/
lib/

Step 4: Configure Environment Variables

Open Windows Environment Variables:

Press Win + R.
Enter sysdm.cpl.
Select Advanced.
Click Environment Variables.

Under User variables, create or update the following variables:

Variable	Value
JAVA_HOME	C:\Program Files\Java\jdk-25.0.5.1
MAVEN_HOME	C:\Users\LAM NGUYEN\Apache\apache-maven-3.8.9-bin\apache-maven-3.8.9

Edit the existing Path variable and add:

text
%JAVA_HOME%\bin
%MAVEN_HOME%\bin


Click OK to save all changes.

Close and reopen Command Prompt.

Step 5: Verify Java and Maven

Run the following commands:

cmd
echo %JAVA_HOME%
java -version
javac -version

echo %MAVEN_HOME%
where mvn
mvn -version


Expected Maven output:

text
Apache Maven 3.8.9
Maven home: C:\Users\LAM NGUYEN\Apache\...
Java version: 25.0.5.1

Build the Project
Step 6: Navigate to the project directory

Open Command Prompt and execute:

cmd
cd "C:\Users\LAM NGUYEN\Desktop\hms-drug-association\hms-drug-association"


Verify that the Maven configuration file exists:

cmd
dir pom.xml

Step 7: Build the project

Run:

cmd
mvn clean install


This command performs the following tasks:

Cleans previous build artifacts.
Downloads required Maven dependencies.
Compiles the source code.
Executes available unit tests.
Packages the application.
Installs the generated artifact into the local Maven repository.

A successful build should display:

text
[INFO] BUILD SUCCESS

Run the Application
Step 8: Start the application

From the project root directory, execute:

cmd
mvn spring-boot:run


Wait for the application to finish starting.

For a Spring Boot web application, the console should display a startup message similar to:

text
Started Application
Tomcat started on port 8080

Step 9: Access the application

Open your web browser and navigate to:

http://localhost:8080

The application should be accessible locally once the server has started successfully.

Run the Application Again

After the initial installation and build, you do not need to reinstall Java or Maven.

To start the application again:

cmd
cd "C:\Users\LAM NGUYEN\Desktop\hms-drug-association\hms-drug-association"

mvn spring-boot:run

Troubleshooting
1. Java is not recognized

Error:

text
'java' is not recognized as an internal or external command


Solution:

Verify that Java JDK is installed.
Check the JAVA_HOME variable.
Add %JAVA_HOME%\bin to the existing Path variable.
Restart Command Prompt.
2. Maven is not recognized

Error:

text
'mvn' is not recognized as an internal or external command


Solution:

Verify the Maven installation directory.
Make sure the directory contains bin\mvn.cmd.
Check the MAVEN_HOME variable.
Add %MAVEN_HOME%\bin to Path.
Restart Command Prompt.
3. JAVA_HOME is not defined correctly

Error:

text
The JAVA_HOME environment variable is not defined correctly.


Solution:

Make sure JAVA_HOME points to the actual JDK root directory:

text
C:\Program Files\Java\jdk-25.0.5.1


Do not append \bin to JAVA_HOME.

4. Maven cannot find pom.xml

Error:

text
The goal you specified requires a project to execute
but there is no POM in this directory.


Solution:

Navigate to the directory containing pom.xml before executing Maven commands.

5. Port 8080 is already in use

If the application cannot start because port 8080 is occupied, check whether another application is using that port or configure a different server port.

Useful Maven Commands
Command	Description
mvn -version	Check Maven installation
mvn clean	Clean previous build
mvn compile	Compile source code
mvn test	Run unit tests
mvn package	Package the application
mvn install	Install artifact locally
mvn clean install	Clean and build the project
mvn spring-boot:run	Start a Spring Boot application
Project Information
Project Name: HMS Drug Association
Build Tool: Apache Maven 3.8.9
Programming Language: Java
JDK Version: 25.0.5.1
Operating System: Windows 10 / 11
Local Application URL: http://localhost:8080
Notes
Java and Maven only need to be installed once per development environment.
Run Maven commands from the directory containing pom.xml.
Keep the Command Prompt window open while the application is running.
The Spring Boot startup command and port should match the actual project configuration.

Installation and setup complete.
