# Changelog

## Unreleased

- His Voice request: added the 15 launch bay (hangar) slots that were missing from the baseline (Seraph, Canticle, Heron HV and Sepulchral, Legion Sepulchral); every weapon slot in the mod is now in the editor. Heron (Sepulchral)'s system slot uses its corrected ID `WS 010 SYSTEM` (His-Voice PR #2). Drafts saved before this still load: new baseline slots start unchanged, and added slots that clash with a new marker ID or slot ID are renamed.

- His Voice editor: weapon slots drawn at real size (20/28/44 px for small/medium/large), shaped by mount and coloured by type; engine flames drawn under the hull; Undo button in the panel (keeps the selection) and Ctrl+Z; typing a value and then tapping Undo no longer needs two taps.

- His Voice editor: weapon slot settings, Reset and Delete moved into the bottom panel with the engine settings (Edit slot and Delete selected buttons and the weapon pop-up form removed; + Weapon slot places the slot straight away). New Mirror switch applies every change to the matching slot on the other side.

- His Voice editor: select, delete and restore engines and weapon slots; add engines and weapon slots (mirrored from the selected marker or at the ship centre). Export format v2 lists added and deleted markers per hull; earlier autosaved drafts still load.
- His Voice editor: Edit slot changes a selected weapon slot's type, size, mount, angle or arc; exported as `edits` per point.
- His Voice editor: engine flame preview from the mod's engine slot values, with controls for width, length, angle, contrail size, style and custom colours; drag the flame tip to set length and angle. Engine data snapshot in `hv-engine-data.js`.

- Project created.
