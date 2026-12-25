# Changelog

## 1.0.1

- The add-on is now licensed under GPL-3.0-or-later (it was MIT), the licence Blender Extensions accepts.
- The maintainer entry points to the project on GitHub.

## 1.0.0

- First release, for Blender 4.2 and newer on Windows, macOS and Linux.
- Links Blender to NerveDeck's companion hub on `127.0.0.1` (no port to set, no password: the
  connection details come from NerveDeck's own discovery file) and runs the NerveDeck `blender`
  plugin's actions with Blender's Python API: play / pause, frame dial, jump to start / end /
  keyframes, workspaces, viewport shading, overlays, X-ray, render image / animation, save,
  undo / redo, interaction mode, brush size and strength dials, and the selected objects'
  location / rotation / scale on a dial (one undo step per turn).
- Sends the current mode, active object, frame, playback, shading, overlays, brush and transform
  to NerveDeck, so keys show live values.
