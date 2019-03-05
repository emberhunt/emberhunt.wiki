# The Server
The server is a big part of this game, and here you will learn how it works.

## Launching

To launch the game as server you must launch the scene `MainServer.tscn` (in `res://server/scenes`) first. That means that you can either just launch the scene from the editor with this button:

![](https://i.imgur.com/qLJmud8.png)

Or you can go to `Project Settings` -> `Application` -> `Run` and edit the `Main Scene`. **But then don't forget to change it back after you're done.**

## Exporting

There's an export preset named `server` which will export the game in server mode, but before exporting you must change the `Main Scene` for it to export the server, not the normal game. **Don't forget to change it back later.**

## Data storing

The data is stored in `user://serverData`. You can read where to findnd `user://` [here](https://docs.godotengine.org/en/3.0/tutorials/io/data_paths.html#user-path-persistent-data).

Each account has it's own folder in `user://serverData/accounts` which is named after it's `UUID`'s SHA256 hash text. Inside it's folder you can find `data.json` which stores the account data.