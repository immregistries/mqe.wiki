# Sprint Setup
At the beginning of each sprint, a new wiki page will be entered with details about the sprint. This will include: 
1. Sprint branch name
2. Participating Devs 
3. Dates of the sprint
4. Scrum time
5. Scrum conf info. 
6. MQE issues chosen for the sprint. 


# Sprint output
The goal of a sprint will be to publish meaningful improvements to the [core MQE project](https://github.com/immregistries/mqe). At the end of each sprint, a new build of the MQE project will be created, and pushed out to the MQE github repository. Each sprint version will have a branch named after the sprint in the format yyyy.mm.v. It will be merged into the master branch so the the master is the most recent version.  Previous versions can be accessed through the branches. 

The work involves five core modules.  The modules are: 
* [dqa-hl7-util](https://github.com/immregistries/dqa-hl7-util)
* [dqa-message-hub](https://github.com/immregistries/dqa-message-hub)
* [dqa-nist-validator-connector](https://github.com/immregistries/dqa-nist-validator-connector)
* [dqa-validator](https://github.com/immregistries/dqa-validator)
* [dqa-codebase-client](https://github.com/immregistries/dqa-codebase-client)

# Optional: Sprint Retrospective
At the end of a sprint, there will be a meeting to reflect on the process, give shout outs for the things that went well, and identify any ways we could improve it.  

# Git practices
1. Each sprint will have its own branch.  To begin with, these will be named for a release version. This will be marked as default branch for the repository. The sprint versions will be named with this pattern: yyyy.mm.v (year, month, version).  For example: 2018.03.1
2. All work done during a sprint will be done as branch from the sprint branch.
3. For each issue, the dev working on it will create a branch in this format: name/mqe-##  where "name" is the name of the developer. 
4. When the dev work is complete, and the code has been reviewed, a pull request will be created by that developer to indicate they're ready for the code to be merged into the sprint branch. 
5. At the end of a sprint, the sprint branch will be merged into master, and will represent a release of the code. 
