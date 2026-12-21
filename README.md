# Starsector alignment tool

## Alignment requests

| Request | Hulls | Open editor | Source files |
| --- | ---: | --- | --- |
| His Voice — 21 December 2026 | 43 | [Launch alignment tool](https://kete13.github.io/starsector-alignment-tool/requests/his-voice-2026-12-21/) | [Request folder](requests/his-voice-2026-12-21/) |

The launch links require GitHub Pages to be enabled for the `main` branch, root directory. Alternatively, open the request's `index.html` locally from a complete checkout.

## Usage

Drag cyan weapon markers and orange engine markers. On mobile, use Scroll only to navigate. Save all corrections to export the JSON before leaving.

- **Select:** tap a ring or label (white highlight). Tap again to deselect.
- **Delete:** select a marker and press Delete selected (or the Delete key). Deleted baseline markers are listed under the status line with a Restore button; Undo also works.
- **Edit a weapon slot:** select a weapon marker and press Edit slot to change its type, size, mount, angle or arc. Existing slot IDs can't be renamed (saves and variants depend on them); slots you added can. Edited slots show a pink dot; changing a slot back to its original values clears the edit.
- **Engine flames:** each engine's flame is drawn from its real `.ship` values (width, length, angle, style), so you can see its size, shape and direction. Select an engine to open the panel at the bottom (tap its title to collapse it): sliders or typed values for width, length, angle and contrail size, plus style (LOW_TECH, MIDLINE, HIGH_TECH, or CUSTOM with your own flame colour, opacity and contrail colour). Drag the white diamond at the flame tip to set length and angle. Copy to all copies width, length, contrail and style to every engine on the hull and keeps each angle. Hide flames turns the preview off. The selected engine also shows its contrail width as a dashed band. Vanilla style colours in the preview are approximate.
- **Add:** + Engine or + Weapon slot. With a marker of the same kind selected, the new one is placed as a mirror copy across the centre line and copies its style (engine) or size, type, mount, angle and arc (weapon). Otherwise it is placed at the ship centre. New weapon slots need a slot ID that is not used, and was never used, on that hull. New markers show a green dot.
- **Export format (v2):** `{format, notes, hulls:[{name, hullId, w, h, changes, points, deleted}]}`. Each point has `status` (`unchanged`, `moved` or `added`), `edits` (null, or `{field:{from,to}}` for changed size, type, mount, angle or arc of a weapon slot, or width, length, angle, contrailSize, style, engineColor or contrailColor of an engine), engines also carry `engine` (their full parameters), `original` (null when added) and Starsector `location`. Weapons match by `slotId`; baseline engines by `engineIndex` (original array order). New engines carry `styleFrom`; new weapons carry `size`, `type`, `mount`, `angle`, `arc` and an optional mirrored `template`. Drafts autosaved by the earlier move-only editor are restored automatically.

## Adding requests

Each new request gets a distinct dated folder under `requests/`, containing an editor, embedded sprite snapshot, baseline coordinates and provenance. Add a new row to the request table with the direct GitHub Pages launch URL and source folder. Never overwrite previous requests. Use unique draft keys and export filenames. Preserve hull IDs, weapon slot IDs and original engine array order. When applying deletions, retire weapon slot IDs rather than reusing them; append added engines after the existing array. Apply corrections to the source mod only after approval.
