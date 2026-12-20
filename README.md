# One More Time

A movable picture book about Nell, a ridiculous dance, and three words that change with age.

[Play on GitHub Pages](https://lasseastrup.github.io/gamejam-book-astra/). To test locally, serve the repository with `python3 -m http.server 8000` and open http://localhost:8000 in landscape. Keep the art directory alongside index.html.

- Drag or tap the cover. A folded corner appears when you solve the moment. Drag or tap it to turn the page. Drag the tabletop to change the camera angle.
- Pull the red tabs down or tap them. Spin the green wheels, or tap to advance a notch.
- Try turning back the years on the staircase. At the bedside, dance twice.
- The speaker switches sound and speech on or off. Captions remain visible.
- Tab and Enter operate the controls from a keyboard.

The game uses custom WebP illustration sheets in `art/`, SVG details and a software 3D renderer in `index.html`. The paper hinges use constrained motion. The renderer projects the folded prints onto both faces of a bending leaf and approximates rough paper and metallic foil with a GGX lighting model. There is no general collision solver. Narration uses browser speech synthesis. Available voices, network requirements for speech and pronunciation vary by device. Without a voice the story runs with timed captions. No analytics, accounts, or saved progress.
