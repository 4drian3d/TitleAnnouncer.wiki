To use the commands in Velocity, simply add the prefix `v`. For example: `/vannouncebossbar`

## Commands
#### /announcebossbar `[Time] [Color] [Type] [Bossbar]`
Send a Bossbar to the entire server

#### /selfbossbar `[Time] [Color] [Type] [Bossbar]`
It will send a Bossbar only to the player who executed the command.

#### /worldbossbar `[Time] [Color] [Type] [Bossbar]`
**Only on Paper**

It will send a Bossbar to players who are in the same world as the player who used the command.

#### /sendbossbar `[Player] [Time] [Color] [Type] [Bossbar]`
It will send a Bossbar to a specific player

#### /serverbossbar `[Server] [Time] [Color] [Type] [Bossbar]`
**Only on Velocity**

It will send a bossbar to each player on the server you specify.

### Arguments:  

#### `[Time]`
The time that the bossbar ad will be displayed

For example, if you set 20, the bossbar will be emptied until it is empty in 20 seconds.

#### `[Color]`
The BossBar color

In this field you can define the color of the BossBar to be sent.

It must be one of these colors: `RED`, `BLUE`, `GREEN`, `PINK`, `PURPLE`, `WHITE` or `YELLOW`

#### `[Type]`
The BossBar style

Here you can define in which partition style your Bossbar will be or if you just want a simple Bossbar.

You have the option to choose between: NOTCHED_6 `6`, NOTCHED_10 `10`, NOTCHED_12 `12`, NOTCHED_20 `20`, PROGRESS `full`.

#### `[Player]`
The player who will receive the Bossbar

In the /sendbossbar command you have the ability to specify a player to send the Bossbar to

#### `[Bossbar]`
The message to send.

Here you can define the superior Bossbar message.

If your server is compatible with older client versions, I would not recommend you to put so many characters.

#### `[Server]`
The server to which the bossbar will be sent

You must enter a valid server that will appear when autocompleting the command.