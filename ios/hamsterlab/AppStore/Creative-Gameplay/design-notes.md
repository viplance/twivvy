# HamsterLab App Store creative exports

Prepared 23 November 2026. English (en-US).

- Header-3840x1646.png: 3840 × 1646, opaque RGB PNG.
- Search-Results-3840x2560.png: 3840 × 2560, opaque RGB PNG.

The final gameplay pixels come directly from the existing iPad gameplay capture
`../Media-en-US-iPad-13/02-gameplay-2048x2732.png`, scaled proportionally.
The Header uses a crop of the board, retaining all nine platforms and both homes.
Search Results includes the full capture with HUD and controls.

The built-in image_gen tool created the branding/background concepts. The first
concept changed the screenshot proportions; its entire generated screenshot was
removed from the final Header and replaced with the original board capture.
No generated UI, pipes or characters are present in either final export.
Final assembly and opaque PNG export used native AppKit drawing.

Apple guidance checked:
https://developer.apple.com/app-store/asset-best-practices/
Headers may express a brand, while search creative should make the app's purpose
obvious and can show firsthand gameplay. These are separate from store screenshots.
Use App Store Connect Preview to inspect device-specific clipping before submission.
Both files were verified in App Store Connect on 23 November 2026, attached
to their corresponding Header and Search Results placements, with asset state
PREPARE_FOR_SUBMISSION. This verification did not submit them for review.
The listing remains version 1.0 with existing selected build 6.

## Prompt set

Header concept (built-in image_gen, source screenshot supplied):

Create one App Store product page HEADER image for HamsterLab. Wide landscape aspect ratio exactly 3840:1646. This is an accurate-metadata correction: preserve the supplied actual gameplay screenshot as an unchanged flat rectangular inset, showing its full game board, game HUD and Next round button. Do not repaint, redraw, improve, invent, extend or reinterpret any part of the screenshot, hamster models or pipes. Composition: clean off-white canvas, left third contains tasteful dark slate rounded sans-serif typography 'HamsterLab' and smaller tagline 'Tiny paws. Twisty tubes.' with small teal accent line; right two thirds contains the supplied screenshot scaled proportionally to fit vertically, preserving the original screenshot, no perspective or device bezel. Pale mint and powder blue backdrop only outside screenshot. Polished simple editorial app banner. No illustrated hamsters, no extra characters, no fictional gameplay, no logos except the exact typographic name, no badges, no watermarks. Actual gameplay must be plainly visible and unchanged. Produce opaque PNG.

Search background (built-in image_gen, no screenshot supplied):

Create a clean minimal App Store Search Results BACKGROUND TEMPLATE only for HamsterLab. Aspect ratio 3:2, target 3840x2560. This is a blank composition which will have an ACTUAL GAMEPLAY SCREENSHOT composited onto its right half afterwards, so absolutely do not draw any game UI, hamsters, pipes, devices or screenshots. Off-white background. The left 40% has large dark slate rounded sans-serif name 'HamsterLab', a small teal horizontal accent, and smaller rounded sans-serif tagline on two lines 'Tiny paws.' and 'Twisty tubes.' Soft pale mint flowing shape only at bottom left corner, powder blue shape only at upper right corner. Center and entire right 55% should be plain very pale background with lots of space for the screenshot, no borders. Editorial premium typography, simple airy design. Exact text only as specified. No extra illustration, no fictional gameplay, no badges. Opaque PNG.
