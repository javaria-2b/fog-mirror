# 🪞 Fog Mirror: make your own

Your webcam becomes a mirror. Fog it up, then write on the glass with your finger in the air. You can even blow on it to fog it.

## How to get your own
1. Open Claude (claude.ai or Claude Code).
2. Copy the **whole prompt** below and paste it in.
3. Wait for Claude to build it, then download the project (unzip it if it's a zip).
4. Ask Claude: "How do I run this on my computer?"

That's it, you have your own Fog Mirror ✨

## The prompt

```text
Build me a "Fog Mirror" web app: my webcam is a mirror, I can fog it up, and I write on the fog with my finger in the air.

SETUP
- Plain HTML, CSS and JavaScript that runs on localhost in Chrome or Edge (camera and mic need this).
- Use Google's MediaPipe for hand and face tracking. Keep all video and audio processing in the browser.
- Give me simple steps to run it.

THE MIRROR
- Show my mirrored webcam full screen.
- The mirror starts clear. A "Fog up" button (F) fogs it smoothly over about a second.
- Writing wipes the fog away to show a clear reflection.
- Fog never returns on its own. My writing stays until I wipe it or press Fog up again.
- A "Wipe" button (W) clears the whole mirror.
- Add water drips that sometimes run down from the lines.

WRITING
- Point one finger to write, two fingers to lift the pen, open palm to wipe an area. Both hands should work.
- Add a "Pinch" mode as an option: thumb and index together to write.
- Mouse and touch should work too.
- Offer three brush sizes: Thin, Finger, Palm.

SMOOTHNESS (very important)
- "Elastic pen": the line follows the finger as if pulled on a short string, so hand shake is ignored.
- Draw Catmull-Rom curves using evenly spaced soft dots.
- Ask the camera for 60 fps.
- Add a "Smooth" slider to trade steadiness for speed.

BLOW TO FOG
- A "Blow" on/off switch. When I blow, fog forms in front of my mouth and spreads the longer I blow.
- With a mic: measure room noise for 1.5 seconds first, then react only to sound well above it. Blowing into a laptop mic is mostly low rumble, not a flat hiss. Ignore voice (it has pitch) and steady noise like fans. Use the face only to position the fog.
- Without a mic: detect a held lip pucker, compared with my resting mouth.
- No breath fog while I'm drawing.
- Add Soft / Mid / Hard sensitivity (Soft = gentlest breath works) and a small debug panel showing what the mic and face tracking detect.

SAVE
- A "Save" button (S) downloads a PNG of the mirror: reflection, fog and drawing.

Make it look polished, test it, and tell me what you couldn't test without a real camera and mic.
```
