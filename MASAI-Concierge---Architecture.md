# 1.	General
## 1.1 Objective

The aim of the EU framework project MASAI is the implementation of a digital travel guide for European citizens. The current implementation focuses on the provision of a concierge service via
1.	Apps for Android and iOS
2.	SMS and
3.	Webchat
## 1.2 Overview
Three key applications are being used here:

### 1.2.1 RocketChat: 

As a central application for the realization of the dialogue guidance via chat, SMS and data turntable for the mobile applications. 
The application is based on the open source application RocketChat.

### 1.2.2 Travelfolder: 

The newly developed application Travelfolder is a NodeJS application for managing customer preferences and storing travel information, e.g. flight data, hotel reservations etc.
### 1.2.3 Mobile Apps: 

Personalized mobile app to communicate via chat with RocketChat and to exchange customer preferences (travel folder).

Requirements: 

Android 	starting with version   5

iOS:		starting with version 10


In addition to these three key applications, there are several additional applications and services that are crucial to the overall system. The following figure schematically shows the relationships between the key and additional applications.



****The following illustration schematically shows the relationships between the key and additional applications****.

![](https://github.com/MASAICommunity/MASAI-concierge-iOS-app/blob/master/Architecture/Architecture_Abb_1.png)

In the illustration, the key applications are marked in blue and the additional applications or services orange.
### 1.2.4 Additional services
These additional services and applications fulfill core and basic tasks of the overall system and are essential components of the application.

a)	**MongoDB:** highly scalable NoSQL database for RocketChat.
All customer communication (chats, attachments, files, etc.) is stored within MongoDB.

b)	**Amazon AWS services**
1.	**DynamoDB**: DynamoDB is a NoSQL database, provided by Amazon, and promises almost endless scaling. DynamoDB is used by Travelfolder as a database for storing customer preferences and bookings.
2.	**Lambda und API**: The server less technologies of Amazon AWS form the basis for the backend of the Travelfolder application.
3.	**SES**: The email recipient of Amazon serves as an email inbox for communication via email, especially for processing incoming invoices.


c)	**Auth0**: Auth0's third party authentication solution is used by Travelfolder and mobile applications for user authentication.

d)	**Traxo**: Third party provider Traxo allows automatic mail-based processing of sub-structured invoices in the form of images, text and PDFs

e)	**Watson**: The AI-based chat bot solution created by IBM has been integrated into RocketChat to provide automatic response templates.

f)	**Google Maps API**: The Google Inc. Maps API offers the possibility to query hotel information via HTTP Rest and thus show the client a large selection of hotels in his area.

# 2. RocketChat
The key application RocketChat is a chat solution, made available as open source software - currently in version 0.64.0. Core features of RocketChat are

-	**Direct Messaging**: Chat between registered users
-	**Channels**: Chat communication between a group of registered users on freely selectable topics.
-	**Live-Chats**: Chat with authenticated or guest users to handle support or sales inquiries.
-	**Integrative Chats**
        -	**Webchats**: Embedded customer request dialogues

        -	**Facebook**: Direct communication with customers who make inquiries via Facebook.

Besides the key functions RocketChat allows the extension of the RocketChat application via a package system. This mechanism was used in the MASAI project to implement the necessary extensions.

Specifically, this comprises 3 expansion modules.

a.	**Travelfolder**: This package enables 
a.	 the communication with the Travelfolder application via HTTP calls, 
b.	 implements SSO with Travelfolder, 
c.	 processes access requests to lambda using the rest of the API,
d.	 processes Watson response suggestions,
e.	 allows the merging of customer requests,
f.	 provides processing histories

b.	**SMS Communication**: The SMS communication package extends RocketChat by the possibility of communication via SMS.  The agent (backend) can also send initial SMS. The SMS provider can be adapted if necessary. At the moment, the SMS provider massenversand.de is activated.

c.	**Locations**: Via locations, customers can  
a.	be sent POIs near their locations
b.	and be offered hotels.

The following illustration shows the communication paths and the connected systems through the 3 additional packages. 
![](https://github.com/MASAICommunity/MASAI-concierge-iOS-app/blob/master/Architecture/Architecture_Abb_2.png)

The SMS communication package supports SMS gateways. 
A separate SMS gateway was used in the Pan-European project. 
With this gateway, communication takes place via e-mail using the recipient numbers as part of the recipient address.





