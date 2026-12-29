# Three.js game art and combat feedback

[中文原文](master.md) · [Gallery](../gallery/README.md) · [Gameplay recordings](../films/README.md)

Copy the brief below into a coding assistant with access to your own Three.js project. Replace the examples with events your game already has.

```text
Act as the technical artist, character modeler, animator and VFX lead for an existing Three.js game. Improve how it looks and feels in the player's camera. Start by recording the current build. Preserve gameplay, timing, hit detection, loot odds, equipment and saves.

1. Characters and monsters
Use believable proportions, bone placement and joint limits. Give every enemy a distinct silhouette, weapon and posture. Build armor, faces, hair, weapons and cloth in layers. Separate metal, leather, fabric and jade through shape and material response. Use Chinese motifs such as animal masks, gilded edges, paper talismans, ink strokes and cloud patterns where they help the silhouette. Budget for both close views and crowds.

2. Rigging and motion
Map weight transfer, support, flight and recovery. Blend constrained feet during stance with hip-driven swing. Check foot sliding, clipping, knee direction and abrupt changes when a move is interrupted. Let the pelvis and chest counter-rotate. Stabilize the head and add follow-through to shoulders, sleeves, capes and weapons. Test running, stopping, slashing, casting and rolling. Study references you have permission to use.

3. Real-time effects
Connect anticipation, release, impact, spread and fade to actual gameplay events. Use geometry, trails, shaders, lighting and particles selectively. A scarlet dragon follows the warrior's blade. A violet bolt pierces a Big Dipper seal above the target. On every third breath, a white qilin releases silver ink flames and a spirit silhouette. A golden dragon coils around a protected hero and leaves when the shield breaks. Keep threats and targets readable.

4. Hit reactions and death
Read confirmed damage, direction, severity and element. Make light hits, heavy hits, critical hits, ice, lightning and fire distinguishable. Use recoil, sparks and moving plates in proportion to the hit. Let small enemies clear quickly. A boss loses balance, kneels, drops its weapons and releases spirits. Preserve the timing of the killing blow and the transition to loot.

5. Loot
Scale the signal to item quality. Reserve the full dragon for items satisfying all three top-tier conditions. Use visible item geometry, a golden column, violet accents, a cloud seal and ground reflections. Keep a smaller marker after the dragon fades. Separate labels, protect danger cues and remove the effect on successful pickup.

6. Team workflow
When parallel agents are available, assign independent ownership of models, motion, materials, effects, loot, performance and gameplay capture. Agree on timing, anchors and file ownership first. The lead integrates and reproduces the result independently. If working alone, perform those reviews in sequence.

7. Visual acceptance
Run the actual game. Capture before and after with the same character, gear, random seed, inputs and camera. Inspect front, side, back and gameplay views. Check clipping, motion discontinuities, occlusion, frame time, resource cleanup and save compatibility. Reproduce defects, adjust, rerun and check an unseen route. Report anything you could not verify.

Deliver an editable implementation, paired screenshots, real gameplay footage and a performance report. Do not claim visual success without reviewing the rendered result.
```
