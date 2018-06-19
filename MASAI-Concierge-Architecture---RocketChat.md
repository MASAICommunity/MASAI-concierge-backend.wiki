### # 2. RocketChat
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

