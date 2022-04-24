# About Features
All of the features in here will be divided into 2 categories: **Command** and **Event**. Command category is intended for all of the command that can be used by users. Event category is intended for all of the thing that happened when a certain event is triggered (can be by command or by Discord event).

## Commands
### System
#### AFK
```js
description: "Set your status as AFK to give your mentioner a description why you are AFK.",
options: {
  subCommands: [
    {name: "set", description: "Set your AFK status.", required:[status: String]},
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
    {name: "start", description: "Start a giveaway.", required:[duration: String, winner: Integer, prize: String], optional: [channel: TextChannel]},
    {name: "actions", description: "Options for giveaway.", required:[options: Choices, message-id: String]}
  ]
}
```
Additional note: Make sure to input the correct format for `duration`. For example 1d for 1 day, 1m for 1 minute.
