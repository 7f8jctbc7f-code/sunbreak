# Sunbreak • Cape Meridian

[Play in your browser](https://7f8jctbc7f-code.github.io/sunbreak/)

Race a Yangwang U9 Xtreme on a fictional 3.32 km circuit inspired by South Africa’s Eastern Cape. This is an independent fan-made game.

![Online duel starting grid](Sunbreak-Online.jpg)

## Online duel
1. Open Online Duel and choose Host Race. Copy the invite link and privately send it to one friend. Stay on the page.
2. Your friend opens the link in a modern browser on another device and selects Join Race. They can also paste the full link into Online Duel.
3. Both drivers select Ready. Accelerate on GO. Cars can pass through each other. Each trip beyond the track limits adds three seconds. The fastest adjusted time wins.
4. After the first finish the other driver has 60 seconds to finish, within a six-minute race limit. Choose Rematch on both devices for another race. Press P or Esc twice to leave. Online races cannot pause or restart individually. They never change solo records.

Play with someone you trust. Anyone with your invite can join an open room. The link contains a random key in its fragment. Encrypted session setup uses the [public EMQX test broker](https://www.emqx.com/en/mqtt/public-mqtt5-broker). Race updates use a direct WebRTC data channel where available, with encrypted, lower-frequency relay updates otherwise. A direct connection can reveal your network address to the other driver. Network providers can see connection metadata. This experimental service may be unavailable or blocked, particularly on networks blocking WebSocket port 8084. If a room fails, try another network and create a new invite. Each browser handles its own physics and timing. This mode is for friendly races.

## Solo and controls
Start Time Trial begins a solo run. Stay on the circuit through all 30 gates to save a valid lap and ghost locally in this browser. Use W or up to accelerate, S or down to brake, and A/D or left/right to steer. Press C for cockpit, hold V for front view, M for music, P or Esc to pause solo, R to restart solo. Xbox-compatible controllers use the left stick, RT, LT, Y, Menu and X respectively for steering, acceleration, braking, camera, menu and restart. Select a local music file from the title screen for this session. Audio stays on your device. Touch controls work best in landscape.

Use Settings to change Low, Balanced or High detail, render scale, blur, ghost, camera, audio and the FPS counter. Try Low and a smaller render scale on slower devices.

## Download and run
[Download the game ZIP](https://7f8jctbc7f-code.github.io/sunbreak/download.html) and extract all files. On Windows double-click Play Sunbreak.cmd, or open index.html in a WebGL 2 browser such as Microsoft Edge. Solo play works offline. Online Duel needs internet access. Keep the five texture scripts alongside index.html. The page contains the unminified game source and shaders. No package install or build server is needed.
