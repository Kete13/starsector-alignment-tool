# Starsector alignment tool

## Alignment requests

| Request | Hulls | Open editor | Source files |
| --- | ---: | --- | --- |
| His Voice — 21 December 2026 | 43 | [Launch alignment tool](https://kete13.github.io/starsector-alignment-tool/requests/his-voice-2026-12-21/) | [Request folder](requests/his-voice-2026-12-21/) |

The launch links require GitHub Pages to be enabled for the `main` branch, root directory. Alternatively, open the request's `index.html` locally from a complete checkout.

## Usage

Drag cyan weapon markers and orange engine markers. On mobile, use Scroll only to navigate. Save all corrections to export the JSON before leaving.

- **Select:** tap a ring or label (white highlight). Tap again to deselect. A panel opens at the bottom of the screen for the selected marker; tap its title to collapse it.
- **Weapon slot size on the sprite:** each weapon slot is drawn at its real footprint: 20, 28 or 44 sprite pixels across for small, medium or large (the visible width of His Voice's own weapon sprites). Turrets are circles, hardpoints are squares turned to their angle (facing forward when the angle is unknown) with a facing line, hidden mounts are dashed. Colour shows the weapon type (approximate refit colours). The grab area grows with the slot.
- **Hangars:** fighter bay counts are a hull stat (`ship_data.csv`), not a marker. The launch bay slots (type LAUNCH_BAY, hidden mount, where fighters launch from) are shown like other hidden slots, in pink.
- **Weapon slot settings** (in the panel): slot ID, size, type, mount, angle and arc, applied as soon as you change them. Existing slot IDs can't be renamed (saves and variants depend on them); slots you added can, to an ID not used before on that hull. Blank angle or arc keeps the current value. Edited markers show a pink dot; changing a slot back to its original values clears the edit.
- **Engine settings** (in the panel): each engine's flame is drawn from its real `.ship` values (width, length, angle, style). Sliders or typed values for width, length, angle and contrail size, plus style (LOW_TECH, MIDLINE, HIGH_TECH, or CUSTOM with your own flame colour, opacity and contrail colour). Drag the white diamond at the flame tip to set length and angle. Copy to all copies width, length, contrail and style to every engine on the hull and keeps each angle. Flames are drawn under the hull, as in game, so they only show where the sprite is transparent; the selected engine's outline and tip handle stay on top. Hide flames turns the preview off. The selected engine also shows its contrail width as a dashed band. Vanilla style colours in the preview are approximate.
- **Undo** is in the panel as well as the toolbar (and Ctrl+Z). It keeps the same marker selected so the panel stays open.
- **Reset** (in the panel) puts the selected marker's settings, not its position, back to the baseline. **Delete** (in the panel, or the Delete key) removes it. Deleted baseline markers are listed under the status line with a Restore button; Undo also works.
- **Mirror** (switch in the panel, remembered on this browser): every change to the selected marker is also made to its matching marker on the other side of the vertical centre line: moves (flipped left-right), weapon size, type, mount, arc and angle (flipped), engine width, length, contrail, style, colours and angle (flipped), Reset and Delete. The match must be the same kind with the same settings, at or within 5% of the hull width (at least 4 px) of the mirrored position; the closest one wins. The panel names the match (or says no match) and the canvas marks it with a dashed ring. Markers on the centre line have no match. Slot ID renames are not mirrored.
- **Add:** + Engine or + Weapon slot. With a marker of the same kind selected, the new one is placed as a mirror copy across the centre line and copies its settings (engine angle and weapon angle flipped). Otherwise it is placed at the ship centre (new weapon slots start as SMALL ENERGY TURRET). New markers show a green dot and are edited in the panel.
- **Export format (v2):** `{format, notes, hulls:[{name, hullId, w, h, changes, points, deleted}]}`. Each point has `status` (`unchanged`, `moved` or `added`), `edits` (null, or `{field:{from,to}}` for changed size, type, mount, angle or arc of a weapon slot, or width, length, angle, contrailSize, style, engineColor or contrailColor of an engine), engines also carry `engine` (their full parameters), `original` (null when added) and Starsector `location`. Weapons match by `slotId`; baseline engines by `engineIndex` (original array order). New engines carry `styleFrom`; new weapons carry `size`, `type`, `mount`, `angle`, `arc` and an optional mirrored `template`. Drafts autosaved by the earlier move-only editor are restored automatically.

## Adding requests

Each new request gets a distinct dated folder under `requests/`, containing an editor, embedded sprite snapshot, baseline coordinates and provenance. Add a new row to the request table with the direct GitHub Pages launch URL and source folder. Never overwrite previous requests. Use unique draft keys and export filenames. Preserve hull IDs, weapon slot IDs and original engine array order. When applying deletions, retire weapon slot IDs rather than reusing them; append added engines after the existing array. Apply corrections to the source mod only after approval.
