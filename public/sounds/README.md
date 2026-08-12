# Ambient Sounds

Audio files for the focus sounds feature. Noise (white, pink, brown) is generated
via the Web Audio API and requires no files. Nature sounds require the downloads below.

## Required files

| File | Sound | Source (CC0) |
|------|-------|--------------|
| `rain.mp3` | Rain | https://freesound.org/people/felix.blume/sounds/217506/ |
| `forest.mp3` | Forest / birds | https://freesound.org/people/Benboncan/sounds/91926/ |
| `cafe.mp3` | Cafe | https://freesound.org/people/Kagateni/sounds/493322/ |

## How to prepare the files

After downloading the WAV/MP3 from the site, convert it to a small loopable file:

```bash
# Rain (~300 KB)
ffmpeg -i downloaded_rain.wav -ac 1 -b:a 64k -t 60 rain.mp3

# Forest (~300 KB)
ffmpeg -i downloaded_forest.wav -ac 1 -b:a 64k -t 60 forest.mp3

# Cafe (~300 KB)
ffmpeg -i downloaded_cafe.wav -ac 1 -b:a 64k -t 60 cafe.mp3
```

Parameters: `-ac 1` = mono, `-b:a 64k` = 64 kbps, `-t 60` = 60 seconds.

## Alternative CC0 sources

- https://freesound.org (filter: Creative Commons 0)
- https://pixabay.com/sound-effects/ (free for commercial use)
- https://soundbible.com (Public Domain section)
