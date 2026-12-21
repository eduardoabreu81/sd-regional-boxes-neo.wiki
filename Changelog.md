# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-regional-boxes-neo/releases).

## v0.13.0 - Auto Follows the Cloud API Model

- **Boxes for hosted models** - while the [Cloud API](https://github.com/eduardoabreu81/sd-cloud-api) extension generates, **Auto** picks the format by the hosted model chosen in its accordion instead of the checkpoint: coordinates for FLUX 3 and Krea v3 Edit, the layout prompt for MOSS-Image and the JSON caption for Ideogram 4. Cloud API then sends the boxes to each model in the field it reads

## v0.12.0 - Layouts Kept Whole Through Dynamic Prompts

- **Layouts reach the model whole with Dynamic Prompts on** - on reForge, with [Panchovix's sd-dynamic-prompts](https://github.com/Panchovix/sd-dynamic-prompts-reforge), the braces of MOSS-Image, Ming-Image, Ideogram, PAN 2 and FLUX 3 layouts are kept, while `{red|blue}` and wildcards in a caption or after the layout still pick one. It works with any dynamicprompts library from 0.32 on; with 0.31, the one sd-dynamic-prompts installs on Forge Neo, nothing changes and the panel still warns. The infotext and grid keep the prompt as you wrote it. Based on Panchovix's [reForge fork](https://github.com/Panchovix/sd-regional-boxes-reforge) of this extension, thanks to [@Panchovix](https://github.com/Panchovix)
- **The Dynamic Prompts warning only shows when it applies** - with the newer library it only comes up while Jinja templates or variant delimiters of your own are set
- **Off reForge's list of verified scripts** - the extension no longer adds itself to it; reForge decides which scripts it has verified

## v0.11.0 - A Timeline For MiniMax H3

- **MiniMax H3 gets a timeline of shots** - split the clip, drag the cuts, and say in each shot what happens, how the camera moves and who speaks, in which language. **Write to prompt** turns it into the text layout H3 was trained on; in our test clip each cut came within two frames of its time ([the clip, its prompt and its settings](MiniMax-H3-Timeline))
- **Any H3 prompt comes back to the timeline** - **Read from prompt** takes a prompt apart into shots, a plain one included. The line about the first and last picture and your LoRA tags stay as they were, and a reference prompt (Ref2VA) is left untouched
- **The sound has its place** - one field for the soundscape and one for the music, for the whole clip
- **The clip's length follows Frames** - change it and the cuts move with it
- **Undo and Redo on the timeline** - for every change, a deleted shot or a **Clear** included
- **In reForge's Video tab too** - the panel shows up there for H3, next to the settings the clip uses
- **The "Tab" placement works on reForge** - with *Where the panel is* set to **Tab**, the panel did not appear in any tab

## v0.10.5 - One LoRA, Written Once

- **A LoRA is no longer written twice when its weight is written another way** - `<lora:name:1>` and `<lora:name:1.0>` are the same LoRA, but an extension that rewrites the weight, such as Prompt Studio, made **Write to prompt** keep both, and the LoRA was applied twice. A prompt that already has both is cleaned up by the next **Write to prompt**
- **A LoRA you delete from the Additional prompt leaves the prompt** - it used to come back on every **Write to prompt**. One you add from Forge's Lora tab is still kept
- **A new weight in the Additional prompt replaces the old one** - the LoRA used to stay in the prompt at both weights

The same LoRA in a box and in the Additional prompt at different weights is left as you wrote it.

## v0.10.4 - The Panel Says Why a Box Is Left Out

- **Write to prompt names the boxes it left out, and what each one needs** - a **text** box without its *Exact words to write*, or a box without a description, used to stay out of the prompt with no word about it. The warning goes away as you fill it in (MOSS-Image, Ideogram and Ming-Image)
- **A dimmed box in the list says what is missing** - for example *⚠ Exact words to write*, in the Regional Boxes tab and in full screen
- **The list shows the type you just picked** - it stayed one change behind the menu, saying *object* for a box already set to *text*
- **A LoRA added to a box shows in the list right away** - its trigger words only appeared there after the next edit

## v0.10.3 - Old Descriptions No Longer Come Back

- **An edited or emptied Scene is what ends up in the prompt** - after emptying the Scene, or after Clear, **Write to prompt** brought the old description back, and it could even replace a new one. Whatever you changed last now wins, in the Ideogram and MOSS formats and in Ming's Style ([#3](https://github.com/eduardoabreu81/sd-regional-boxes-neo/issues/3), thanks to [@Saucermote](https://github.com/Saucermote))
- **Clear, then Write to prompt, empties the prompt too** - the description and the boxes leave it, and your LoRA tags stay; a plain prompt you typed yourself is not touched
- **An emptied Meta leaves the MOSS layout** - it used to come back as well
- **A Scene without boxes can be written to the prompt** - the button did nothing before the first box was drawn

## v0.10.2 - Resize By On reForge

- **The frame follows "Resize by" on reForge** - with the panel opened before the "Resize by" tab, changing the scale left the frame at its old size; it now follows the size reForge shows, whichever was opened first
- Forge Neo works as before

## v0.10.1 - Quieter reForge Console

- **No "not verified with third-party scripts" notice for Regional Boxes on reForge** - reForge named it on every generation of a family it has not verified; Regional Boxes only writes the prompt (and draws the marks for Qwen-Image 2.1), so it runs the same on every model
- Forge Neo works as before

## v0.10.0 - Marks On Image On reForge

- **Marks on image with Qwen-Image 2.1 on reForge** - put the picture to edit in **Reference images** (Reference 1), in txt2img or img2img, and draw the boxes: they are drawn on a copy of that picture when you generate, as they are on the img2img picture in Forge Neo. Needs the [Qwen-Image 2.1 extension](https://github.com/eduardoabreu81/qwen2.1-forge-neo) 0.4.0 or newer
- **The picture you edit shows behind the boxes** - on reForge the panel shows Reference 1 behind the frame and offers **Draw on the input** wherever the marks go
- Forge Neo works as before

## v0.9.1 - reForge Support

- **Runs on reForge (Gradio 6)** - the Regional Boxes panel loads when its accordion is opened, in txt2img and img2img; Forge Neo is unchanged

## v0.9.0 - Labels, Growing Fields and a Full Clear

Asked for in [#2](https://github.com/eduardoabreu81/sd-regional-boxes-neo/issues/2):

- **Labels** - what the boxes' tags show on the frame: **Words** (as before), **Numbers** only, or **None**, just the boxes' lines, with the selected box keeping its tag so it can still be moved; the browser remembers the choice
- **Descriptions grow as you type** - in the accordion, each box's description, and Scene, Background, Style and Lighting, grow to a few lines with their words instead of staying on one line; drag a field's corner to make it taller. In the tab and in **⛶ Full screen**, the selected box still gets a large field of its own
- **Clear empties the whole panel** - the boxes, and Scene, Background, Style, Lighting, the Additional prompt, Meta and Canvas; the prompt stays as it is, and **↶ Undo** brings it all back
- **↶ Undo** now also covers typing in Scene, Background, Style, Lighting and the Additional prompt

## v0.8.2 - Forge Neo's New Presets

- **Auto format follows the UI preset again** - on a Forge Neo with the [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680), the preset list shows names such as *Moss-Image* or *PAN 2*, so Auto only found the format from the checkpoint's file name; it now reads the preset's model too, presets of your own from the **Preset Editor** included

## v0.8.1 - Tab Order

- **The Regional Boxes tab comes after Lora and JSON Builder** - it showed up between Checkpoints and Lora; restart Forge Neo after updating so the new order is read

## v0.8.0 - Workspace Tab

- **A tab of its own** - Settings → Regional Boxes → *Where the panel is*: **Tab** puts the panel in a **Regional Boxes** tab next to Lora and JSON Builder (Reload UI after the change); **Accordion**, the default, keeps it where it was
- **Workspace layout** - in the tab and in **⛶ Full screen**: a toolbar over a large frame, and beside it the **Scene**, the **Boxes** one line each and the **selected box** with all its fields
- **Room to describe** - the selected box shows every field under its caption, the description on several lines; what you type shows at once in its line of the list
- **+ Add box** - a new box in the middle of the picture, selected, to place and describe from the list
- **Toolbar toggles** - Guides, Snap, Hide boxes and Last picture as buttons that stay pressed while on; Clear, Read and **Write to prompt** together at the right
- The parts of the side column fold with a click on their title; PAN 2's timeline takes the whole width; on a phone the frame stays on top and the column goes under it

## v0.7.0 - Ideogram JSON Captions

- **Ideogram format** - for [Ideogram 4 and 4.6 dev](https://github.com/eduardoabreu81/ideogram-forge-neo): the boxes become Ideogram's JSON caption, the structured prompt both models were trained on - each box an element with its type (object or text), its exact words, its description, its colors and its `bbox` on the 0-1000 grid
- **Scene** and **Background** - the caption's `high_level_description` and the background behind the boxes
- **Magic Prompt's captions come in to be placed** - Read from prompt loads a caption written by the [Ideogram extension](https://github.com/eduardoabreu81/ideogram-forge-neo)'s ✨ Magic Prompt, whose elements have no boxes yet: draw them, and Write to prompt puts them in, with its style kept
- Keys in the order Ideogram trained on, minified, colors as `#RRGGBB`; any field the panel does not edit (`style_description`...) is kept as read
- **+ LoRA** next to a box keeps that LoRA inside it, with the Ideogram extension's regional LoRA
- **Auto** picks it for an Ideogram checkpoint or the **ideogram** UI preset

## v0.6.0 - Ming-Image Layers

- **Ming-Image format** - for [Ming-Image 0.2 Design](https://github.com/inclusionAI/Ming-Image), the panel writes the whole prompt as its Figma-style layers: `canvas_settings` (aspect ratio, lighting, style) and one layer per box with its description, its relation to the others, its colors and its place; **Auto** picks it with the **ming** preset or a Ming-Image checkpoint
- **Layers in stacking order** - the first box is the background, the last one is on top; **▲ ▼** move a layer back or forward
- **Colors per layer** - a swatch for each color to change it, **+** to add one, **⌖** to pick one from the screen (Chrome and Edge), or paste a palette as text
- **The box as shares of the picture** (`cx, cy, w, h`), so a new Width or Height changes only the aspect ratio the layers name
- **Read from prompt** loads Ming-Image's own example back, and **Write to prompt** gives it back byte for byte; fields the panel has no box for are kept

## v0.5.0 - Full Screen, Zoom, Snap and Tags per Box

- **⛶ Full screen** - the same panel over the whole window: the frame as big as the screen lets it be, the boxes' rows beside it, **Write to prompt** at the top; Esc or ✕ brings it back to its place, with the boxes, undo and the fields as they were. On a phone the frame stays on top while the rows scroll under it, and the Back button closes it
- **Zoom** - Ctrl + wheel (or a trackpad's pinch), two fingers on a touch screen, or **− 100% +** on the frame; in full screen the wheel alone zooms. Move around with the middle button, Space + drag, two fingers, or the wheel on a zoomed frame. Boxes drawn while zoomed land where you drew them
- **Snap** - while a box is drawn, moved or resized, its edges and middle snap to the picture's edges and middle, the guides and the other boxes, with a line to show it; hold **Alt** to place it freely, or turn **Snap** off
- **Tags** for each MOSS-Image box - keywords the model follows closely (the item's `tags`), next to its description: on the same seed, tags gave the fisherman a white beard, a smile and a rope, and the boat peeling paint ([picture](https://github.com/eduardoabreu81/sd-regional-boxes-neo#-layout-prompts-moss-image))
- **Read from prompt keeps what the panel has no field for** - a palette on a box or on the scene, and any other field, as [MOSS Layout](https://github.com/SillySilk/sd-forge-moss-layout) writes them: Read then Write no longer drops them
- **No Dynamic Prompts warning with MOSS-Image** when the MOSS-Image extension 0.1.8 or newer is installed, since it puts the layout's `{ }` back; without it the warning says to install it or turn Dynamic Prompts off

## v0.4.1 - LoRAs Kept in Their Boxes

- **A LoRA in a box acts only inside it** with the [MOSS-Image extension](https://github.com/eduardoabreu81/moss-image-forge-neo) 0.1.8 or newer - on its own backend and on Forge Neo's built-in MOSS-Image, also with sd-dynamic-prompts on
- Tested on an RTX 2070: a hips slider in one woman's box and an age slider in the other's change only that woman each, and an anime LoRA in one box with a realism LoRA in the other give an anime woman next to a photographed one ([picture](https://github.com/eduardoabreu81/sd-regional-boxes-neo#-layout-prompts-moss-image))
- The **+ LoRA** button says whether the LoRA will stay in its box or act on the whole picture

## v0.4.0 - LoRAs per Box, Picture Strength and W×H

- **+ LoRA** next to each MOSS-Image box, and next to the Additional prompt (MOSS-Image and PAN 2): a list of the LoRAs of Forge's Lora tab, with their previews, to search by name or folder; a pick adds the LoRA with the weight and trigger words its card sets, a second pick takes it out
- **A LoRA in a box's description stays in that box's caption** in the layout. With [MOSS Regional LoRA](https://github.com/Haoming02/sd-webui-forge-classic/discussions/1645) (from SillySilk's Forge Neo fork) it acts only inside the box; without it, Forge applies it to the whole picture, as any LoRA in the prompt
- **Picture** - how strong the picture behind the boxes is, from faint to full; kept for the next time
- **⇅ W×H** swaps Width and Height: portrait to landscape and back, with the frame and the layout following
- **The selected box comes to the front**, with its tag and handles over the boxes it overlaps
- **Change a box's type on the frame** - a click on the label at the bottom of the selected box takes the next: object, character, text with MOSS-Image; place, add new, from reference, remove with FLUX 3

## v0.3.1 - PAN 2 Timeline Fixes

- **Tested with PAN 2** - a five-second clip built on the timeline in Forge Neo, from the panel to the MP4
- **Dark fields** - the PAN 2 fields follow Forge's dark theme instead of white boxes with light text, and the examples in empty fields are faded and in italics, so they no longer look filled in
- **The timeline appears by itself** when you pick the **pan2** preset or a PAN 2 checkpoint, at the length that preset's Frames sets (it used to need a click in the panel, and could keep the previous preset's length)
- **A drag ends when you let go**, even where the browser loses the release: a line between events no longer follows the next move of the mouse
- **Quality** is listed under "Before you generate" when it is empty, like the other fields

## v0.3.0 - PAN 2 Timeline, Undo and Shortcuts

- **PAN 2 format** - a timeline of the clip instead of the frame: events, camera moves and each subject's actions, written as [PAN 2](https://huggingface.co/IFM/PAN2)'s structured description for the [PAN 2 extension](https://github.com/eduardoabreu81/pan2-forge-neo) ; **Auto** picks it with the **pan2** preset or a PAN 2 checkpoint
- **Undo and Redo** for the boxes - ↶ and ↷, or Ctrl+Z and Ctrl+Y; a description typed in one go, or a box nudged several times, undoes as one step
- **Side handles** on the selected box, and **Shift** keeps its shape while you resize it
- **⧉ Duplicate** a box, or Ctrl+D - the copy lands a little below and to the right, with its own color
- **Keys** - Delete removes the selected box, Esc lets it go, the arrow keys move it (Shift for bigger steps), and a double-click jumps to its description
- **Guides** over the frame - rule of thirds, center or golden ratio, kept for the next time

## v0.2.7 - Additional Prompt and Fixes

- MOSS-Image's **Extra** field is now **Additional prompt**: it takes LoRA tags, trigger words or any other words, after the layout
- A LoRA written in a box's description is no longer copied after the layout again on every **Write to prompt**; a prompt left with copies comes back clean on the next one
- Marks keep one box per color: the panel draws no 9th box, and a box that shares a color with another (from another format, or read from a prompt) is left out of the notes, with a warning

## v0.2.6 - Touch Screens

- **Draw, move and resize boxes with a finger** - on a phone, a tablet or a touch screen, the frame works as it does with the mouse; a drag on it no longer scrolls or zooms the page (thanks to [1243a-alt](https://github.com/1243a-alt))
- A touch the system takes away in the middle of a drag, such as a gesture or a notification, puts the box back where it was instead of leaving it stuck to the finger
- A second finger on the frame is ignored while the first one draws or moves a box

## v0.2.5 - Styles, Box Tags, Hide the Boxes and Autocomplete

- **Styles go into the layout's caption** - with a MOSS-Image layout as the prompt, the Styles you pick no longer land after the layout, outside it: their words are added to the scene caption, the way Forge Neo would apply them to a plain prompt, also a style with `{prompt}`
- **Box tags say what each box holds** - with MOSS-Image, a box on the frame is tagged with its words or the start of its description, *1 WINTER FOX*, *2 a red fox sitting…*, instead of only *1 text*, *2 character*; only the panel shows it, the layout is the same
- **Hide the boxes** - see the picture behind them whole, at full strength, and turn them back on to keep drawing
- **Tag Autocomplete in the panel** - Scene, Additional prompt and each box's description complete tags, LoRAs and wildcards as the prompt does, with [Tag Autocomplete](https://github.com/DominikDoom/a1111-sd-webui-tagcomplete) installed

## v0.2.4 - Scene and Extra

- **Scene** - with MOSS-Image, the whole picture is described in the panel, and becomes the layout's caption; it stays there when you clear the prompt, and a scene typed as the prompt still fills it
- **Extra** - LoRA tags and their trigger words, written after the layout, outside it; a LoRA you add from Forge Neo's LoRA tab after writing is kept too
- Both follow the prompt: **Read from prompt** fills them, and a caption or tag changed by hand in the prompt shows up in them

## v0.2.3 - Last Picture and Dynamic Prompts

- **The last picture behind the boxes** in txt2img - the one the gallery shows, so you can place the next boxes over what came out; **Show the last picture behind the boxes** turns it off
- **A warning while sd-dynamic-prompts is on**, with FLUX 3 and MOSS-Image - it removes the layout's `{ }` before the model reads it
- **Read from prompt reads a layout that lost its braces** - from a prompt Forge saved, or pasted from PNG Info - and **Write to prompt** puts them back
- Words after a MOSS-Image layout, such as a LoRA's trigger word, are kept after it and no longer stop **Read from prompt**
- Reads the layouts of Forge Neo's own **JSON Builder**, also with parentheses in their captions
- With MOSS-Image, **Write to prompt** on a cleared prompt reuses the scene of the last layout, and says so; the warning asking for a scene stays until you edit the prompt

## v0.2.2 - Move and Resize Boxes

- **Drag a box by its name tag** to move it, and by the corners of the selected box to resize it - with every format
- Dragging anywhere else still draws a new box, also inside another one
- **⇔ and ⇕** center a box across or down the picture, keeping its size
- With MOSS-Image, a warning when the boxes in the panel are no longer the ones written in the prompt

## v0.2.1 - Layouts Follow the Picture Size

- **MOSS-Image layouts follow the size** - change **Width** and **Height**, or switch img2img to **Resize by**, and the boxes in the prompt move to fit the new size on their own
- In img2img, the size is the one Forge Neo will really use, also with **Resize by**

## v0.2.0 - MOSS-Image

- **Layout prompts** for MOSS-Image - draw boxes for things and for text, and the panel writes the whole prompt as MOSS-Image's layout
- **Each box's position in pixels**, under its row - type a number to move an edge exactly where you want it
- **Read from prompt** loads a MOSS-Image layout back into the panel, to adjust it
- A warning when **Width** or **Height** changes after the layout was written
- The frame keeps the shape of tall pictures

## v0.1.0 - First Release

- **Regional Boxes panel** in txt2img and img2img - draw, name and describe boxes on a frame shaped like your picture.
- **Coordinates** for FLUX 3 Image Klein - layouts and box edits, written into the prompt.
- **Marks on the image** for Qwen-Image 2.1 - the boxes are drawn on the input picture when you generate, with a note per box in the prompt.
- **Auto** format - picks the right one for the loaded model, FLUX 3 or Qwen-Image 2.1.
