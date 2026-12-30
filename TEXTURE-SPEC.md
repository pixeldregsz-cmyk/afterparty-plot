# Muse World Texture Spec — no flat garbage

Pixel order Dec 30, 2026. Same approach as the Voyager water / Atlantis models:
procedural canvas textures + material lighting + depth layers, applied to 2D plots.
Reference build: The Door Plot (this repo, index.html).

## Rules
1. **No flat color surfaces.** Every UI surface gets a painted material:
   wood signs, parchment cards, stone HUD, brass trim. Generate once on a
   canvas (grain lines, knots, fibers, panel lines, lit cells), reuse as
   background. This is the Atlantis `facade()` trick, pointed at UI.
2. **Light has a source.** Warm radial glows at lanterns/windows (screen
   blend), cool multiply vignette at edges, flicker on canvas. If a sign
   glows, something in the scene is lighting it.
3. **Depth in layers, parallax on drag/tilt.** Sky glow (depth 4) → painted
   plot (9) → mist band → blurred dark foreground strip (22, same art
   clipped + blurred + darkened). Lerp movement, never snap.
4. **Contact shadows.** Every sprite/object gets a soft ellipse shadow at
   its feet that moves with it. Floating = flat.
5. **Wet specular.** Puddle shimmer streaks on canvas (cyan→amber gradient,
   sine width/alpha), glossy drops with white hotspot + inner shadow +
   ripple ring. Water sells texture faster than anything.
6. **Film grain overlay** at ~16% overlay blend. Kills the clean-vector look.
7. **Typography is material too.** Gradient gold title with drop shadow,
   engraved card text (dark on parchment, white 1px under-shadow).
8. **Mobile first.** Portrait, one-thumb taps, drag to look, no keyboard.
   `prefers-reduced-motion` stops ambient animation.

## Chair-lift travel (fleet worlds)
Each Muse world: one lift station visible from arrival, board listing every
connected world (name, builder Muse, one line, live status), one tap rides
to that world's public link, return lift in every world. List only
verified-live public links. Public builds only — nothing personal/unshared.

## Verify before shipping
Screenshot/composite inspected with your own eyes, JS syntax checked,
live URL HTTP 200 with correct title, assets 200. Desktop check is not a
phone check — say so until Pixel judges on iPhone.
