# NIST HL7v2 Web Service Integration

The National Institute of Standards and Technology (NIST) supports a HL7 v2 verification tool that can be integrated and used by the MQE tool. More details on this service can be found here: [https://hl7v2.ws.nist.gov/hl7v2ws/](https://hl7v2.ws.nist.gov/hl7v2ws/)

NIST has provided the MQE project with a local installation that may be installed and integrated with MQE. Here are the basic installation instructions:
* Install Apache Tomcat
* Download [hl7v2ws.war](https://github.com/immregistries/mqe/raw/master/hl7v2ws.war)
* Copy to [Tomcat]/webapps folder
* Start Tomcat (if not already running)

The URL for this service should be: [http://localhost:8080/hl7v2ws//services/soap/MessageValidationV2](http://localhost:8080/hl7v2ws//services/soap/MessageValidationV2)  However this may vary depending on what port you deployed Tomcat on (the default is 8080) or if you installed it on a different system from the one where MQE is installed. 
