# Responsible for eing a service for messaging

***
## Database

I've built a database of the default Users, Added a Messages table, which contains all messages after being stored there and they are all readed, and made a NewMessages table for incoming, unreaded messages, in case its easier to work with... Wanted to use cache, but something went wrong with it, and it was worse

***
## API

| Method | Routes (api/auth/) | Purpose |
| ------ | ------------------ | ------- |
| GET | chats | Check if theres unreaded messages, and alert user |
| GET | users | Get registrated users to chat with |
| GET | name | Gives back your own name which is authenticated |
| POST | messages | Gives back all the messages for the specificated sender-receiver |
| POST | send | Send message to db |

***
## Controller

| Method | Purpose |
| ------ | ------- |
| __Construct | authentication |
| getAuth | Get AuthController object |
| getAuthUserName | Get authenticated users name to work with easier |
| getUsersToChat | Returns a list of users |
| sendMessage | Sending/saving message in database |
| seenCheck | If seen a new message send it to normal table |
| getMessages | Returns all messages for the chat we wanted |
| getUnreadedShow | Returns users who sent us messages we didnt read yet |

***

| Back Home |
| --------- |
| [Home](https://github.com/KDMashy/ChatTestingApp_MASHY/wiki/Home/_edit) |