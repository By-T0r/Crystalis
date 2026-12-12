# Crystalis

Crystalis fixes two visual glitches in **Final Fantasy XI** when you play above native resolution with Vulkan in [PCSX2 Reliquary](https://github.com/DiscoStarslayer/pcsx2-reliquary). It replaces one shader. Your game files stay untouched.

## Before and after

**Command menu at 4x.** Look down the middle of the buttons. The vertical line cuts through all six on the left.

![The original menu has a vertical seam through each button. The corrected menu on the right has smooth buttons.](screenshots/menu.png)

Crystalis also removes stray vertical strokes beside letters in chat and other interface text.

## Compatibility

- **Windows** · Tested with Vulkan on PCSX2 Reliquary v1.10.0 using the US Vana’diel Collection 2008. Other discs have not been tested. The shader does not check the disc ID.
- **Linux and macOS** · Untested. macOS requires a Vulkan build. Metal is unsupported.
- **Other renderers** · The fix only runs in Vulkan. It has no effect at native resolution.

## Installation

1. Close Reliquary. Use a separate copy if you play other games. Every game in that copy shares the shader.
2. Download the ZIP for your platform from the **Releases** section. Open `README-FIRST.txt` and check the original shader’s SHA-256. Stop if it differs from the listed values.
3. Back up the original `tfx.glsl` outside the emulator folder. Follow the platform instructions to replace it with `resources/shaders/vulkan/tfx.glsl` from the ZIP. On macOS, use a separate source build. Leave signed apps intact.
4. Launch Reliquary, select Vulkan and try 2x internal resolution. Open the command menu and check the chat text.

To undo the change, close Reliquary and restore the original shader or switch back to your unmodified copy.

## How it works

At higher resolutions, texture filtering can pick up pixels from the next character or button edge. Crystalis checks for the matching FFXI textures and limits sampling at those edges. The round number buttons in Window Settings keep their original appearance.

## Credits and license

Crystalis is an independent community project. The shader is based on the PCSX2 Dev Team’s Vulkan shader from PCSX2 Reliquary and is distributed under [GPL-3.0-or-later](LICENSE). The shader license does not cover the menu comparison image.
