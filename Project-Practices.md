# Sprint Setup
At the beginning of each sprint, a new section will be added to the top of the release notes page. It will contain: 
1. Version Number (which is also the sprint branch name)
2. Release Notes (add release notes as issues are completed)

(TODO: There's more that could be described here)

# Sprint output
The goal of a sprint will be to publish meaningful improvements to the [core MQE project](https://github.com/immregistries/mqe). At the end of each sprint, a new build of the MQE project will be created, and pushed out to the MQE github repository. Each sprint version will have a branch named after the sprint in the format yyyy.mm.v. It will be merged into the master branch so the the master is the most recent version.  Previous versions can be accessed through the branches. 

The work involves five core modules.  The modules are: 
* [dqa-hl7-util](https://github.com/immregistries/dqa-hl7-util)
* [dqa-message-hub](https://github.com/immregistries/dqa-message-hub)
* [dqa-nist-validator-connector](https://github.com/immregistries/dqa-nist-validator-connector)
* [dqa-validator](https://github.com/immregistries/dqa-validator)
* [dqa-codebase-client](https://github.com/immregistries/dqa-codebase-client)
 
# Git practices
1. Each sprint will have its own branch, named for the corresponding release version. This will be marked as default branch for the repository. The sprint versions will be named with this pattern: yyyy.mm.v (year, month, version).  For example: 2018.03.1
2. All work done during a sprint will be done as branch from the sprint branch.
3. For each issue, the dev working on it will create a branch in this format: name/mqe-##  where "name" is the name of the developer. 
4. When the dev work is complete, and the code has been reviewed, a pull request will be created by that developer to indicate they're ready for the code to be merged into the sprint branch. 
5. At the end of a sprint, the sprint branch will be merged into master, and will represent a release of the code.

# Roles
1. MQE Project Team: determine priorities for development
2. Scrum Master: Schedule sprint cycle and daily scrums. Assign issue(s) to developers during sprint. Ensure that issues are assigned to the appropriate Milestone (named Sprint - MMM DD-DD, YYYY) and Project (e.g., Initial Public Release v2.5)
3. Lead Developer: Confirm that the master branch is protected and that a new default development branch has been created. Create new Development Branch post Sprint and merge all new code to the Master Brach post Sprint. 
4. Developer: Create a new branch from the current default branch named for each issue the branch will address(see above naming convention)
5. Code Reviewer: After the primary developer denotes that their code is ready for merging a secondary review of the code must be performed by a developer that works for a different entity than the primary developer. 

# Scheduling and Engagement
A 2-week sprint cycle will typically begin on a Monday and conclude Friday of the following week. A pre-sprint meeting may be scheduled the Friday prior to the cycle onset and work may begin any time following that meeting.
The Wednesday prior to the conclusion of the sprint is the deadline for code development. Secondary code review must happen prior to the final scrum on Friday. 

Developers are expected to attend daily scrums to provide status updates to the Team, solicit help when needed, and discuss any potential blockers to getting the issue resolved within the Sprint window. 

# Testing and Code Review
Developers are expected to test their code to ensure it is bug free. When a developer is confident that they have resolved an issue, they push their branch to the project for code review. 

If the secondary reviewer finds the code acceptable without modification, the reviewer comments as such and submits a pull request. If adjustments to the code are made or the secondary reviewer does not feel the code is sufficient to address the issue, the reviewer should comment and notify the developer. This cycle should repeat until the code is deemed sufficient.

The code reviewer should use the following check list:
1. Does the code address the issue
2. Is the code formatted according to the common formatting conventions?
3. Will the code compile without errors or warnings?

Prior to the final scrum/post-Sprint meeting, developers must have all approved code submitted to the Development branch. During the final scrum/post-Spring meeting the composite branch will be merged with the master branch. 

# Database Access
If you want to quickly access your local database during development you can connect using the built-in H2 browser. [http://localhost:8756/h2](http://localhost:8756/h2) 

You will need to login with these credentials:
* URL: jdbc:h2:./dqa_message_hub_db
* Username: sa
* Password: 