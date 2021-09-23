TitleAnnouncer provides you with placeholders that you can use in your announcements.

## PlaceholderAPI
The plugin supports all the placeholders offered by [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders) 

## Built in
These placeholders are provided by TitleAnnouncer for you to use, they have better performance than PlaceholderAPI's when using direct APIs

### Available to all (Console, Player and all)
These placeholders will be displayed regardless of who is running it, whether it is the console or a player.

#### Online Players `<online>` 
It will show you the number of players connected to the server.
**Beta**
#### Tick per second `<tps>` 
It will show you the number of ticks per second that the server has at the moment.

#### Milliseconds per tick `<mspt>` 
It will show you the duration of each tick. It is a more accurate and secure measure to show the performance of your server.

### Player placeholder
These placeholders will be displayed in case a player executes it. They will show data of the same player.

#### Player Name `<name>` `<player>`
It will display the player's name.

#### Player Ping `<ping>`
It will show the connection with the server (ping) that the player has.

#### Player World `<world>`
Display the name of the world in which the player is located.

## Placeholders of another player
These placeholders will be displayed in the /sendtitle and /sendactionbar commands, and will take the values of the player to whom the message will be sent.

#### Other Player Name `<othername>`
It will show its current name to the player who will receive the message.

#### Other Player World `<otherworld>`
It will show the world where the player receiving the message is located.

#### Other Player Ping `<otherping>`
It will show the current connection with the one that presents (ping) to the player who will receive the message.