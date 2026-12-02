---
name: generate-building-construction-timelapse-video
description: Generate a concise, ready-to-use plain-text prompt for a 15-second photorealistic building construction timelapse from unfinished and completed building reference images.
---

## Objective

Use the two supplied images to write the actual video-generation prompt that the user will paste into OpenArt or another image-to-video model.

- Image 1 is the first frame: the original unfinished building.
- Image 2 is the final frame: the same building after completion.

The video must show a believable, satisfying construction timelapse connecting these two exact visual states.

## Analyze the references

Before writing the prompt, inspect both images and determine:
- The building's current construction stage and what work remains.
- The visible architectural details and materials in the completed design.
- Which construction activities can plausibly transform the first image into the second.

Adapt the construction sequence to the images. Do not force foundation-to-roof construction if the structure is already advanced. Do not invent features that are absent from the final image.

## Generate the OpenArt prompt

Write one concise prompt of approximately 100–150 words. Make it specific to the supplied images, not a generic construction prompt.

The prompt must describe a 15-second photorealistic construction timelapse with several distinct, purposeful actions in a logical sequence. Depending on what the images require, show workers preparing the site, carrying and installing materials, working on the façade, fitting windows, doors or railings, completing exterior details, cleaning the site, and removing scaffolding or equipment. Select actions that visibly contribute to the transformation; do not reduce the activity to one repetitive task.

Include these essential constraints:
- Preserve the same building, footprint, floor count, proportions, structural geometry, and position throughout.
- Make the final building match Image 2 as closely as possible.
- Keep the camera locked, with stable framing, perspective, surroundings, and lighting.
- Show realistic workers, equipment, tools, material handling, and accelerated construction movement.
- Avoid magical morphing, sudden popping, flickering, warped geometry, duplicated objects, and unexplained scene changes.
- End with a clear, steady reveal of the completed building.

Prioritize the most important visual instructions. Remove repetition, lengthy explanations, and decorative wording so the prompt remains compatible with video models that have strict prompt-length limits.

## Output format

Return only the actual OpenArt prompt as a single plain-text paragraph. Do not include a title, Markdown formatting, bullets, quotation marks, word count, analysis, or explanations.