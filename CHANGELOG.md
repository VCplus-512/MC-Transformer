# MC Transformer changelog

[Player guide](./README.md) · [Report an issue](https://github.com/VCplus-512/MC-Transformer/issues)

## Alpha 7.5

- **7.5** — Mobs recognize your new form when the blue particles fade. Wild adult wolves can hunt you in sheep form.

## Earlier test builds

Alpha 7.5 was our first Modrinth submission. Earlier versions were internal builds.

### Alpha 7 · Scanning, sound and controls

- **7.4.2** — The scan beam and sound now start from your current form, even as a mob or block.
- **7.4.1** — Straightened the settings preview and kept the camera following your gaze as it pulls back.
- **7.4** — Added an in-world preview, an orbit camera and settings for sound and the HUD.
- **7.3** — Moved form status and prompts into a compact panel beside the hotbar.
- **7.2.2** — Added streaks of light across the scan grid and brighter edges on the beam.
- **7.2.1** — Added a scan sound and a fading blue grid that follows the target’s pixels.
- **7.2** — Added a blue sweep across the target as soon as the scan locks on.
- **7.1.6** — Reduced the memory needed to prepare sounds for large forms like the Ender Dragon.
- **7.1.5** — Gave complex transformations more time to prepare and added a fallback for temporary storage.
- **7.1.4** — Fixed scan failures caused by beams linking the Ender Dragon to End Crystals.
- **7.1.3** — Kept private inventory and loot data out of appearance updates sent to other players.
- **7.1.2** — Timed layered scanner sounds and metallic clicks to each transformation.
- **7.1.1** — Added fallback attachment points for panels on models such as armor stands.
- **7.1** — Synced mechanical sounds and bursts of air to moving panels.
- **7.0.1** — Added a developer tool to record panel motion for sound design.
- **7.0** — Set the default keys to V for scanning, Z for switching forms and Y for returning to player form.

### Alpha 6 · More scan targets

- **6.3** — Fixed the vertical offset of forms such as paintings so their base lines up with your feet.
- **6.2** — Preserved openings and textures when rebuilding static shapes from scanned surfaces.
- **6.1** — Extended block scans to capture more rendered details, including text.
- **6.0** — Opened scanning to more entity types and let servers exclude specific targets.

### Alpha 5 · Blocks and complex shapes

- **5.2.4** — Let large transformations use temporary disk space when their motion data exceeds the memory budget.
- **5.2.3** — Aiming at a dragon’s wing now selects the whole dragon.
- **5.2.2** — Fixed boat scans by ignoring the invisible surface that keeps water out.
- **5.2.1** — Let long frame pieces fold at extra joints when they would otherwise stick out.
- **5.2** — Joined tiled faces into solid boxes when all six sides form a closed shape.
- **5.1** — Made beds, doors and double chests scan as a single structure.
- **5.0** — Expanded support for thin models, narrow parts and blocks with extra rendered details.

### Alpha 4 · Mechanical motion

- **4.4** — Fixed missing panel attachments on overlapping parts such as an iron golem’s chest and waist.
- **4.3** — Let parts touching the ground start unfolding before the rest of the frame.
- **4.2** — Based movement timing on the distance each part travels as it turns and folds.
- **4.1** — Linked the folding and unfolding frames to keep panels supported during the handoff.
- **4** — Staggered the closing panels so the shell locks into place in a wave.

### Alpha 1–3 · First transformations

- **3.1** — Kept skin changes from reversing the planned motion between a player and another form.
- **3** — Captured the scanned creature’s own appearance, including colors and visible layers.
- **2** — Cached prepared transformations and reused the same motion in reverse.
- **1 Hotfix 3** — Updated the equipped Morph Gear to show a glowing blue core on your chest.
- **1 Hotfix 2** — Made panels try another compartment when the first one has no room.
- **1 Hotfix 1** — Added a dedicated Creative tab and cleaned up resources when leaving a world.
- **1** — Introduced the craftable Morph Gear, scanning and two-way mechanical transformations.
