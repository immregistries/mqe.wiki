Access to [SmartyStreets](https://smartystreets.com/) is available to all AIRA member IIS programs and connection to SmartyStreets is now supported by MQE.
 
# SmartyStreets Service offered by AIRA

This service is a data quality intervention. It comes at no cost, though it may require internal resources for integration. IIS can choose from several ways of connecting to the service, including manual batch processing, automated batch processing, an HL7 real-time solution, and/or a user interface API. If you do not participate in the program, here’s how to enroll:
 
* Read the Implementation Guidance and create a plan for how your organization will use and integrate the service.
* Review, sign, and return to AIRA a simple Partner Agreement per the organization’s policies.
* Receive tokens to access SmartyStreets.
 
# Enable SmartyStreets Service in MQE

To setup SmartyStreets service in the MQE tool you will need:
*Latest version of the MQE tool installed on your local system
*Have the SmartyStreets access tokens assigned to your IIS

Once you have the tokens, find the `validation.properties` file that is located in the local MQE installation folder and open in your favorite text editor and enter in the access tokens and ensure that you set enable service to true. 

Here is an example `validation.properties` file:
`
  #If you don't have access to your IIS's authid and token you can still try out this feature by
  # signing up for a free account at smarty streets, and getting your own authid/token.
  # using a free smartystreets account, you can do up to 200 lookups per month!
  # https://smartystreets.com/
  smartystreets.authId=x
  smartystreets.authToken=x
  addresscleanser.enabled=false
`

Once saved, stop and then restart the MQE tool for service to be enabled.