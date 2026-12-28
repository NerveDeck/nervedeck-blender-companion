# NerveDeck add-on for Blender

[![Release build](https://github.com/NerveDeck/nervedeck-blender-companion/actions/workflows/release.yml/badge.svg)](https://github.com/NerveDeck/nervedeck-blender-companion/actions/workflows/release.yml)
[![Release](https://img.shields.io/github/v/release/NerveDeck/nervedeck-blender-companion?display_name=tag)](https://github.com/NerveDeck/nervedeck-blender-companion/releases)
[![Downloads](https://img.shields.io/github/downloads/NerveDeck/nervedeck-blender-companion/total)](https://github.com/NerveDeck/nervedeck-blender-companion/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
[![Stars](https://img.shields.io/github/stars/NerveDeck/nervedeck-blender-companion?style=flat)](https://github.com/NerveDeck/nervedeck-blender-companion/stargazers)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-buy_me_a_coffee-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/codewrath)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub_Sponsors-sponsor-EA4AAA?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/HarshalKudale)

A Blender add-on (extension) that lets the [NerveDeck](https://github.com/NerveDeck/nervedeck) Blender
plugin control Blender through Blender's own Python API, instead of sending keyboard shortcuts.
Turn a dial to scrub the timeline, size the brush or move the selected objects; press a key to
switch workspace, change the viewport shading or render. Keys show live values: the frame, the
brush size, the mode and active object.

Works with Blender 4.2 and newer on Windows, macOS and Linux, and NerveDeck with the companion hub.

## Install

1. In NerveDeck, install the **Blender** plugin (Get Plugins).
2. In Blender: **Edit ▸ Preferences ▸ Get Extensions**, search for **NerveDeck**, *Install*.
   Or download `nervedeck-<version>.zip` from a
   [release](https://github.com/NerveDeck/nervedeck-blender-companion/releases) and use
   **Get Extensions ▸ ⌄ ▸ Install from Disk…**.

That's all: there is no port or password to set. The add-on finds NerveDeck by itself and
reconnects when NerveDeck or Blender restarts. Its preferences (Edit ▸ Preferences ▸ Add-ons ▸
NerveDeck) show whether Blender is linked and let you turn the link off.

## What it does

| NerveDeck action | In Blender |
|---|---|
| Play / Pause | starts or stops timeline playback (the key shows which) |
| Frame (dial) | steps the current frame; drag to go to a frame |
| Jump to Start / End, Previous / Next Keyframe | the scene's (or preview) range ends; keyframes of what is shown |
| Workspace, Workspaces wheel | switches the window's workspace |
| Object Interaction Mode | Object, Edit, Sculpt, Vertex / Weight / Texture Paint, Pose |
| Mode and Object | shows the current mode and active object ("Sculpt · Cube") |
| Viewport Shading | Wireframe, Solid, Material Preview, Rendered, or the next / previous one |
| Overlays, X-Ray | toggles them in the workspace's 3D Viewports |
| Render Image, Render Animation | renders as F12 / Ctrl F12 do, in Blender's render window |
| Save | saves the file (Save As for a file that was never saved) |
| Undo, Redo | Blender's undo history |
| Brush Size, Brush Strength (dials) | the active brush in sculpt and paint modes (unified settings when on) |
| Object Transform (dial) | the selected objects' location, rotation (degrees) or scale on one axis, in Object Mode; one undo step per turn |

Actions go to the Blender you used last when more than one is open.

## Privacy

It connects only to NerveDeck on your own computer and collects nothing: see
[PRIVACY.md](PRIVACY.md).

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md). This is one of the
[NerveDeck companions](https://github.com/NerveDeck/nervedeck-companion); the plugin it talks to is
[`blender`](https://github.com/NerveDeck/nervedeck-plugins/tree/master/blender) in nervedeck-plugins.

## License

GNU GPL 3.0 or later, see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) (versions released before were MIT). The
rest of NerveDeck is AGPL; Blender's extension platform accepts only GPL-3.0-or-later for add-ons.
Contributions go under the [CLA](https://github.com/NerveDeck/.github/blob/master/CLA.md). "NerveDeck" is a
trademark, see [TRADEMARKS](https://github.com/NerveDeck/.github/blob/master/TRADEMARKS.md).
