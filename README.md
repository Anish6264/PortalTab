# PortalTab (2-Window Edition)

A two-window physics sandbox in vanilla HTML, CSS and JavaScript. Flick a ball and it travels between two browser windows placed side by side.

**Live site:** https://portaltab-inky.vercel.app/

## Screen Recording

https://github.com/user-attachments/assets/8eb2cc97-500a-44f5-beea-931666954621




## Setup
1. Open the live site in one browser window.
2. Open the same URL in a second window of the same browser and profile (not incognito vs normal).
3. Snap the windows side by side (for example Win + Left / Right, or drag them to each half of the screen).
4. Within about a second, both HUDs show "Connected" and the touching edges glow.
5. Drag the ball and release to flick it toward the glowing edge.
6. Close one window: within 1.5 seconds the other edge turns back into a solid wall.
7. If the ball gets lost, press Reset / Spawn ball.

## How it works
- **Peer discovery:** each window has a `crypto.randomUUID()` id and sends `hello`, then `bounds` every 400 ms, on resize and whenever it detects a move (`screenX`, `screenY`, size).
- **Shared coordinates:** `myBounds()` returns the viewport's position on the desktop: `x = screenX`, `y = screenY + (outerHeight - innerHeight)`.
- **Portals:** `computePortals()` finds a peer whose edge is within 60 px of mine and that shares at least 40 px of vertical span. The glow strip covers only the shared span.
- **Heartbeat:** every `bounds` message doubles as a heartbeat. A peer not heard from for 1500 ms is removed, so its portal reverts to a wall. A closing window also sends `bye` from `beforeunload` / `pagehide`.
- **Physics:** `requestAnimationFrame` with delta time (capped at 50 ms), wall bounces with 0.95 restitution and light drag.

## Questions
**Q1: what is sent when the ball crosses, and how is a lower Window B handled?**
`handoff()` sends:
`{ type: 'handoff', id: <uuid>, from: <my id>, to: <peer id>, ball: { x, y, vx, vy } }`
`vx` and `vy` are sent unchanged, so speed and angle are preserved. The y alignment is in `handoff()`:
`gy = me.y + ball.y` converts the ball's y to desktop space (`me.y` already includes the chrome offset). Then `ny = clamp(gy - p.y, R, p.height - R)` converts it into Window B's own viewport. If B is 100 px lower, the ball arrives 100 px higher in B's coordinates, so it lines up on screen. `nx` is set the same way from `gx - p.x`, clamped to the edge.

**Q2: the exact frame the ball hits the portal edge, and avoiding duplicates?**
In `step()`, the ball moves, then if `vx > 0`, a right portal is open (`open()` checks the ball's desktop y falls inside the shared span) and `ball.x >= innerWidth`, it calls `handoff()`. That call does four things in the same frame:
1. Sets `ball.active = false`, so `step()` returns immediately on every later frame and cannot send again.
2. Stores `pending` with a timer, so only one handoff is in flight.
3. Sends the single `handoff` message.
4. The receiver replies with `ack` and remembers the handoff `id` in `seenHandoffs`, so a repeated message can never create a second ball.

If no `ack` arrives within 600 ms (the neighbour closed), `rollback()` gives the ball back and bounces it off the wall. The direction check (`vx > 0` for right, `vx < 0` for left) also stops the ball bouncing straight back through the portal it just arrived from.

## Notes
- Test on the deployed site or a local server in two real browser windows. Embedded previews (iframes) report the wrong window size.
- Window chrome offset assumes toolbars on top. The 60 px gap tolerance covers invisible window borders.
- Vertical and 3+ window handoff are not implemented.
- Auto mode has a fallback: if window positions are unavailable (HUD shows `[fallback pairing]`), the windows are paired by id. If the sides are reversed, press Swap sides in either window.
- If the browser cannot report window positions (for example Linux Wayland, or page zoom not at 100%), set Link mode to "I am the LEFT window" in one window and "I am the RIGHT window" in the other. The HUD debug line shows the measured positions.

## Run locally
Open `index.html` through any local server or directly in two windows. No build step.
