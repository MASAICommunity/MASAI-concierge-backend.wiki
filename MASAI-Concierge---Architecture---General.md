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




