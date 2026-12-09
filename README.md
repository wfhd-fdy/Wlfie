Eye - Crimson

A single-file HTML/JavaScript animation of a crimson, ASCII-style 3D eye, shown inside a mock code editor and terminal window.

Files

• crimson_eye.html: the whole project (HTML, CSS, and JavaScript in one file, no dependencies).

Running it

Open crimson_eye.html in any modern browser. No build step or server is needed. The layout is designed for a 576×1024 (portrait) frame and scales to fit the window automatically.

What it shows

• Eye: a spherical eye drawn on a canvas as a grid of text glyphs, with red radial iris striations, a breathing pupil, a black limbal ring, and veined sclera.
• Blinks: the eye blinks about every 3 seconds.
• Gaze: the eye wanders randomly. Moving the mouse or touching the canvas steers the gaze for about 2.5 seconds before it wanders again.
• Glitch: occasional horizontal row shifts simulate signal distortion.
• Editor and terminal: a decorative code panel and a terminal panel with a live readout of gaze and pupil values.

Structure

• #frame: the 576×1024 layout container, scaled to the viewport.
• <canvas id="eye">: the eye renderer. Each frame draws a grid of cells (4×5 px), choosing a glyph from the ramp " .:-=+*#%@" based on shading.
• render(t): computes the eye for one frame.
• update(now): drives animation state (gaze, pupil, blink, glitch) and calls render.
• S: the shared animation state object.

Tuning

Common constants you can change:

Constant	Location	Effect
CW, CH, FONT	canvas setup	glyph cell size and font size (resolution of the texture)
RAMP	canvas setup	glyph set, from darkest to brightest
R * 0.44	render	eyeball width
ri = R * 0.47	render	iris radius
S.nextBlink interval	update	blink frequency
Math.random() < 0.02	update	glitch frequency

Notes

• This is an original procedural recreation. It is not a pixel-exact copy of any source video.
• The page makes no network requests and stores no data.
