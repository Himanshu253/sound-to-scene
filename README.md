# Hear a Sound, See the Scene

Demo page for the Tech Connect poster: visitors play a clip and compare the image drawn from its caption with the image our model drew from the sound alone.

Live page: https://himanshu253.github.io/sound-to-scene/

## What is on the page

- **From the poster** (3, on top): the poster's cars, crowds and blender examples.
- **Good matches** (11) and **misses** (6), each with audio, both images and their match scores.
- `audio/ex1.mp3` … `ex6.mp3` are AudioSet clips (AudioSet_SL subset of WavCaps); the `good_*` and `fail_*` clips are from Freesound.

The match score is the CLIP score (CLIP ViT-L/14) between each image and the clip's caption; higher means a better match.

## Files

- `index.html`: the whole page, no build step.
- `audio/good_*.mp3`, `audio/fail_*.mp3`: 10 s clips, trimmed and converted from the FreeSound originals.
- `images/<name>_caption.jpg` (drawn from the caption) and `images/<name>_sound.jpg` (drawn from the sound), 512 px.
- The number in each file name is the clip's index in the 1,000-clip image test (`image_test_big`).

## Audio credits

The FreeSound sounds are used under CC0, CC BY 3.0/4.0 or CC BY-NC 3.0/4.0. The full list of titles, authors and licences is in the footer of `index.html`.

Published with GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/`).
