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
- **Add:** + Engine or + Weapon slot. With a marker of the same kind selected, the new one is placed as a mirror copy across the centre line and copies its style (engine) or size, type, mount, angle and arc (weapon). Otherwise it is placed at the ship centre. New weapon slots need a slot ID that is not used, and was never used, on that hull. New markers show a green dot.
- **Export format (v2):** `{format, notes, hulls:[{name, hullId, w, h, changes, points, deleted}]}`. Each point has `status` (`unchanged`, `moved` or `added`), `edits` (null, or `{field:{from,to}}` for changed size, type, mount, angle or arc), `original` (null when added) and Starsector `location`. Weapons match by `slotId`; baseline engines by `engineIndex` (original array order). New engines carry `styleFrom`; new weapons carry `size`, `type`, `mount`, `angle`, `arc` and an optional mirrored `template`. Drafts autosaved by the earlier move-only editor are restored automatically.

## Adding requests

Each new request gets a distinct dated folder under `requests/`, containing an editor, embedded sprite snapshot, baseline coordinates and provenance. Add a new row to the request table with the direct GitHub Pages launch URL and source folder. Never overwrite previous requests. Use unique draft keys and export filenames. Preserve hull IDs, weapon slot IDs and original engine array order. When applying deletions, retire weapon slot IDs rather than reusing them; append added engines after the existing array. Apply corrections to the source mod only after approval.
