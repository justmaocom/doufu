---
name: doufu
description: Redesign a user's photo (portrait, pet, landscape, or brand logo) into a personalized Lunar New Year doufang (斗方) red-envelope image. Use when the user attaches a photo and asks for a doufang, red envelope (紅包), spring couplet (春聯), or New Year greeting image.
license: MIT
metadata:
  author: JustMao
  version: "1.1.0"
  homepage: https://github.com/justmaocom/doufu
---

# Doufang red envelope

Every image comes from the host's image model, driven by the text prompt below. Draw, crop, and composite nothing with code.

Talk to the user in the language they write in. The prompt stays in English, with the Chinese characters quoted exactly.

## Steps

1. Look at the photo and follow the relevant guidance in `references/subjects.md` for a `person`, `pet`, `landscape`, or `logo`. Note 3 to 6 visible traits that identify the subject. Also notice what gives this particular image its shape or movement, such as a shared glance, a sweeping tail, the arc of a windswept tree, or the proportions of a wordmark.
2. Follow `references/phrases.md` for the greeting and signature. If any choices are missing, ask only about those in one message and wait for the reply.
   - If the style is open, follow `references/styles.md` to recommend a contemporary treatment, explain how it would use one feature of the photo and list the alternatives. Honour a preference for a classic style or a custom direction.
   - Offer three numbered four-character greetings. Invite the user to pick a number or type their own four characters.
   - Show the proposed signature and invite a custom one of up to 10 characters.
   - Use the recommended choices for skipped items. If the user rejects all greetings or chooses custom input without supplying text, ask for their wording and wait before generating.
3. Use `references/styles.md` and `references/format.md` to write [Layout], [Style] and [Text] together. If you could swap in a different pose or medium without rethinking the lettering or surrounding design, revisit the composition.
4. Generate the image. See "Generate".
5. Check the image. See "Check". Fix and retry up to two times.
6. Deliver the image with the style and greeting you used. If it still fails after two retries, deliver the best one and name exactly what is wrong.

## Prompt template

```
Using the attached photo as reference, design a square 1:1 Lunar New Year image. Centre a red square of paper turned 45 degrees on a plain off-white canvas. Leave exactly 5% of the canvas side length as clear space between each tip and its nearest canvas edge. The diamond spans 90% of both width and height. Its tips are at (50%, 5%), (95%, 50%), (50%, 95%) and (5%, 50%), measured from the top left. Keep all artwork and lettering on the paper.

[Layout] <Describe how a specific feature of the photo shapes the subject's scale and position, the space for lettering and an area of open red paper. Give one concrete composition.> Keep all strokes clear of the sloping edges. Leave the open paper free of extra decorations.

[Subject] <the paragraph for the subject type from references/subjects.md, with {traits} replaced by the traits from step 1>

[Style] <Describe the chosen medium, palette, treatment of the subject and lettering. Place the distinctive effect from references/styles.md on a specific form in [Layout].>

[Text] Keep the greeting and signature upright to the viewer. Write exactly the following Traditional Chinese text.
- Greeting in <location and reading direction>: <give each of the four characters in order, each quoted in 「」 with its specific position>
- Small signature at <location and reading direction>: 「<signature>」
<For a logo with lettering, explicitly preserve the original lettering within the mark.>
No other text, watermarks, or seal inscriptions.
```

## Generate

- You have a built-in image tool: attach the user's photo and generate with the prompt.
- You have no image tool, but `codex login status` reports you are logged in: run the command below, then open `doufu.png` to check it. Write the prompt inline in the command. Keep `-i` as the last argument, because `-i` reads every argument after it as an image path, and keep `< /dev/null` so Codex starts without waiting for input. Codex needs the photo as a file; if the user pasted the image, ask for its file path. Codex rewrites the prompt for its own image tool and may regenerate or edit before it answers, so a run takes 2 to 5 minutes. Run the Check below on its result even when Codex reports that it verified the image.

  ```
  codex exec --skip-git-repo-check -s workspace-write "<prompt> Generate with the built-in image tool. Before finishing, compare every character with [Text], and check the reading order, the traits in [Subject], and the composition in [Layout]. Fix anything that differs with the image tool, then copy the final image into the current directory as doufu.png." -i <photo path> < /dev/null
  ```

- Neither: put the full prompt in one code block and ask the user to paste it, with the photo, into ChatGPT or another image tool that accepts reference images. Include the four checks below so the user can verify the result.

## Check

Check by eye, item by item. The image fails if any item fails.

1. Text: read every character in the image and compare it against [Text]. Extra, missing, wrong, Simplified, or garbled characters fail.
2. Orientation: the greeting and signature stand upright and read in the order specified in [Text].
3. Subject: every trait from step 1 is recognisable in the chosen medium. For limited palettes, check the shapes and positions of markings. A `landscape` keeps its landmarks in the same relative positions. A `logo` keeps its original shapes, colours, lettering, typeface, and letter spacing in every style. Image models redraw logos, so small colour shifts pass.
4. Layout and style: check each tip separately against the 5% off-white margin. When pixel measurements are available, compare the top, right, bottom and left gaps to the canvas side length × 0.05, rounded to the nearest pixel. For a margin correction, ask the image model to scale and centre the entire diamond with its contents intact. Check that the feature from [Layout] still shapes the design, the effect from [Style] appears in the intended place and the open space remains clear. Compare the lettering with [Text]. Look for clipped or merged strokes near the slopes. The signature must read at a glance and stay clear of the edge. Neither lettering nor texture should hide identifying details.

To fix a failure, ask for only the failed part when the host supports multi-turn editing, because a fresh generation redraws the whole composition. For example: "Change only the second character of the greeting to 「氣」 and keep everything else." With Codex, run this in the directory that holds `doufu.png`, attaching the previous image first and the photo second:

```
codex exec --skip-git-repo-check -s workspace-write "Edit the first attached image with the built-in image tool: <fix request> The second attached image is the original photo, for reference only. Make the change with the image tool itself, then copy the edited image over doufu.png." -i doufu.png <photo path> < /dev/null
```

Otherwise regenerate and append one line to the prompt: "Problem in the previous image: <failed item>."
