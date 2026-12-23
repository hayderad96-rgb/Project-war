# PROJECT WAR — Game Design Document (GDD)
Version: 0.1 | Status: Prototype planning

## High concept
A single-player, modern military third-person campaign set in a fictional contemporary conflict. The player controls a special-operations soldier investigating a lost reconnaissance team's signal in a war-damaged city.

## Pillars
1. Responsive third-person movement and camera.
2. Readable, tactical combat encounters.
3. A grounded, cinematic modern-war atmosphere.
4. Mission-driven campaign progression.
5. Browser-first accessibility on desktop and mobile.

## First mission
**OPERATION: LOST SIGNAL**

Premise: A special-operations soldier enters a fictional damaged urban district to locate a reconnaissance team that has stopped transmitting.

Mission beats:
1. Insertion at the edge of the district.
2. Navigate the training/urban zone.
3. Clear a contained hostile encounter.
4. Reach the signal marker.
5. Trigger mission completion and reveal the next story beat.

## Prototype 0.1 acceptance criteria
- Runs in a modern browser through a local or hosted web server.
- Third-person player placeholder is visible.
- Camera follows player movement.
- Desktop movement and shooting work.
- Touch movement and basic action buttons are present.
- Training targets can be hit.
- HUD shows health and ammunition.

## Technical direction
- Three.js for 3D rendering.
- TypeScript is recommended for the production codebase; this first prototype is a single HTML module for fast iteration.
- Rapier may be introduced for robust collision and physics.
- Blender/GLB assets for production character, weapons, buildings, and props.
- Backend and accounts are deferred; first release is single-player.

## Production roadmap
1. Prototype: movement, camera, test district.
2. Combat: aiming, weapon handling, hit feedback, damage and reload.
3. AI: perception, search, cover selection, squad coordination.
4. Mission framework: objectives, checkpoints, fail/success states.
5. Art/audio: production assets, animation, lighting, soundscape.
6. Campaign: story scenes, mission progression, save data.
7. Optimization and launch: responsive quality tiers, browser testing, hosting.

## Quality and performance goals
Target 60 FPS on capable desktop devices and 30+ FPS on supported mobile devices, subject to hardware and browser. Use adaptive resolution, asset compression, level-of-detail, instancing, and staged loading as the project grows.
