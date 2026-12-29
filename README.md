# Ghosts'n Goblins (NES) at 60 fps

A modified version of the NES game *Ghosts'n Goblins (USA)* that updates **60/s instead of 20/s**, with the original
speeds and difficulty. The most time-critical parts of the game were rewritten in 6502 assembly to make this possible.

## Original and current version

Measured with random play in all 14 levels, 140,000 frames with each version:

| | Original | Current version |
|---|---|---|
| Game updates while playing | 20 per second | **60 per second** |
| Processor cycles per update, average | 26,243 | **8,565** (67% less) |
| Processor cycles per update, worst in this test | 66,685 | **23,645** (65% less) |

A frame has about 29,780 cycles. The original spreads an update over three frames, the current version finishes one in
every frame. In a longer test, 1 update still took too long, so that one frame was shown twice.

## What changed

- **Smooth movement:** the player, camera and scrolling are updated 60 times per second. Enemies, weapons and
  platforms keep their original 20 updates per second, but are drawn at in-between positions in every frame.
- **Even processor load:** the enemies are divided into three groups, and each frame updates one of them. New map
  columns are drawn in small parts.
- **Faster code:** sprites, sound, scrolling, player, collisions and the shared enemy code.
- **Cleaner picture:** half-written sprites are never shown, and the bottom edge has the right colours when scrolling.
- **Title screen:** the level can be chosen with Left and Right, and the menu starts on CONTINUE after a game. The
  level choice replaces the hidden stage select of the original.

## Good to know

- **CONTINUE goes to the stage that was reached**, also when another level is chosen on the title screen.
- Tested in emulators only, not on a real console.
- Jumps can differ slightly from the original, because the player moves in smaller steps.
- While the camera moves vertically, a few wrong lines can still appear at the bottom of the screen.

## ROM heatmap

How often each part of the ROM is read, darker is more often. Both versions were measured with the same test: random play
from all 14 starting levels, the title and the demo, about 1,044,000 frames each. The darkest square in bank 7 is
the loop that waits for the next frame. The other one in the original, in bank 4, is its sprite code.

| Bytes read per frame, average | Original | Current version |
|---|---|---|
| Waiting for the next frame | 10,577 (57%) | **12,930** (66%) |
| Work | 7,903 | **6,638** (16% less) |
| Sprite code and shapes (bank 4, `$8000`) | 4,138 | **1,068** (74% less) |

The current version does less work per frame, although it updates the game three times as often. Much of the sprite
drawing moved from bank 4 to space in banks 0 and 2 that was hardly used. Bank 2 also holds the new code that sends the
picture data to the screen.

**Original**

![ROM heatmap of the original](rom-heatmap-original.png)

**Current version**

![ROM heatmap of the current version](rom-heatmap.png)
