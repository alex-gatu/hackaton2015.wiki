# Welcome to the hackaton2015 wiki!'

## Intro

This project was created by the **SAD** team for _**Endava BHD's 2015 Hackathon**_. Team members: Dragos Sorescu, Alexandru Gatu and Serban Constantinescu.

## Project requirements

> Design and implement a configurable enterprise grade mocking system. Add support for REST protocol, taking into account the most common used verbs. 
> _Note_: Extra points will be given if the system is easily extensible to a wider range of protocols such as SOAP, AMQP, JMS, etc. The choice of technology is yours, but again extra points will be awarded if the project can be configured via UI (native or Web).You are allowed to use third party libraries, as long as you do not copy existing code and claim it is written by you. 

## Project details

Project was uploaded on GitHub: https://github.com/alex-gatu/hackaton2015.

Project sources are in the Hackathon folder.

_**Project dependencies:**_ Java 8, Groovy. You need these two installed and properly configured in order to compile the project.

Running the project: running Main will start both the HttpServer and SmtpServer

### Developed features:
1. **AWESOME** Configurable UI that allows you to add the rules used by the server. UI is accessible at **_http://localhost:65190/index.dsp_**
2. New rule definition includes: 
  * protocol (HTTP, AMQP...)
  * label
  * description
  * precondition: that has to be fulfilled by a request in order trigger a response (for example method==GET)
  * computation: the actual result returned (which can be static or dynamic)
  * rendition: actually specifies the content type of the response ("applycation/json", "application/xml")
3. Predefined rules for all the operations supported by REST API mock server
4. REST API operations mocked are: GET, POST, PUT, DELETE, PATCH, LINK
5. Return QR code for GET operation
6. Mock basic authentication
7. Postman collection and configuration files to test each of these operation. These file can be found in root folder: Hacaton-Dragos-environment.json.txt,Hacaton-localhost-environment.json.txt,Postman-Hackaton.json.txt
8. SMTP server mock (to test this you will need a simple smtp email client or to configure a new account in Outlook
