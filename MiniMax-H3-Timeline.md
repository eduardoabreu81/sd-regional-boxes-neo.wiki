# MiniMax H3 Timeline

With a MiniMax H3 video checkpoint, Regional Boxes becomes a timeline of shots. This page shows one clip from the panel to the result. What each control does is in the [README](https://github.com/eduardoabreu81/sd-regional-boxes-neo#%EF%B8%8F-timeline-of-shots-minimax-h3).

## The clip

[![Two fencers salute, the blades meet, and the winner lifts her mask and smiles](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-regional-boxes-neo/media/h3-fencing.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-regional-boxes-neo/media/h3-fencing.mp4)

The preview is silent - click it for the MP4 with sound.

| On the timeline | In the clip |
| :--- | :--- |
| **Shot 1**, from the start | A wide shot of the two fencers on the strip |
| **Shot 2**, cut at 1.5 s | She lunges, the blades meet and he steps back |
| **Shot 3**, cut at 3.5 s | A close-up: she lifts her mask and says her line |

Each cut came within two frames of its time. One thing did not follow the prompt: the fencers already wear their masks in the first shot, instead of lowering them after the salute.

## On the panel

![The timeline with the second shot open](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-regional-boxes-neo/media/h3-timeline-shot-2.jpg)

1. Set **Frames** to 124 (5.17 seconds) and the size to 1152x768
2. **Split** the clip twice and drag the lines to 1.5 and 3.5 seconds
3. In each shot, add its **actions**, its **camera moves** and its **spoken lines**; pick who speaks (S1, S2) and the language
4. Fill in the **Soundscape**, and leave the music empty for none
5. **Write to prompt**, then **Generate**

**Text for the prompt** shows the text as it will be written, with the selected shot marked:

![The third shot open, with its spoken line, and the text for the prompt below](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-regional-boxes-neo/media/h3-timeline-text.jpg)

On reForge the panel is in the **Video** tab:

![The same scene in reForge's Video tab](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-regional-boxes-neo/media/h3-timeline-reforge.jpg)

## Prompt and settings

The prompt of the clip above:

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a wide shot of two fencers in white uniforms facing each other on a lit strip in a dark sports hall; on the left a tall woman in her twenties with a red glove (S1), on the right a man in his twenties with a blue glove (S2). They salute and lower their masks. [Shot 2] At 00:01.500, the camera cuts to a low medium shot from the side as the woman lunges forward, the blades clash twice and the man steps back. The camera trucks left with medium amplitude at fast speed. [Shot 3] At 00:03.500, the camera cuts to a close-up of the woman as a green light flashes on her; she lifts her mask, her face sweaty and smiling, and says, out of breath: <d>[English] That one was mine!</d> No subtitles, no text overlays.

overall_soundscape: Shoes squeaking on the strip, two sharp clashes of steel, a loud electronic buzz on the hit and the cheer of a small crowd.

non_diegetic_music: N/A
```

| Setting | Value |
| :--- | :--- |
| Checkpoint | `minimax_h3_fl2va_pruned_w4a8_mixed` |
| Text encoder | `qwen3vl_32b_minimax_h3_int8_convrot` |
| Sampler, schedule | Res Multistep, Simple |
| Steps, CFG, Shift | 20, 1, 12 |
| Size, Frames | 1152x768, 124 |
| Seed | 2301 |
| Time | about 8 minutes on an A40 (48 GB), in reForge |

The same prompt, seed and settings gave nearly the same clip in Forge Neo.

## Good to know

- **Times guide the model; they do not bind it.** Check the cuts in the result, and try another seed when one is off
- **Leave room for speech.** A shot of a second and a half holds one short line
- **First and last frame:** MiniMax's guide prefers a single shot for these, so one long shot works better than several cuts
- **Models and memory** are on the [MiniMax H3 extension's wiki](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki)
