# Privacy

The NerveDeck add-on for Blender:

- **collects nothing and sends nothing to the internet.** It has no analytics, no telemetry and no
  crash reporting. Its only connection is to the NerveDeck app on your own computer
  (`127.0.0.1`), so it works with Blender's *Allow Online Access* turned off.
- **reads one file outside Blender:** the connection file NerveDeck writes in its own settings
  folder (`companion-hub.json`: a port number and a token that changes every time NerveDeck
  starts; readable only by your user account).
- **answers only NerveDeck**, which asks it to run Blender actions and to report what its keys
  show: the current mode, the active object's name and transform, the frame, playback, viewport
  shading, overlays, brush size and strength, the open file's name and the list of workspaces.
  That information goes no further than NerveDeck on the same computer.
- **stores only** a random install id in its own extension folder (so NerveDeck can tell your
  Blender apart from another one) and its on/off setting in Blender's preferences.

For NerveDeck itself see the [NerveDeck privacy policy](https://github.com/NerveDeck/nervedeck/blob/master/app/src/legal/privacy.md).
Questions: open an issue at https://github.com/NerveDeck/nervedeck-blender-companion/issues.
