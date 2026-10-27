# Current plan

## Objective

Maintain the published homepage. The Skills emphasis/opening-label update and the one-off desktop export of the full 0–3 Gyr stream animation are complete.

## Milestones

- [x] Recover synchronized repository context and identify project links.
- [x] Add semantic emphasis and links while preserving all four Skills entries and their prose.
- [x] Limit desktop core labels to the first 100 Myr, fading between 40 and 100 Myr.
- [x] Validate build, markup and opening/later label states in the browser.
- [x] Publish and verify live HTML and renderer (8ce9e5c).
- [x] Export the full 0–3 Gyr scene to /Users/island/Desktop/stellar-stream_0-3Gyr.gif; validate its 1,251 frames/62.55-second duration and remove the temporary exporter and all intermediate files.

## Outstanding issues

- Preserve the six streams, common leading/trailing colors, 0 Gyr start, 48 Myr/s loop, single-row GIF gallery and footer.
- Existing untracked .DS_Store is left untouched.

## Validation criteria

- Four detailed Skills items remain, with bold keywords and named project/facility anchors.
- Desktop labels show at zero and disappear by 100 Myr; later playback is free of type/mass labels.
- Production-safe build, JS syntax, focused browser and generated-markup checks pass.
- Deployment verified and recorded in WORKLOG and git history.
- One-off GIF fully decodes, includes both endpoints, loops, and leaves no temporary export code or frames in the checkout.

## Next recommended steps

1. Continue user-directed refinements in the canonical checkout.
