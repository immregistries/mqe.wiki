AART has the ability to test an IIS to verify if it can detect issues. This functionality can be used to verify if MQE is detecting and sending back details on the issues. These test cases are defined in an external spreadsheet which is then loaded into AART. Here is the spreadsheet:
* [MQE Detection Testing](https://docs.google.com/spreadsheets/d/1vbVm_Btjv7QGtXn4ybC2yLvdJxgnuC4JcsJbv94jfzE/edit?usp=sharing) 
* If you need access to edit, please contact Nathan Bunker. 

## MQE Error Code

This is the MQE defined error code for this specific issue. It is the key that links the data quality check in AART with the expectation defined in this spreadsheet. 

## User Text

What is displayed to the user and the title of the test case in AART. This is the human readable description of the concept. 

## Priority

Indicates how one of three priority levels for testing in AART:
* **10** High - IIS (and thus MQE) must be able to report this issue out
* **20** Medium - IIS (and thus MQE) probably needs to report this issue out
* **30** Low - IIS (and thus MQE) may report this issue out

If they have a priority of 0 then it has not be set. 

## Test Inclusion

Indicates if the test case should be included for testing. 

* **C** Created, it hasn't been officially approved and marked as ready for testing
* **A** Approved, test case is ready to go for testing
* **D** Deleted, test case should no longer be used for testing

## Segment 

The name of the segment where this issue will be found. For example: PID, NK1 or RXA

## Field

The field number where this issue will be found. For example, 1, 2, or 3

## HL7 Error Code

The HL7 error code that should be used in ERR-3, setting nothing here means that any value will be accepted

## IIS Error Code

The application error code that should be used in ERR-5, setting nothing here means that any value will be accepted

## Template

The message that should be used as the starting point for testing. Several messages are available in AART.
* [GM-1.1](https://raw.githubusercontent.com/immregistries/mqe/master/examples-testing/GM-1.1.txt) NIST 2015 - Admin Child
* [GM-1.2](https://raw.githubusercontent.com/immregistries/mqe/master/examples-testing/GM-1.2.txt) NIST 2015 - Admin Adult
* [GM-1.3](https://raw.githubusercontent.com/immregistries/mqe/master/examples-testing/GM-1.3.txt) NIST 2015 - Update Record
* [GM-2.1](https://raw.githubusercontent.com/immregistries/mqe/master/examples-testing/GM-2.1.txt) Submission Assessment - Administered - Fully Populated
* [GM-2.2](https://raw.githubusercontent.com/immregistries/mqe/master/examples-testing/GM-2.2.txt) Submission Assessment - Historical - Fully Populated
* [GM-2.3](https://raw.githubusercontent.com/immregistries/mqe/master/examples-testing/GM-2.3.txt) Submission Assessment - Full History - Fully Populated
* [GM-2.4](https://raw.githubusercontent.com/immregistries/mqe/master/examples-testing/GM-2.4.txt) Submission Assessment - Administered - Only Required Fields
* [GM-2.5](https://raw.githubusercontent.com/immregistries/mqe/master/examples-testing/GM-2.5.txt) Submission Assessment - Administered - Only Required Fields

## Modification

The message then needs to be modified to create the condition that is being tested. The modification should be done using the [NIST Message Modifier (hosted by AIRA)](http://florence.immregistries.org/mm/) 

