# Video host cutout

Cuts a talking presenter out of a plain-wall clip so you can place them in the corner of another video. It keeps loose hair strands, removes wall color from the edges, and can rebuild arms that the original frame cropped.

Everything runs on your own computer. There are no credits, no accounts and no AI model to download.

## Set up

1. Install [Python](https://www.python.org/downloads/) 3.10 or newer and [ffmpeg](https://ffmpeg.org/download.html).
2. In this folder, run:

```
pip install -r requirements.txt
```

## Use

Cut out a clip:

```
python cutout.py host.mp4 host.mov
```

Fill in arms that a close-up cropped, using second 2.2 of a wider clip of the same person in the same pose and clothes:

```
python cutout.py closeup.mp4 closeup.mov --body wide.mp4@2.2
```

| Option | Does |
|---|---|
| `--start 0.2` | Starts 0.2 seconds into the clip |
| `--length 4.3` | Uses only 4.3 seconds |
| `--body wide.mp4@2.2` | Rebuilds cropped arms from another clip |
| `--workers 4` | Sets how many processor cores to use. Lower it if the computer runs short of memory |

## What you get

A see-through ProRes 4444 `.mov` with no sound, 1120 x 1280 at 30 fps. That is a 720 x 1280 vertical clip with 200 pixels of room on each side for the arms.

**In CapCut:** if you are replacing an older 720 x 1280 cutout, keep its position and multiply its scale by 1.5556 (1120 / 720).

## Works best with

- A vertical 9:16 clip
- A pale, plain, evenly lit wall
- Colored clothes. Gray or white clothes can be mistaken for the wall at the sides
- Hair that is darker than the wall
- A steady camera

It has been tested on AI-generated clips of one presenter with short gray hair and crossed arms. Long hair, busy rooms and moving hands are untested.

## Check before you use it

Zoom in on the hair, both arms and the waist over a dark background and a bright one. The tool prints how much the outline changes between frames; good clips stay under 0.5%.

Allow about 1 to 3 minutes per 100 frames.

## How it works

1. Learns the wall color around the person, even when the light fades across it.
2. Works out how see-through each edge pixel is, using closed-form matting (Levin, Lischinski and Weiss).
3. Takes the wall color out of the hair.
4. Follows the movement between frames so the edge doesn't shimmer.
5. With `--body`, lines up the wider clip and bends it to meet the real sleeve and arm.