---
name: generate-impossible-asmr-cutting-video
description: Generate a satisfying, surreal ASMR cutting video in OpenArt using the user's supplied object or material image and the existing knife object.
---

# Generate Impossible ASMR Cutting Video

## Purpose
Create a visually satisfying, surreal ASMR-style cutting video for Kaledor. The user supplies an image of the object or material to be cut. Use the knife object already created in OpenArt as the cutting tool.

## Inputs and reference handling
- Treat the user-provided image as the primary visual reference for the object/material.
- Use the existing OpenArt knife asset as the only cutting tool. Do not redesign, replace, duplicate, or change its identity.
- Preserve the supplied subject's recognizable shape, colors, surface details, proportions, and distinctive features unless a transformation is necessary for the cut.
- Infer the material's plausible or intentionally surreal texture from the image. Do not assume it is food, fruit, glass, slime, or any other material without visual evidence.
- If the supplied image is ambiguous, favor its visible appearance and avoid inventing unrelated details.

## Main generation prompt
Create a premium, photorealistic, visually mesmerizing ASMR cutting scene featuring the exact object/material shown in the supplied reference image. A single realistic knife, matching the existing OpenArt knife asset, enters the composition and slowly, smoothly cuts through the subject.

Make the cutting action the unmistakable focus:
1. Begin with a brief, clean hero view of the intact subject, clearly showing its material and surface.
2. Bring the knife into frame naturally, with controlled, deliberate movement.
3. Press the blade into the subject and perform one continuous, steady, satisfying cut. The blade must visibly make contact and pass through the material; avoid cuts that happen by jump, dissolve, or off-screen editing.
4. Show convincing material response at the point of contact: compression, separation, slicing, cracking, stretching, or other behavior appropriate to the visible material.
5. Reveal a clean, aesthetically pleasing cross-section or separated pieces. Keep the result visually coherent with the original subject.
6. End on a short, stable close-up of the cut result, allowing the viewer to appreciate its texture and details.

## Visual direction
- Style: photorealistic, surreal where appropriate, premium macro ASMR.
- Composition: close-up or extreme close-up; subject and blade large, sharp, and easy to read.
- Camera: stable, deliberate framing with subtle cinematic movement only when it improves the reveal.
- Lighting: soft studio lighting with controlled highlights that reveal surface texture; avoid blown highlights and crushed shadows.
- Detail: crisp material texture, realistic contact and cutting physics, clean edges, coherent geometry.
- Motion: slow, smooth, continuous, precise, and satisfying. Prioritize readable blade-to-material interaction over fast action.
- Background: simple, uncluttered, and complementary to the subject. Do not add distracting props, text, logos, hands, or extra tools.
- Keep the knife visually consistent throughout the shot. Avoid warping, melting, bending, changing size, or changing blade design.

## ASMR sound direction
If the generation mode supports native audio, use close, dry, detailed foley synchronized precisely with the blade contact and material separation. Choose sounds that fit the material shown (for example, a crisp slice, soft squish, brittle crack, delicate crunch, or smooth scrape). Keep the sound intimate and satisfying, with minimal room ambience. No dialogue, narration, music, or unrelated sound effects.
If native audio is not supported, prioritize the visual action and do not imply that audio has been generated.

## Output preferences
- Compose for a vertical 9:16 short-form video when the tool allows aspect-ratio selection.
- Aim for one complete, understandable cutting action rather than several unrelated cuts.
- Keep the subject visible and centered throughout; do not crop out the blade's contact point or the final reveal.
- Make the first second visually intriguing and the ending visually rewarding.
- Prefer a seamless, polished shot with no unnecessary transitions.

## Negative instructions
Avoid: cartoon or low-quality CGI appearance; blurry or noisy output; shaky camera; rapid cuts; jump cuts; discontinuous blade movement; blade passing through without contact; floating or duplicated knives; extra hands or tools; changing subject identity; inconsistent object geometry; random debris; excessive splatter; messy or chaotic backgrounds; captions, subtitles, watermarks, logos, or UI elements.

Do not depict cutting or injuring people or animals, or include gore, wounds, or bodily harm. The subject must remain an inanimate object or material.

## Final quality check
Before accepting the result, check that:
- The supplied subject remains recognizable.
- The existing knife asset is used consistently.
- The blade visibly contacts and continuously cuts the subject.
- The material reacts convincingly and the cut result is clearly revealed.
- The framing, lighting, and motion feel calm, clean, and satisfying.
- No unwanted text, props, extra tools, or unsafe imagery appear.
