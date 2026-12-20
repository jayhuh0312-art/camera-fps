# CAMERA FPS

A mobile-first browser camera / augmented-reality UI prototype.

## Run

Deploy this repository with Cloudflare Pages, or serve `index.html` from an HTTPS static host. Camera access requires HTTPS (or localhost during development) and browser permission. Open on a phone and rotate to landscape before starting the camera.

## Included

- Home screen with create-room / enter-room-code UI
- Crosshair style and color preferences saved on the device
- Rear-camera preview via `getUserMedia`
- Landscape orientation prompt during gameplay
- HUD mockup: ammo, health, transparent-outline controls, zoom and reload animation
- Decorative virtual rifle/hand illustration and firing flash/recoil effect

## Prototype limitations

Room codes and lobby membership are local UI demonstrations only; no cross-device networking or authoritative multiplayer server is connected yet. The fire control only plays a visual effect. This prototype does not detect, target, or apply damage to real people. Camera video stays in the browser and is not uploaded by this page.
