# About Features
All of the features in here will be divided into 2 categories: **Command** and **Event**. Command category is intended for all of the command that can be used by users. Event category is intended for all of the thing that happened when a certain event is triggered (can be by command or by Discord event).

## Commands
There are some types that needs your input manually such as `String`, `Integer`, `Emoji` and `Number` (or float in some programming language). There are also some types that will be provided automatically by the bot so you don't have to input it completely manual such as `Choices`, `TextChannel`, `VoiceChannel`, `User` and `Role`.

Each of these commands will have either `subCommands` or `parameter` but not both of them or could be none of them. Each of the `subCommands` will have `name` and `description`. The `subCommand` also have (but could be none of them) `required` parameters that are mandatory to be filled, `optional` parameters that are optional to be filled.

***

### System
The directory of all of the commands that work as a system.

#### AFK
```js
description: "Set your status as AFK to give your mentioner a description why you are AFK.",
options: {
  subCommands: [
    {name: "set", description: "Set your AFK status.", required: [status: String]},
    {name: "return", description: "Return from being AFK."}
  ]
}
```

#### Giveaway
```js
description: "A complete giveaway system.",
permission: ADMINISTRATOR,
options: {
  subCommands: [
    {name: "start", description: "Start a giveaway.", required: [duration: String, winner: Integer, prize: String], optional: [channel: TextChannel]},
    {name: "actions", description: "Options for giveaway.", required: [options: Choices, message-id: String]}
  ]
}
```
Additional note: Make sure to input the correct format for `duration`. For example 1d for 1 day, 1m for 1 minute.

#### Nickname
```js
description: "Set your friend's username to whatever nickname you want.",
options: {
  subCommands: [
    {name: "set", description: "Set your friends nickname.", required: [user: User, name: String]},
    {name: "view", description: "View the nicknames from a user.", required: [user: User]}
  ]
}
```

#### Request
Feature will be changed to `Vote`. Docs TBA.

#### Suggest
Feature will be renamed to `Request`. Docs TBA.

***

### Setup
The commands that work as a setup. Each of the command will be in a different directory.

#### Logger
```js
description: "Setup your logging message (only available for detecting edited or deleted message).",
permission: ADMINISTRATOR,
options: {
  parameter: [
    {name: "channel", description: "Select the logging creation channel.", required: true, type: TextChannel},
  ]
}
```

#### Reaction Role
```js
description: "Setup a reaction role for your server.",
permission: MANAGE_ROLES,
options: {
  subCommands: [
    {name: "setup", description: "Describe the title of the reaction role.", required: [title: String]},
    {name: "add", description: "Add role to one of the reaction role system.", required: [message-id: String, roles: Role, emoji: Emoji]}
  ]
}
```

#### Welcome
```js
description: "Setup your welcoming party to a new member.",
permission: ADMINISTRATOR,
options: {
  parameter: [
    {name: "channel", description: "Select the welcoming message creation channel.", required: true, type: TextChannel},
  ]
}
```

#### Ticket
Feature is on enhancement. Docs TBA.


***

### Utilities
The directory of all of the commands that work as a utilites.

#### Help
```js
description: "Want to contribute for this bot? Or you want to know about this bot? Check this out.",
```

#### Server Info
```js
description: "Information of the server.",
```

#### Status
```js
description: "Displays the status of the client and database.",
```

***
## Events
All of the events that happened when a command or a message is sent to the bot. Docs TBA.