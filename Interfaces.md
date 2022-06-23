# Interfaces I used

***

| Interface | Purpose |
| --------- | ------- |
| I.CreateUser | Contains every attribute (some optional) that is needed for a user |
| I.Message.dto | its for storing Messages the server sent back, and showing the message boxes with the data |

***
## ICreateUser

| Name | Type |
| ---- | ---- |
| name | string |
| email | string (optional) |
| password | string (optional) |
| unreaded | boolean (optional) |

***
## IMessageDto

| Name | Type |
| ---- | ---- |
| id | number |
| sender | string |
| receiver | string |
| message | string |
| sent_date | string |
| edited | number |
| sent | boolean (optional) |
| side | boolean (optional) |

***

| Back home |
| --------- |
| [Home](https://github.com/KDMashy/ChatTestingApp_MASHY/wiki) |