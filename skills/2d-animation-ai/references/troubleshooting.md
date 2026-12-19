# When something breaks (step 8)

| What the user sees | Cause | Fix |
|---|---|---|
| The face changes between shots | No sheet, or a busy sheet | Three-panel sheet, grey background, one face |
| It starts looking 3D or glossy | Smooth airbrushed gradients or glossy shading on the sheet (watercolor washes are fine) | Clean the sheet in GPT Image; keep the ANIMATION RULES block |
| Texture crawls, flickers or boils (watercolor, paint, pencil styles) | The model redraws the texture every frame | Add the textured-styles line from motion-by-style.md; keep holds long; check the sheet's texture is even |
| The camera orbits the character | No camera instruction | One explicit camera move per shot |
| Motion is smooth and floaty (limited styles: TV, graphic) | The style's motion was not researched | Research how the style moves; on twos with held poses that snap |
| Motion is stiff, robotic or linear (full-animation styles: classic Disney) | Rules for a limited style were used, or no arcs asked for | Ask for anticipation, arcs, slow-in/slow-out, squash and stretch, follow-through |
| Hair and clothes stop dead with the body | No follow-through asked for | Add follow-through and overlapping action to the rules block |
| Background people melt | They have no sheets | A sheet for everyone clearly visible |
| The prop changes shape | No prop sheet | Add a prop sheet as an element |

## Cost guidance

- Seedance video: about 150 credits. Sheet: 5 to 6 credits. Fix problems on the sheets.
- Always generate in draft mode first; upscale only the takes that are kept.
- Run several versions per scene and cut the best few seconds from each in the edit.

## Diagnosing

1. Ask which shot and second the problem appears in, and whether the sheets attached as elements.
2. Match the symptom to the table.
3. If the fix is a prompt change, give the full rewritten prompt, not only the diff.
4. If the fix is a sheet change, give the "edit the master sheet" prompt with one change.
