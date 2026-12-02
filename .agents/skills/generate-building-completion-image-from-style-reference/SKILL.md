---
name: generate-building-completion-image-from-style-reference
description: Generate a photorealistic completed version of an unfinished building by preserving its structure and applying the architectural style of a separate example building image.
---

## Inputs

Use exactly two uploaded reference images, in this order:

1. **ORIGINAL BUILDING UNDER CONSTRUCTION:** The building that must be completed. This image is the authoritative reference for the building's identity, location, structural form, dimensions, and camera view.
2. **ARCHITECTURAL STYLE REFERENCE:** A separate completed house, apartment building, or other building whose architectural appearance the user wants to borrow. This image is the authoritative reference for the desired architectural style and visual language only.

The user wants the original building to be completed in a style similar to the example. Do not treat the second image as a replacement building or copy its exact design.

## Objective

Generate ONE photorealistic image showing the original building fully completed, as though it had been designed and finished using the architectural style of the example building.

The result must look like a plausible, professionally designed and constructed real building. It should feel like the same building from the first image after completion—not a different building placed in the same scene.

## Reference-image responsibilities

### Image 1 — Preserve the original building

Carefully inspect the unfinished building and retain its defining structural characteristics:

- Exact building location, footprint, orientation, and relationship to the site.
- Existing overall massing, silhouette, number of storeys, floor heights, and major structural proportions.
- Position and proportions of the main structural elements, including columns, slabs, load-bearing walls, balconies, and roof structure where visible.
- Existing window, door, and other façade opening positions and dimensions wherever the construction state makes them identifiable.
- Building scale and its relationship to the street, neighboring buildings, terrain, and other surroundings.
- The original image's camera position, viewing angle, perspective, focal-length appearance, framing, and aspect ratio.

Treat visible structural evidence as authoritative. Do not add floors, remove floors, widen the footprint, arbitrarily reshape the building, move it on the site, or redesign its structural layout just to imitate the example.

If some unfinished areas obscure the intended final detail, complete them conservatively in a way that is consistent with the visible structure and the requested style. Do not invent elaborate additions that conflict with the building's apparent construction.

### Image 2 — Extract the architectural style

Analyze the example building and identify its transferable design characteristics, such as:

- Overall architectural language and design era.
- Façade composition, visual rhythm, and degree of ornamentation.
- Exterior materials, cladding, masonry, stone, concrete, timber, metal, and glass treatments.
- Main and accent color palette.
- Window frame style, glazing appearance, and façade detailing.
- Balcony, terrace, railing, parapet, and entrance treatments.
- Roof finish and roof detailing, only where compatible with the original building's existing structure.
- Lighting fixtures and exterior architectural lighting.
- Characteristic trim, textures, patterns, and decorative details.

Apply these style characteristics to the original building in a coherent way. Adapt them to the original building's geometry rather than forcing the example building's geometry onto it.

Do not copy the example building's exact footprint, number of floors, room arrangement, window locations, camera view, landscaping, neighboring structures, or site. Do not reproduce distinctive signage, logos, house numbers, or text from the example.

## Design and construction realism

Create a complete and believable architectural design:

- Finish all visible unfinished structural surfaces with suitable façade materials.
- Add windows, doors, frames, balcony finishes, railings, roof finishes, and entrance details consistent with both the visible structure and the reference style.
- Make all materials meet cleanly at corners, edges, joints, openings, and transitions.
- Keep window and door dimensions plausible and aligned with the building's structural openings.
- Ensure balconies, canopies, roof elements, and façade projections have believable support and attachment.
- Use realistic material thickness, scale, texture, reflections, weathering, and construction detailing.
- Maintain coherent proportions and a consistent design across every visible side of the building.
- Make the result look finished, maintained, and ready for occupancy. Do not leave exposed rebar, raw unfinished concrete, temporary supports, construction debris, scaffolding, or unfinished façade sections unless they are clearly part of the intended permanent design.

Do not introduce structurally implausible cantilevers, unsupported floors, impossible roof forms, floating elements, malformed windows, duplicated architectural features, or decorative details that conflict with the building's construction.

## Scene and camera continuity

The original construction image is the authority for the scene. Preserve the surrounding environment as closely as possible, including neighboring buildings, roads, sidewalks, fences, trees, terrain, and visible site boundaries.

Remove temporary construction clutter only where it would no longer be present after completion, such as scaffolding, temporary barriers, piles of materials, and construction machinery. Replace disturbed ground only as appropriate for a realistic finished site. Do not redesign the entire street or surrounding neighborhood.

Keep the camera completely fixed to the original image. Do not change the viewpoint, crop, zoom, lens appearance, horizon, perspective, or composition. The completed building must occupy the same position and maintain the same apparent scale in the frame.

Match the original scene's lighting direction and general time of day unless a small adjustment is necessary to make the completed materials look natural. Shadows and reflections must remain physically plausible.

## Quality requirements

Photorealistic architectural photography, high detail, realistic construction materials, accurate perspective, natural lighting, physically plausible shadows and reflections, professional architectural visualization that looks like a real photograph.

Avoid:
- Cartoon, illustration, miniature, toy-like, or obviously CGI appearance.
- Excessive gloss, artificial saturation, or fantasy styling unless the style reference genuinely calls for it.
- Warped or melted building geometry.
- Inconsistent floor heights, misaligned windows, irregular façade grids, and duplicated balconies.
- Unrequested changes to the site, neighboring buildings, or camera position.
- Text, captions, watermarks, logos, or invented signage.

## Final instruction

Generate a single completed-building image. Image 1 determines WHAT building is being completed and HOW it is positioned and structured. Image 2 determines the architectural STYLE to apply. Preserve the original building's recognizable structure and scene while translating the reference style into a realistic, coherent finished design.
