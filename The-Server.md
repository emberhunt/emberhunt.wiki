The server is a big part of this game, and here you will learn how it works.

# The server and data storing

## Launching

To launch the game as server you must launch the scene `MainServer.tscn` (in `res://server/scenes`) first. That means that you can either just launch the scene from the editor with this button:

![](https://i.imgur.com/qLJmud8.png)

Or you can export the game with the `server` export template, and then launch it.

## Exporting

There's an export preset named `server` which will export the game in server mode. **You don't need to change the main scene before exporting anymore.**

## Enabling commands

_Note that this only works on linux._

To be able to execute commands from the server, you must copy the `launch` and `sendCommands` files from `exporting/` to the same directory as your exported server. Then launch the server by executing `launch`.

## Server-side data storing

The data is stored in `user://serverData`. You can read where to find `user://` [here](https://docs.godotengine.org/en/3.0/tutorials/io/data_paths.html#user-path-persistent-data).

Each account has it's own folder in `user://serverData/accounts` which is named after it's `UUID`'s SHA256 hash text. Inside it's folder you can find `data.json` which stores the account data.

## Client-side data storing

The client stores the personal settings (volume, quality, etc.) and it's `UUID`. The data can be found in `user://emberhunt.save`. Again, you can read where to find `user://` [here](https://docs.godotengine.org/en/3.0/tutorials/io/data_paths.html#user-path-persistent-data).

If you want to register a new UUID or login with another, set the `uuid` to `false` and then launch the game, it should ask you for a new nickname or an uuid.

# Networking

Here I will try to explain how the networking works

## Scripts

The code for server is in `res://server/scripts/mainServer.gd`, for client - `res://scripts/Networking.gd`.
Both scripts should contain all `remote` functions, even when they're not gonna be called on that side. In that case just `pass` it.

Example:
_Lets say that the server has a function `remote func kick_player(player_id)`, which will kick the player with the specified id. For this to work, the client side script should also have a function `remote func kick_player(player_id)`, but because it will be never called we can just pass it and make it look like this:_

```gdscript
remote func kick_player(player_id):
    pass
```
<br />
<br />

For the sake of cleanliness, please define empty functions like this at the bottom of the networking scripts, below this comment:

```gdscript
# # # # # # # # # # # # # #
# OTHER REMOTE FUNCTIONS  #
# # # # # # # # # # # # # #
```


## How it all works

So, first of all, when the game is launched, the singleton `Networking.tscn` will be loaded.

It will check which scene was loaded (either `MainMenu.tscn` (for client), or `MainServer.tscn` (for server))

If it's `MainMenu`, the script will attach `scripts/Networking.gd` to the singleton, and `server/scripts/MainServer.gd` otherwise.<br />This is where the networking begins.

### First step: register

Upon connecting to the server, the client will first check it's savefile if it has `UUID` saved. If the `Global.UUID` is set to `false`, it means that it's probably a fresh install and the player should create a new account or specify the `UUID` of their account. 

If the `Global.UUID` is set to `false`, the script will instance the scene `res://scenes/RequestForNickname.tscn`, which will ask player for a nickname or an `UUID`.

If user types a nickname, the client will send that to the server and ask to register it.<br />
The Server will check if the nickname is free. If it is, a new account will be registered with a random generated `UUID`, and the `UUID` will be sent back to the client. If the nickname turns out to be taken already, the server will send `false` back.

If user types an `UUID`, it will be sent to server and it will check if any account with that `UUID` exists, if so, it will return `true`, and the client will store that `UUID` in the savefile.

From now on, almost all RPCs will have the user's UUID as the first argument, to make sure that the sender has rights to that account.

### Second step: request character data (client)

The client will then send a RPC `send_character_data` to the server, and the server will then return the contents of `user://serverData/<hashed uuid>/data.json`. This data includes:
* Account's nickname,
* Account's characters list with their stats and inventories.

Upon receiving this information, the client will then store it in `Global.gd` (`Global.charactersData` and `Global.nickname`). Now you can access that information from anywhere in the game, any time.

### Third step: joining a world

Once the user chooses a character, `Global.charID` will be defined with the selected chars ID. Now you can access the chosen character's data like this:

```gdscript
Global.charactersData[Global.charID]
```

The client will also send a request to join the lobby world `FortressOfTheDark` to the server via RPC `join_world`.

The server, upon receiving this request, will then add the player data to the dictionary `worlds`.

### The dictionary `worlds`

There's a variable `worlds` in `MainServer.gd`.

This is where all the data about current worlds and players playing is stored.

Example:

```json
{
  "SomeWorldName" : {
    "players" : {
      "156664108552" : {
        "position" : [17.0,11.7],
        "nickname" : "SuperSteve",
        "lastUpdate" : 51285,
        "stats" : {
          "class" : "Knight",
          "level" : 7,
          "experience" : 152,
          "max_hp" : 220,
          "max_mp" : 175,
          "strength" : 5,
          "agility" : 11,
          "magic" : 2,
          "luck" : 4,
          "physical_defense" : 4,
          "magic_defense" : 13
        },
        "inventorySlots" : 20,
        "inventory" : {
          "0" : {"item_id" : "someSword", "quantity" : 1},
          "4" : {"item_id" : "someArmor", "quantity" : 1}
        }
      }
    },
    "items" : {
      "0" : {
        "position" : [0.0,0.0],
        "item_id" : "someSword",
        "quantity" : 1
      },
      "1" : {
        "position" : [4.0,7.1],
        "item_id" : "someStaff",
        "quantity" : 7
      }
    },
    "enemies" : []
  }
}
```

As you can see each player's key is it's unique networking id, which is provided by Godot.

`lastUpdate` is the amount of time (milliseconds) which has passed from the server initialization to the last time the server received any news from that player.


### Fourth step: syncing

Now that you know about the `worlds` dictionary we can go on to the fourth step: _**syncing between players and server**_.

--------------------

#### Client-side

The client sends the player's motion to the server every frame.

When the server received player's motion, it does these checks:
* Check if the player didn't move through walls. If they did, the server will ignore the RPC
* Check if the player didn't move faster than their character speed allows. We take the time difference between this and the last RPC from that player and multiply it by the maximum speed that character can run in. If the traveled distance is bigger that that, the server will ignore the RPC.
* Check if the player didn't try to teleport (maximum distance traveled per rpc is 50 pixels)

If all checks are passed, the server will update the `worlds` dictionary with the new position.

-----------------------

#### Server-side

The server will send each player in a each world the data about that world from dictionary `worlds` every frame.

The clients will then overwrite all local positions and stuff with the data from the server.
***
