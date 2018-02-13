## AudioPlayer(path_to_file, async=True)
[[source]](https://github.com/RafayelGardishyan/CLGE/blob/master/clge/audio_player.py#L7)

The audio player is used to play sounds in your game

### Init
```python
from clge import AudioPlayer

ap = AudioPlayer("myfile.wav", True)
```

### Functions
* play(): Plays the sound

### Example
This:
```python
from clge import AudioPlayer

ap = AudioPlayer("myfile.wav", True)
ap.play()
```
Will playe myfile.wav