# DiscoHook
Starting off with DiscoHook

Install the API on your CC computer
```bash
wget https://raw.githubusercontent.com/banana-boye/DiscoHook/refs/heads/main/DiscoHook.lua DiscoHook
```

Add Discohook to your code
```lua
local DiscoHook = require("DiscoHook")
```

Now you can create a webhook and have fun from there
```lua
local webhook = Hooker.create("https://discord.com/api/webhooks/1316102809002836059/B_2l6RncV-J8dUwXGSHl7r2v0f0o1K5sXi8ckZO45cK8pczq6_vaL7ELbn8gn3RJLEvE")

local message = webhook:sendMessage("Hello everybody!")

print(webhook:getMessage(message and message or 0).content) --> "Hello everybody!"

webhook:editMessage(message, "Goodbye!")
```

All functions use LuaDoc and cc.expect for ease of use with camelCase (first word starts uncapitalized, rest starts capitalized)

### `.create(webhookUrl)`
Creates and returns a webhook class with given url

**Parameters**
1. `url`: The webhook url, can be found in your integrations tab for the channel you want to webhook to

**Returns**
1. Webhook pseudo-class

## The webhook pseudo-class
From here all functions for sending messages, editing and more shall be from this class

**Attributes**
`url`: The webhook url
`lastMessage`: The ID of the last message sent
`messages`: A table of message IDs, oldest first, newest last

**Creation**
```lua
local DiscoHook = require("DiscoHook")
local webhook = Discohook.create("webhook url here")
```
From now on in this wiki, all code shall not include this part but will be assumed to exist

### `.sendMessage`
Sends a message and automatically updates the lastMessage attribute and messages table

**Parameters**
1. `self`: The webhook class
2. `messageContent`: String with the message content, can be nil if embed content is not nil
3. `embedContent`: Table with all attributes of an embed, can be nil if message content is not nil

**Returns**
1. The sent message ID as an integer

**Usage**
Send message with content only
```lua
local message = webhook:sendMessage("Hello world")
print(message) --> a message ID (integer)
```
Send message with embed only, see [supported embed attributes](https://github.com/banana-boye/DiscoHook/wiki#supported-embed-attributes) for help
```lua
local message = webhook:sendMessage(nil, {title = "My embed", description = "A description"})
print(message) --> a message ID (integer)
```
Send a message with both
```lua
local message = webhook:sendMessage("My embed", {title = "Is really cool"})
```

### `.deleteMessage`
Deletes message, auto removes message from table and updates lastmessage

**Parameters**
1. `self`: The webhook class
2. `messageId`: The ID of the message you want to delete

**Returns**
1. true or error

**Usage**
```lua
local success = webhook:deleteMessage(messageId)
print(success) --> true or an error message
```

### `.deleteMessage`
Deletes message, auto removes message from table and updates lastmessage

**Parameters**
1. `self`: The webhook class
2. `messageId`: The ID of the message you want to delete

**Returns**
1. true or error

**Usage**
```lua
local success = webhook:deleteMessage(messageId)
print(success) --> true or an error message
```

### `.editMessage`
Edits message, defaults to last message

**Parameters**
1. `self`: The webhook class
2. `messageId`: The ID of the message you want to edit
3. `messageContent`: String with the message content, can be nil if embed content is not nil
4. `embedContent`: Table with all attributes of an embed, can be nil if message content is not nil

**Returns**
1. True or an error message

**Usage**
Inherits from `.sendMessage`, same usage, leaving either messageContent or embedContent as nil removes it from the message, workarounds for keeping content would be to simply use the same string as the sent (either with getMessage or by saving the original) and for embed the same

### `.getMessage`
Returns the nessage data, see [discord message documentation](https://discord.com/developers/docs/resources/message#message-object), defaults to last message

**Parameters**
1. `self`: The webhook class
2. `messageId`: The ID of the message you want to get

**Returns**
1. The sent message info as a table

**Usage**
Get message data from Id see [the discord docs](https://discord.com/developers/docs/resources/message#message-object-message-structure) on more info of what is gives
```lua
print(webhook:getMessage(messageId)) --> A table with all info from the message.
```

### Supported embed attributes:
See [Discord's documentation on embed objects](https://discord.com/developers/docs/resources/message#message-object-message-structure) for more info
* `title`: string
* `description`: string
* `url`: string
* `color`: int
* `image`: string
* `thumbnail`: string
* `username`: string
* `avatar_url`: string