# Ghosts'n Goblins (NES) at 60 fps

A modified version of the NES game *Ghosts'n Goblins (USA)* that runs at **60 fps instead of 20**, with the original
speeds and difficulty. The most time-critical parts of the game were rewritten in 6502 assembly to make this possible.

## Original and Current version

| | Original | Current version |
|---|---|---|
| Game updates while playing | 20 per second | **60 per second** |
| Processor cycles per update, average | 26,243 | **8,565** (67% less) |
| Processor cycles per update, worst measured | 66,685 | **23,645** (65% less) |

The cycles were measured on mod25, which does the same work while playing. One frame has 29,780 cycles. In a larger
test the longest update took 28,200, and one frame was shown twice.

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

- Tested in emulators only, not on a real console.
- Jumps can differ slightly from the original, because the player moves in smaller steps.
- While the camera moves vertically, a few wrong lines can still appear at the bottom of the screen.
