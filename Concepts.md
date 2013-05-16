### AppWarp Introduction

AppWarp is a cloud container for your realtime multiplayer games and applications. It sandboxes applications based on their API keys. AppWarp client-side SDKs expose the powerful constructs for the application's users to interact in virtual rooms and lobbies. It provides APIs to perform operations such as joining a room, subscribing for notifications, sending chat messages and generic byte arrays to exchange game specific data. All this allows you to easily build real-time multiplayer applications such as card games, board games, first person shooter games etc.

### Using App42 cloud together with AppWarp

This is optional. While AppWarp provides constructs required for realtime gameplay, it does not provide support for other things such as persistent user management, leader boards, reward management, No SQL storage, push notifications etc. which are required to build a complete game. These are provided through our cloud API product (App42) which is a REST based backend as a service. It is recommended to use App42 cloud in conjunction with AppWarp as it provides all these important backend operations through its SDK and also you can use the same API Key/Secret Key pair and use the common developer dashboard (AppHQ) for managing your application.

### Connecting with the server

This is a prerequisite to your game play. It establishes an authenticated session with your game's container on the AppWarp cloud service. There are two things to understand here. The client requesting the connection with your games cloud container is authenticated using the API Key and Secret Key that is given when the SDK is initialized. If the API key and Secret key pair given in initialize is incorrect, it will lead to an authentication error. The other thing to note is the userid passed as a parameter when connecting to your cloud container is always unique amongst the clients that are concurrently connected to your container as its used to identify players in rooms and lobbies. If two clients try to connect with the same userid, then the last one will win and the earlier one is disconnected. It is up to the developer to ensure uniqueness of userids when connecting. For example - you can use the player's facebook id to guarantee this or use the App42 user service. 


### Rooms

This is where all the game play happens. AppWarp SDK provides APIs to join/leave, subscribe/unsubscribe, edit room properties etc. A user can at a time be present only in one room. So if a user joins a room and then requests to join another room - it will be removed from the former. The number of users in a room and other meta information about a room can be retrieved using the getLiveRoomInfo api. A room has three required static properties that are required at the time of its creation.
The maxUsers property of a room determines how many users a room can accomodate concurrently. If a room is full, and a user tries to join it, the room join request will fail. 
The room name property can be used by developers to give a user friendly display name associated with the room. 
The owner property of a room can be used by developers to manage access to a room based on the locally connected user. For example only if the current user is the same as the owner of a room - allow it to delete the room. The implementation and usage of this room owner property is up to the developer.
There are two kinds of rooms in appwarp cloud (differ in their lifetime) 
1. Static room
These are the rooms that the developer can create from inside [AppHQ](http://apphq.shephertz.com) console (developer dashboard). Such rooms will **never get automatically destroyed** unless the developer deletes them through the console. These are particularly useful when you have a fixed number of rooms in your game.
2. Dynamic room
These are the rooms that are created by invoking the create room client SDK api. Such rooms **will automatically get destroyed** when the last joined user in such a room will leave. Or if a room is created and no one joins it for 60 seconds.
