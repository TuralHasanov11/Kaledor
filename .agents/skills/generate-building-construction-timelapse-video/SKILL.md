---
name: generate-building-construction-timelapse-video
description: Write a concise plain-text prompt for a photorealistic 15-second building construction timelapse using the original and completed building images.
---

## Purpose

Create a short, effective video-generation prompt for OpenArt or a similar image-to-video model. The user supplies two images:

1. First frame: the original unfinished building.
2. Final frame: the same building in its completed design.

The video must show a believable construction process connecting these exact visual endpoints.

## Instructions

Study both images before writing the prompt. Identify the building's current construction stage, the visible work still required, and the final design.

Write ONE concise prompt in plain text, ready to paste into a video-generation model. Do not use Markdown, headings, bullet points, numbering, quotation marks, or explanations. Aim for approximately 100–150 words, prioritizing clear instructions over unnecessary detail.

The prompt must communicate:

- A photorealistic, satisfying 15-second construction timelapse.
- A logical progression adapted to the actual starting stage, with several visible, purposeful actions. For example: workers prepare the site, use appropriate equipment and scaffolding, install windows and façade materials, fit railings and exterior details, finish visible surfaces, clear construction debris, and remove temporary equipment. Include only actions that make sense for the supplied images.
- Realistic workers, tools, machinery, material handling, and construction order. Avoid a single repetitive action or workers moving without purpose.
- The same building throughout: preserve its footprint, floor count, proportions, structural geometry, and position. The final appearance must match the second image.
- A fixed camera and stable surroundings, perspective, framing, and lighting.
- Smooth accelerated movement, with no magical morphing, sudden popping, flickering, warped geometry, or unexplained changes.
- A clear final reveal that holds on the completed building and matches the final reference.

Do not force foundation-to-roof construction if the building is already structurally advanced. Do not invent major architectural features absent from the final image. Keep the prompt compact; remove repetition and low-priority adjectives.

## Output

Return only the finished plain-text video prompt.