---
name: codex-image
description: Generate or edit raster images (illustrations, photos, hero art, textures, sprites, mockups, transparent cutouts) with Codex's built-in image generation. Use when a task needs a new bitmap image, an edit of an existing one, or variants from reference images.
---

# Images through Codex

Codex ships an `$imagegen` skill that owns prompt structure and calls the image tool. You own the **brief** (what the picture must show) and the acceptance of the result. Dispatch through the `codex` skill; this one sets what the task file contains and how to judge what comes back.

Charts, diagrams, UI with real copy, plain icons and logos need exact text and geometry: build those with HTML/SVG instead.

## 1. Write the brief

Copy this into the task file and drop the lines that do not apply:

```text
Use $imagegen with the built-in image_gen tool. Follow its own prompting reference to turn the brief into the final prompt: normalize it, keep every stated detail, add no new subjects or props. The result must come from the image tool, not from SVG, HTML, canvas or drawing code. If the tool is unavailable, stop and report blocked.

## Brief
Purpose: <where the image is used>
Format: <aspect ratio; opaque or transparent background>
Scene: <place, time, background>
Subject and action: <who or what, doing what>
Framing: <shot size, viewpoint, gaze, what must be fully visible, empty space for copy>
Style and medium: <one coherent style>
Light and palette: <light direction and quality, main colors>
Text in image: <"exact words", placement, typography; or none>
References: <Image 1: absolute path, its role (edit target, style, subject)>
Keep / avoid: <what must stay unchanged; what must not appear>

## Delivery
Save to: <absolute path inside the working directory>; if it exists, save a versioned sibling.
Accept when: <3-5 checks that can be seen in the picture>
Report: saved path, pixel size, the final prompt verbatim, and each check with its result.
```

- **Write what is visible.** "Right hand holds a pen, left hand rests on the page" steers the image; "correct anatomy" and "high quality" do not. Describe a feature that is easy to misread by its shape: "two clearly separate trouser legs".
- **Spend detail on what matters.** A few concrete sentences are enough for a simple picture. Leave out what you do not care about, so that Codex can choose it.
- **Keep the user's words.** When the user supplied a prompt, put it in the brief unchanged and fill in only purpose, format and delivery.
- **Brief original designs.** For someone else's character, logo or artwork, describe a new design with its own look, and tell the user that you did.

## 2. Dispatch

Use `-s workspace-write`, with `-C` set to the project that receives the file, and no role. `-m`/`-e` choose the Codex model that writes the prompt and checks the result, not the image model, so `-e medium` is enough; raise it for several references, dense in-image text or strict identity. User or project instructions may name a model.

Give unrelated images one run each, in parallel. Images that must match each other share a run: have Codex make the first one, then use it as the style reference for the rest.

## 3. Accept

Open the saved file yourself and go through every "Accept when" check, plus hands, faces, stray text and cropped edges. Codex's report does not replace looking. Then compare the final prompt in the report with the brief: a miss that was already in the prompt is fixed in the brief; one that was not is fixed by an edit.

For a fix, `--resume` the same thread with **one** change: "Edit <path>: change only X; keep Y and Z unchanged; save as <new path>". After two edits that do not fix it, start a new thread with a better brief. If a flaw remains, hand the image over and name the flaw.

Done when the file is at its path in the project, every check passes or is reported as a flaw, and any code that uses the image points to it.
