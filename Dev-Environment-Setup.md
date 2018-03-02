Instructions for installing and using the following software:
* Java Development Kit (JDK) - [JDK install](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* Development Environment (IDE) -[Spring Tool Suite Install (Built on Eclipse)](https://spring.io/tools/sts)
* Github - set up an account and make sure you have access to MQE 
* Sourcetree  [Source Tree Git Client Install](https://www.atlassian.com/software/sourcetree)
* Maven [Maven Install](https://maven.apache.org/)

Not all the software listed above must be installed, and alternatives exists. You are free to use a different but equivalent tool than one listed above but if you are unsure it is recommended to choose the recommended tool. If you have problems it will be easier for you to find help from someone else in the project. 

# MQE Development Environment Setup

## Step 1: Create a local development folders
For example:
`C:\dev\mqe`

## Step 2: Install Java JDK
Follow the instructions and install a JDK 1.7 or newer: [Oracle JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

## Step 3: Install latest version of Eclipse
Follow the instructions here: http://www.eclipse.org/downloads/
* Click "download packages"
* Select "Eclipse IDE for Java EE Developers, 64 bit"
* Point workspace to local directory (e.g. "C:\dev\DQA")

## Step 4: Install Spring IDE
Find installation within "Eclipse Marketplace" in Eclipse "Help" menu

## Step 5: Join Github repository

Process:
* Create account (or use existing account)
* Contact MQE project team and given them your account and ask to be added to project
* Wait to be invited to join the repositories

Here are the MQE related repositories:
* [dqa-hl7-util](https://github.com/immregistries/dqa-hl7-util)
* [dqa-message-hub](https://github.com/immregistries/dqa-message-hub)
* [dqa-nist-validator-connector](https://github.com/immregistries/dqa-nist-validator-connector)
* [dqa-validator](https://github.com/immregistries/dqa-validator)
* [dqa-codebase-client](https://github.com/immregistries/dqa-codebase-client)
* [dqa-codebase-util](https://github.com/immregistries/dqa-codebase-util)
* [dqa-codebase](https://github.com/immregistries/dqa-codebase)
* [dqa-command-line](https://github.com/immregistries/dqa-command-line)
* [dqa-webui](https://github.com/immregistries/dqa-webui)
* [dqa-database](https://github.com/immregistries/dqa-database)

# Step 5: Install Maven

Installation site is here: [Maven.org](http://maven.apache.org/install.html)

For Windows users, you can also see instructions here: [mkyong.com](http://www.mkyong.com/maven/how-to-install-maven-in-windows/)

# Step 6: Prep project for Eclipse

This step adds the projects file to tell Eclipse where the dependencies are. This step will need to be run for every project you are working on or trying to build. IDE's often integrate Maven in and this same command can be done from with Eclipse or other IDE's. This instruction shows you how to do it from the Maven command line. 

* type `mvn eclipse:eclipse`
