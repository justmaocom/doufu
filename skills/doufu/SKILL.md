---
name: doufu
description: Redesign a user's photo (portrait, pet, or brand logo) into a personalized Lunar New Year doufang (斗方) red-envelope image. Use when the user attaches a photo and asks for a doufang, red envelope (紅包), spring couplet (春聯), or New Year greeting image.
license: MIT
metadata:
  author: JustMao
  version: "1.0.0"
  homepage: https://github.com/justmaocom/doufu
---

# Doufang red envelope

Every image comes from the host's image model, driven by the text prompt below. Draw, crop, and composite nothing with code.

Talk to the user in the language they write in. The prompt stays in English, with the Chinese characters quoted exactly.

## Steps

1. Look at the photo and follow the relevant guidance in `references/subjects.md` for a `person`, `pet`, or `logo`. Note 3 to 6 visible traits that identify the subject. Also notice what gives this particular image its shape or movement, such as a shared glance, a sweeping tail, or the proportions of a wordmark.
2. Ask about any missing choices in one message, and use the default for anything they skip:
   - Style: recommend one from `references/styles.md` that suits what you saw in this photo, and list the others.
   - Greeting: offer three four-character candidates from `references/phrases.md`.
   - Signature: up to 10 characters. The default is in `references/phrases.md`.
3. Build the prompt below using `references/format.md`. Write a fresh [Layout] and matching [Text] positions around the photo and the user's choices. If you could swap in a different pose or silhouette without rethinking the lettering or surrounding design, revisit the composition.
4. Generate the image. See "Generate".
5. Check the image. See "Check". Fix and retry up to two times.
6. Deliver the image with the style and greeting you used. If it still fails after two retries, deliver the best one and name exactly what is wrong.

## Prompt template

```
Using the attached photo as reference, design a square 1:1 Lunar New Year image. Show the full red square of paper turned 45 degrees into a diamond against a plain off-white background. Keep the artwork and lettering on the paper.

[Layout] <Describe how a specific feature of the photo shapes the subject's scale and position, the space for lettering, and the surrounding forms. Give one concrete composition.>

[Subject] <the paragraph for the subject type from references/subjects.md, with {traits} replaced by the traits from step 1>

[Style] <Use the chosen Scene with motifs tailored to [Layout]. For a person or pet, include the style's Subject treatment.>

[Text] Keep the greeting and signature upright to the viewer. Write exactly the following Traditional Chinese text.
- Greeting in <location and reading direction>: <give each of the four characters in order, each quoted in 「」 with its specific position>
- Small signature at <location and reading direction>: 「<signature>」
<For a logo with lettering, explicitly preserve the original lettering within the mark.>
No other text, watermarks, or seal inscriptions.
```

## Generate

- You have a built-in image tool: attach the user's photo and generate with the prompt.
- You have no image tool, but `codex login status` reports you are logged in: run the command below, then open `doufu.png` to check it. Write the prompt inline in the command, and keep `-i` last, because `-i` reads every argument after it as an image path. Codex needs the photo as a file; if the user pasted the image, ask for its file path. The run takes 2 to 4 minutes.

  ```
  codex exec --skip-git-repo-check -s workspace-write "<prompt> Generate with the built-in image tool, then copy the image into the current directory as doufu.png." -i <photo path>
  ```

- Neither: put the full prompt in one code block and ask the user to paste it, with the photo, into ChatGPT or another image tool that accepts reference images. Include the four checks below so the user can verify the result.

## Check

Check by eye, item by item. The image fails if any item fails.

1. Text: read every character in the image and compare it against [Text]. Extra, missing, wrong, Simplified, or garbled characters fail.
2. Orientation: the greeting and signature stand upright and read in the order specified in [Text].
3. Subject: every trait from step 1 is recognisable in the chosen medium. For papercut or foil, check the shapes and positions of markings. A `logo` keeps its original shapes, colours, and lettering in every style. Image models redraw logos, so small colour shifts pass.
4. Layout: the full red diamond is visible. Compare the image to [Layout] and [Text]. Does the feature you picked still shape the composition? Check that the lettering fits the intended spaces and neither text nor ornament obscures identifying details. Small differences in margins are fine.

To fix a failure, ask for only the failed part if the host supports multi-turn editing, for example "Change only the second character of the greeting to 「氣」 and keep everything else." Otherwise regenerate and append one line to the prompt: "Problem in the previous image: <failed item>."
