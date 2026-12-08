# Hear a Sound, See the Scene

Demo page for the poster QR code: visitors play each clip and compare the image drawn from the caption with the image drawn from the sound alone.

## 1. Add the six audio clips

Put them in `audio/` with exactly these names. Each must be the same clip that made the images:

| File | Caption |
|---|---|
| `audio/ex1.mp3` | Music, choir, and ticking sounds are heard. |
| `audio/ex2.mp3` | A duck hunter is using a duck call in the wilderness with bird sounds in the background. |
| `audio/ex3.mp3` | Crowds applaud and shout. |
| `audio/ex4.mp3` | A blender and mechanisms can be heard in a small room. |
| `audio/ex5.mp3` | Ticking is joined by male speech, breathing, clicking, and various noises. |
| `audio/ex6.mp3` | Cars are accelerating and beeping can be heard. |

Use the clips from the 48-clip image test (the same ones behind the report's qualitative figures). Some captions appear more than once in the dataset, so take the clip from that test, not just any clip with the same caption.

Convert each 10-second clip to a small MP3 (about 120 KB, loads fast on phones):

```
ffmpeg -i clip.wav -ac 1 -b:a 96k audio/ex1.mp3
```

Until a file is uploaded, its card shows "Audio for this example will be added soon" instead of a broken player.

## 2. Check the licences

Prefer clips from FreeSound (mostly Creative Commons; add the credit line in the footer of `index.html`, marked EDIT). BBC Sound Effects are licensed for personal, educational and research use only, and AudioSet clips come from YouTube, so leave those off a public page.

## 3. Publish on GitHub Pages (free)

1. Create a **public** repository on GitHub, for example `sound-to-scene`.
2. Upload everything in this folder (`index.html`, `images/`, `audio/`), keeping the folder names. Drag and drop works: *Add file → Upload files*.
3. Go to **Settings → Pages**, set *Source* to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After about a minute the page is live at `https://<your-username>.github.io/sound-to-scene/`.
5. Put that link in the poster's `\qrcode{...}` line (marked EDIT), rebuild, and scan it with your phone before printing.
