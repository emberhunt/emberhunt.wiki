Sometimes it really helps to see what a scene tree or a dictionary looks like when it is used. It can become very confusing when it is generated at runtime, so here are the examples of the most important/most used scene trees and dictionaries that are generated at runtime:

## `worlds` _([server/scripts/MainServer.gd](https://github.com/emberhunt/emberhunt/blob/master/server/scripts/MainServer.gd))_

```
{
  "SomeWorldName" : {
    "players" : {
      156664108552 : { # <- The key is the player ID given by Godot itself
        "position" : Vector2(17.0, 11.7),
        "nickname" : "SuperSteve",
        "joined" : 51285, # <- milliseconds since the server launch
        "deltas_sum" : 85155, <- seconds
        "stats" : {
          "class" : "Knight",
          "level" : 7,
          "experience" : 152,
          "hp" : 220,
          "mp" : 145,
          "max_hp" : 220,
          "max_mp" : 175,
          "strength" : 5,
          "agility" : 11,
          "magic" : 2,
          "luck" : 4,
          "physical_defense" : 4,
          "magic_defense" : 13
        },
        "inventory" : {
          "0" : {"item_id" : "someSword", "quantity" : ""}, # <- Items that are not stackable, always have a quantity "" (empty string)
          "4" : {"item_id" : "someArmor", "quantity" : ""}
        }
      }
    },
    "bags" : {
      Vector2(0.0,0.0) : {
      	items : {
      	  "0" : {"item_id" : "someSword", "quantity" : ""},
	  "1" : {"item_id" : "health_potion", "quantity" : 3}
      	},
      	"player" : 156664108552 # this is optional, if it's defined, only this player will be able to see/pickup bag
      }
    },
    "enemies" : {},
    "npc" : {}
  }
}
```

## `server/scenes/MainServer.tscn` _SceneTree_

```
MainServer<Node>
  ↳FortressOfTheDark<Node2D>
    ↳Entities<YSort>
      ↳Rock<StaticBody2D>
        ↳Sprite
        ↳CollisionShape2D
      ↳players<YSort>
        ↳156664108552<otherPlayer>
          ↳Sprite
          ↳CollisionShape2D
        ↳986513321565<otherPlayer>
          ↳Sprite
          ↳CollisionShape2D
      ↳projectiles<YSort>
        ↳default_bullet52<default_bullet.tscn>
      ↳npc<YSort>
        ↳<World-unique npc ID>
          ↳Sprite
          ↳Area2d
```

## Client-side _SceneTree_ when playing in a world

```
FortressOfTheDark<Node2D>
  ↳GUI<Control>
    ↳CanvasLayer
      ↳PauseButton<TextureButton>
      ↳debugLabel<Label>
      ↳moveButton<TouchScreenButton>
      ↳shootButton<TouchScreenButton>
      ↳FPS<Label>
  ↳Entities<YSort>
    ↳Rock<StaticBody2D>
      ↳Sprite
      ↳CollisionShape2D
    ↳player<KinematicBody2D>
      ↳Sprite
      ↳CollisionShape2D
      ↳Camera2D
      ↳weapon<Node2D>
        ↳fire_rate<Timer>
    ↳players<YSort>
      ↳156664108552<otherPlayer>
        ↳Sprite
        ↳CollisionShape2D
    ↳projectiles<YSort>
      ↳default_bullet52<default_bullet.tscn>
    ↳bags<YSort>
      ↳ItemDrop
      ↳ItemDrop1
      ↳ItemDrop2
    ↳npc<YSort>
      ↳<World-unique npc ID>
        ↳Sprite
        ↳Area2d
```