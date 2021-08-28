## Commands
#### /announcebossbar `[Interval] [Color] [Type] [Bossbar]`


#### /selfbossbar `[Interval] [Color] [Type] [Bossbar]`

#### /worldbossbar `[Interval] [Color] [Type] [Bossbar]`

#### /sendbossbar `[Player] [Interval] [Color] [Type] [Bossbar]`

### Arguments:  

#### `[Interval]`
The interval by how many percent per second the progress bar will be reduced.

If the value is 40, progress will be reduced by 40% per second.
The interval should be in the range of 1 to 100.

It is recommended to use values less than 25(25%) for the best experience.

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