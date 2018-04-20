# 2018.4 Beta - 2018.04.20
### Codebase XML file should be easy to update (Issue #39)
The codebase XML file has been moved to exist outside the program WAR file so that it can be updated without having to upgrade the core software. 

### Improve HL7 error location support (Issue #13)
Fixed issue with not reporting the exact location of an issue. 

### Add SmartyStreets/Address cleansing to validation (Issue #32)
SmartyStreets support has now been integrated. Users must enable this support. See instructions on wiki. 

### Time of message not displaying in report (Issue #57)
Time the message was sent was not captured or displayed. This has been fixed. 

### Provider/PIN not pulled from message (Issue #56)
Provider/PIN is now pulled from MSH-4 in the message. 

### Add Completeness for vaccine type to report (Issue #9)
Initial work has been done to give information about the completeness of administered vaccines received. More work is expected in this area. The community needs to review what is there and give feedback. 

# 2.50 Beta - 2018.03.19
### Reporting affirmatives (Issue #40)
Report what issues were evaluated evaluated on a particular record. Code will facilitate NIST/Data At Rest project for calculating percentages of issues related to the whole sample of patient records.
### Codes Received Report Section (Issue #8)
The codes received section of the report now displays all codes (CVX, MVX, etc.) for a given day.  The report is grouped by field names from which the codes are derived and also display a total count for readability.
### Identifying element issue was found on (Issue #41)
The MQE will now identify exactly where an issue was found. Before this the MQE would indicate where it would be found generally, for example it might say that NDC was in RXA-5. But now the MQE will be able to indicate that it found the NDC in RXA[3]-5.4. In this way it will be possible to determine exactly where the value was found (or not found if empty.)

***

# 2.50 Beta
Summary: This release contains functionality required for demonstration at the inaugural MQE Project Team meeting. Basic functionality includes MQE branding, navigation, basic reports, and placeholder templates for vaccine reporting and error reporting. Issues addressed for this release are described below.
### Change display references from DQA to MQE (Issue #3)
Original code base and project was called DQA. Rebranding to MQE was necessary to mitigate confusion about the tool. UI references to DQA were changed to MQE. Internal references were not modified.
### Incorporate navigation (Issue #1)
Users should be able to use a menu to navigate to appropriate display screens instead of having to rely on known URLs. A navigation menu was included that allows users to get from the Dashboard view to the File Import and Demo views. 
### Ability to download ACK (Issue #4)
ACKs were being generated after processing, but users were unable to access those. Users are now able to click a button to download ACKS for recently processed files. These are not stored beyond the current running session.
### Address file import display (Issue #1)
This fix allows users to see that status of the file they are currently importing. This feature exist during the current session only.

***

# Pre-release Functionality
[Nathan/Josh]: Need to describe the state of the tool/code prior to the first package being available for download. This is an AIRA request -- a sort of "state of the tool" prior to JDI involvement.
