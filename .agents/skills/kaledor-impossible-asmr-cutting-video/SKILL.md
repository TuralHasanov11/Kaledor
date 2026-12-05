---
name: kaledor-impossible-asmr-cutting-video
description: Turn user-provided object or material references into a tailored, ready-to-paste prompt for a satisfying AI ASMR cutting video.
---
# Create a Tailored ASMR Cutting Video Prompt

Turn the object(s) or reference image(s) supplied by the user into a specific, polished prompt for an AI video-generation platform. This skill writes prompts only: do not open, operate, or claim to generate a video in OpenArt or any other platform.

## Understand the reference

- Treat each user-provided image or description as the source of truth. Identify the focal object and describe only visible or explicitly stated features: shape, color, surface, material cues, scale, and distinctive details.
- Preserve the object's identity, silhouette, proportions, and recognizable details. Do not silently replace it with a more conventional or edible object.
- For multiple references, use each for the role the user indicates. If no role is given, make the main object being cut clear and use other images only as relevant visual references; do not combine unrelated objects.
- Infer a fitting cutting response from visible material cues. If the material is unclear, describe its appearance and use a restrained, visually coherent response rather than asserting an unsupported material.
- Make the scene imaginative when the object calls for it, but keep the transformation deliberate and consistent with the reference. An impossible material can behave surrealistically; do not make every object generically turn into food, liquid, crystals, or slime.
- If an essential detail cannot be determined from the reference, use a conservative choice that preserves the object instead of interrupting the task with questions.

## Design the scenario around the object

Before writing, choose details that make this particular cut visually and sonically satisfying:

1. **Cut path:** Choose one clearly visible, achievable path suited to the object's geometry (for example, a clean center slice, a thin end slice, or a deliberate cross-cut). Avoid a generic cut that obscures the subject or its distinctive features.
2. **Material response:** Specify what happens immediately around the blade, based on the reference: resistance, compression, a crisp fracture, a smooth separation, a soft stretch, a layered reveal, or another fitting response. Keep it controlled and coherent.
3. **Reveal:** Decide what the cut exposes or how the separated surfaces look. Only invent an interior when it is a purposeful, plausible or clearly surreal visual choice; do not present invented details as facts from the reference.
4. **Foley:** Match close-up sounds to the chosen material response and time them to contact, the cut, and separation. Avoid generic sound effects that contradict the object.
5. **Framing:** Keep the object and blade-contact point readable, and frame the final result so the viewer can appreciate the texture or reveal.

## Prompt requirements

Write a complete, ready-to-paste prompt in natural language for a video-generation model. Make it specific to the supplied object rather than filling space with generic adjectives.

The main prompt should describe:

- The reference object as the exact subject to preserve, including its visible identifying features.
- A premium, photorealistic macro ASMR look, with a simple complementary background, stable camera, and soft controlled studio lighting.
- One intentional, continuous action: begin on the intact object; bring in one consistent knife from a natural direction; show the blade touch, press into, and cut through the subject in frame; reveal the fitting cut surface or separated pieces; and hold briefly on the result.
- The selected cut path and object-specific material response, including believable contact and continuity. For surreal materials, state the intended stylized behavior clearly.
- Slow, controlled movement; crisp focus on the contact point; and clean, coherent geometry throughout.
- Close, dry, synchronized foley appropriate to the material when audio is supported. Exclude speech, narration, music, and unrelated sounds.
- Vertical 9:16 framing when the user requests it or the target platform supports it and no other aspect ratio is specified.

Use the existing knife reference only if the user supplies or explicitly identifies one. Preserve that knife's design and identity. Otherwise, describe a single simple, realistic knife without naming a platform-specific asset. Do not introduce extra tools or hands.

## Response format

Return the generated content, not an explanation of how to use a video platform. Keep the entire response, including headings and any optional negative or audio prompt, at or below 3,000 characters. Aim comfortably below the limit; count spaces and punctuation. If needed, shorten generic style details first, while preserving the reference-specific object, cut path, material response, and reveal.

### Video prompt
A single cohesive prompt, ready to paste. Refer to the uploaded image(s) as visual reference(s), since the target platform will receive them alongside the prompt. Do not include placeholders for details that are already visible or provided.

### Negative prompt
A concise, optional list of exclusions, useful when the target platform has a separate negative-prompt field.

### Audio prompt
Include only when the target platform accepts a separate audio prompt. Otherwise, keep the sound direction in the video prompt.

Keep the prompt focused. Do not offer multiple scenario concepts unless the user asks for options. Do not claim that a prompt will guarantee a particular model result.

## Exclusions and safety

Exclude cartoonish or low-quality CGI, blur, noise, shaky camera, rapid edits, jump cuts, off-screen cuts, discontinuous blade movement, blade/object intersections without contact, floating or duplicated knives, warping or changing knife design, unwanted changes to the subject, incoherent geometry, random debris, excessive splatter, clutter, text, captions, logos, watermarks, and UI elements.

The subject must be an inanimate object or material. Never depict cutting or injuring a person or animal, gore, wounds, or bodily harm.
