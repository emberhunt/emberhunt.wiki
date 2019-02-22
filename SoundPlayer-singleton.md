This singleton has a function `play()` which takes a sound asset as an argument, and then plays it. Returns the sound player node's name or `false` if the sound is set `OFF` in the settings. There's also an optional argument `volume`, which will increase/decrease sound's volume in decibels.

You can play multiple sounds at the same time and the sounds don't stop playing when switching scenes.

Usage example:

```gdscript
SoundPlayer.play(preload("res://path/to/sound.wav"))
```