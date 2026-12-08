# FGA — The World Around the Case

Standalone comic viewer for the FGA-15/FGA-16 narrative layer.

Open `index.html` in a browser or serve this directory as static files. Select a path, case and opening/closing sequence from the catalogue. The viewer crops the supplied 2×3 comic sheets into individual vignettes.

Interaction contract:

- one mouse click or ordinary key press advances exactly one complete vignette;
- `Escape` skips the selected comic;
- `Replay comic` starts the selected sequence again at vignette 1;
- the artwork keeps its embedded dialogue; the viewer does not add a duplicate speech layer.

The images under `assets/comics/` are the composite comic sheets used by the local FGA game, copied here so this demo remains independent of the application backend.
