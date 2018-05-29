# Release Procedure

This will document the process to create a release point for the MQE libraries, and for MQE as a deployment. 

## 1. Finalize the code:
* Review, and resolve all pull requests.  Make sure they’ve all made it into the dev branches. 
* Merge the dev branch into master for every project that has changes. 
* Make sure all the pom.xml files for projects that changed are using the current release version (yyyy.mm-BETA)

## 2. Create a MQE deployment
* Switch to the DEV branch of the MQE project (this should be the dev branch, and there should be only one)
* You must have the four development projects in the same directory as MQE project. Your directory structure should be something like this, and each project should have the `master` branch checked out (except MQE): 
``` 
/{parent-folder}
          /codebase client
          /hl7-util
          /validator
          /message-hub
          /mqe
```

There is a pom.xml file in the root of mqe project that will build the whole project and create a .war file in message-hub.  
```
/your-git/mqe/pom.xml
```

1. In a terminal window, navigate to `/your-git/mqe/` 
1. Issue the command: mvn clean package
1. This will create a clean deployment at /{parent-folder}/message-hub/target/dqa-message-hub-{version}.war
1. Copy the new dqa-message-hub-{version}.war file to the /your-git/mqe/dqa-message-hub/ directory.
1. Delete the dqa-message-hub.zip (you will make a new one).
1. Compress the dqa-message-hub directory to make a new .zip file. 
1. Commit the new files to the mqe branch.
1. Create a pull request to merge the mqe dev branch into master.

At this point, all of the repositories have the latest code in the `master` branch. 

## 3. Create a release

We utilize the `Release` concept in github to create a copy of the code at a specific commit. This should be done for `MQE`, and any other parts of the project that have changed. 

1. Start with `MQE`.  Go to the "[code](https://github.com/immregistries/mqe)" link, and click "[releases](https://github.com/immregistries/mqe/releases)"
1. Click the button to "[Draft a new release](https://github.com/immregistries/mqe/releases/new)". 
1. Tag version will be the release - `yyyy.mm-BETA`
1. Release title will be the release - `yyyy.mm-BETA`
1. Target will be `master`. 
1. Create a short description of the release by listing the MQE issues resolved in the release. 
1. Attach the compiled code (a .jar file, or .zip file)
1. Check the "pre-release" checkbox. 

## 4. Verify the release

Finish by downloading the MQE release .zip file and running the project to verify that it works as intended!

## 5. Prepare for the next Sprint

Create branches for the next sprint, and update the pom.xml to the new version for the sprint.  Commit directly to the sprint branch. 