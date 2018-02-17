## AudioPlayer(path_to_file, async=True)
[[source]](https://github.com/RafayelGardishyan/CLGE/blob/master/clge/audio_player.py#L7)

The audio player is used to play sounds in your game

### Init

[RJCB: remove, assume user can do that]

```python
from clge import AudioPlayer

ap = AudioPlayer("myfile.wav", True)
```

### Functions

[RJCB: move to Doxygen, for easier maintance]

* play(): Plays the sound

### Example

[RJCB: keep, this is great]


This:
```python
from clge import AudioPlayer

ap = AudioPlayer("myfile.wav", True)
ap.play()
```
Will playe myfile.wav