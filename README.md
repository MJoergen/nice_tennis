# nice_tennis

A simple tennis game in BASIC for the NICE platform.

Two players, each a semicircle standing on the ground, hit a ball over
a net. You control one player and the computer controls the other. The
ball moves under gravity, and every bounce off a player, a wall, the
ceiling or the net is an exact elastic collision with a small random
perturbation added. The game is inspired by
[`c/test_programs/tennis.c`](https://github.com/sy2002/QNICE-FPGA/blob/dev_V2.0/c/test_programs/tennis.c)
of QNICE-FPGA V2.0, and is written in the BASIC of
[NiceMonMEGA65](https://github.com/MJoergen/NiceMonMEGA65).

Status: a draft of V1.0, the first version, a minimum viable product.
[`src/tennis.bas`](src/tennis.bas) is written against statements that
NiceMonMEGA65 does not have yet, but that its open issues propose
(Requirements, below), so it has not run on a board. A copy with those
statements replaced by stubs runs in `niceemu`. The last section says
what may come after.

## Requirements

- A MEGA65 (R3 or R6) with **NiceMonMEGA65 V3.2**, which adds the
  hardware that this game needs:
  - the screen of 80×32 characters (NiceMonMEGA65#183);
  - the frame counter at `0xFFFFFF10` (#189);
  - the 128 sprites of 32×32 pixels over the text (#190).
- The BASIC statements that these open issues propose, as they propose
  them:

  | Issue | What the game uses |
  |---|---|
  | [nice_cpu#233](https://github.com/MJoergen/nice_cpu/issues/233), [NiceMonMEGA65#191](https://github.com/MJoergen/NiceMonMEGA65/issues/191) | `KEY(N)`, whether the key with USB HID ID `N` is held down |
  | [NiceMonMEGA65#192](https://github.com/MJoergen/NiceMonMEGA65/issues/192) | `SPRITE`, `MOVSPR`, `SPRCOLOR`, and `SPRDEF` |
  | [NiceMonMEGA65#193](https://github.com/MJoergen/NiceMonMEGA65/issues/193) | `ON FRAME GOSUB`, `ON FRAME OFF`, and `FRAME` |
  | [NiceMonMEGA65#195](https://github.com/MJoergen/NiceMonMEGA65/issues/195) | `RPLAY(V)` as the number of notes queued, and instruments 16 (blip) and 17 (click) for effects |
  | [NiceMonMEGA65#196](https://github.com/MJoergen/NiceMonMEGA65/issues/196) | `CHAR`, text at a place without moving the cursor |

- The Nexys4DDR has no room for the sprites, so the game does not run
  there. The first `SPRITE ... ON` is then an error, which the game
  catches with `TRAP`: it prints
  `THIS NEEDS NICEMONMEGA65 V3.2 WITH SPRITES.` and the error, and
  stops.

## Starting

Copy `src/tennis.bas` to the folder `NICE` of the SD card as
`TENNIS.BAS`, then type:

    LOAD "TENNIS"
    RUN

Or type it from the host over the debug link:

    make -C <NiceMonMEGA65> load FILE=src/tennis.bas ARGS=--bas ETH=<board's IP>

## The screen

This mockup of the screen in the middle of a rally is drawn as text,
not taken from a dump of the program. The two semicircles `▟██▙` and
the ball `()` are sprites, and everything else is text.

```
 YOU 3                             NICE TENNIS                            5 CPU
████████████████████████████████████████████████████████████████████████████████
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                        ()                                                    █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                                                              █
█                                      ██                                      █
█                                      ██                                      █
█                                      ██                                      █
█                                      ██                                      █
█                                      ██                                      █
█             ▟██▙                     ██                ▟██▙                  █
████████████████████████████████████████████████████████████████████████████████
 HOLD ←→ OR A D: MOVE    P: PAUSE    M: MUSIC    N: NEW GAME    Q: QUIT
```

Row by row:

- **Row 0**: your score on the left, the title in the middle, and the
  computer's score on the right. In between points the middle shows a
  message instead, such as `POINT TO CPU` or `YOU WIN 7-5`.
- **Row 1**: the ceiling.
- **Rows 2–29**: the court, closed by the walls in columns 0 and 79,
  with the net in columns 39 and 40, rows 24–29.
- **Row 30**: the ground.
- **Row 31**: the keys.

The walls, the ceiling, the net and the ground are the block `█`
(`CHR$(0x88)`). They are drawn once, at the start. Only the scores and
the message in row 0 are printed again, and only when they change.

When the on-board debugger's strip is on, it covers rows 28–31 (or
rows 0–3 after F8), so turn it off while playing.

### The coordinates

The game computes in **sprite pixels**: the 640×512 grid on which the
sprites are placed, 2×2 of the display's pixels each. A character is 8
sprite pixels wide and 16 high, so:

| What | Sprite pixels |
|---|---|
| The inside of the left and right walls | x = 8 and x = 632 |
| The ceiling's underside | y = 32 |
| The ground's top | y = 480 |
| The net | x = 312 to 328, from y = 384 down to the ground |
| A player | a semicircle of radius 16, its center on the ground, y = 480 |
| The ball | a circle of radius 8 |
| Your half | 24 ≤ x ≤ 296, the player's center |
| The computer's half | 344 ≤ x ≤ 616 |

These are close to the constants of `tennis.c`, whose screen was 640×480.

## Playing

The ball starts by falling from above one of the players. Hit it over
the net. If the ball touches the ground on your side of the net, the
computer gets a point, and if it touches the ground on the computer's
side, you get a point. The next ball falls from above the player who
lost the point. The first to 7 points wins.

A player cannot jump. The ball bounces off your semicircle, and the
direction it leaves in depends on where it hits you and on how fast you
are moving. Moving towards the ball when it hits you sends it away
faster.

### The keys

| Key | Action |
|---|---|
| ← or A, held | Move left |
| → or D, held | Move right |
| P | Pause, and press P again to go on |
| M | Turn the music off or on |
| N | Start a new game |
| Q | Quit: hide the sprites, stop the sound, clear the screen and end |
| F | Show the time of the last frame's work and the missed frames in row 31, or the keys again (not shown on row 31) |

The game reads the keys once a frame with `KEY(N)`, which tells
whether a key is held down (#191). So your player moves while ← or →
is held and stops when it is released. Both held at once cancel out. A
key is named by its place on the keyboard, so letters work in either
case. P, M, N, Q and F act once when they go down. The bytes that the
keys also type are emptied with `GET` each frame. RUN/STOP breaks the
program as in any BASIC program, but leaves the sprites shown. Q
leaves the board clean.

## Sound

All sound comes from the YM2151 synthesizer, through BASIC's `PLAY` and
`SOUND`. Synthesized sound is the easiest choice: it needs no files, and
the music plays by itself while the program runs. The MEGA65's sample
player (`SAMPLE`) could play a recorded sound instead, but it would need
a WAV file on the card, so it waits for a later version.

- **The music**, which is on by default, is a short loop of two voices
  of `PLAY`: a tune on voice 1 (channel 0), on the xylophone, and a
  bass on voice 2 (channel 1), on the guitar, at volumes `U8` and `U9`,
  so the effects sound over them. There are two phrases of two bars,
  played in turn, each well under the 127 notes that a voice holds. An
  `M` at the end of each keeps the voices together. Once a frame the
  game checks `RPLAY(1)`, the notes that voice 1 still has (#195), and
  when fewer than 6 are left it queues the next phrase, so there is no
  gap. M stops the music with `PLAY`, and the next frame after M again
  queues a phrase.
- **The effects** use the channels that the music leaves free, so they
  never cut it off: a `SOUND` on a channel that `PLAY` uses would end
  that voice's music.

  | Event | Sound |
  |---|---|
  | The ball hits a player | `SOUND 7, F, 0.06, 16`: a short blip, F = 300 + 60 × the ball's speed in Hz |
  | The ball hits a wall, the ceiling or the net | `SOUND 7, 220, 0.04, 17`: a lower, shorter click |
  | A point | Three notes on channel 5, 8 frames apart: G, E, C falling for the computer's point, C, E, G rising for yours |
  | The game ends | The music stops, and voices 1 and 2 play a short fanfare with `PLAY`, or a sad tune if you lost. A new game queues the music after it |

  `SOUND` returns at once, so the game never waits for a sound.

## How it works

The program is one BASIC file, `src/tennis.bas`. BASIC's numbers are
doubles on the FPU, so the physics uses fractions of a pixel directly,
without the fixed-point scaling (`POS_SCALE`, `VEL_SCALE`, `muldiv`)
that `tennis.c` needed.

### Frame synchronization

The display shows 60 frames a second. The frame counter at
`0xFFFFFF10` counts once at the start of each vertical blank. NICE has
no interrupts, so BASIC compares the counter before each statement of
the program, and calls the handler of `ON FRAME GOSUB` when it has
counted (#193). The work is split in two:

```
  9000  the handler, at the start of each frame:
          move the 3 sprites                   : MOVSPR, from the shown set
          count the frame                      : HTICK = HTICK + 1
        RETURN

  550   the main loop:
        DO
          wait until HTICK changes
          read the keys                        : KEY(N), then GET until none
          move the computer's player           : its AI
          simulate one frame, in N substeps    : the physics
          start the sounds of the collisions found
          write the positions into the other set, then switch sets
          queue the music, if needed
        LOOP
```

The sprites move right after the count, while the display is still in
the vertical blank, so a frame never shows a sprite half moved. This is
the same idea as `tennis.c`, which waited for the scan line to pass
480. The handler can run between any two statements of the main loop,
so the positions are kept in two sets, `SX(S, N)` and `SY(S, N)`. The
main loop writes the set that is not shown, and then switches `SB` to
it in one statement. So the handler never moves a sprite from a set
that is half written. The handler's variables all start with `H`, and
no procedure makes them `LOCAL`, since a `LOCAL` would hide them while
the handler runs inside that procedure.

The simulation advances by exactly one frame each time round the loop.
If a pass ever took longer than a frame, `HTICK` would have moved on by
2 or more. The game would then slow down a little instead of skipping,
and count the missed frames. The F key shows in row 31 the
microseconds of the last pass, taken from `TI`, and the number of
missed frames, for tuning.

**The budget.** In `niceemu`, a frame of play with 10 substeps takes
about 84 000 steps of the processor, of which a substep is some 6 000.
A step takes about 3 cycles of the R6's 100 MHz (NiceMonMEGA65's
`doc/BASIC.md`, the benchmarks), so a frame needs some 2.5 ms of its
16.7 ms. Drawing the bitmaps at the start takes about 29 million
steps, some 0.9 s.

### Substeps

At its fastest the ball moves up to 16 sprite pixels in a frame, as far
as its own diameter and the net's width, so a single step a frame could
let the ball pass through the net, or sink deep into a player before the
collision was seen. So each frame is simulated in **N substeps** of
1/N frame each, N = 10 by default (a constant at the top of the
program). In each substep:

1. The players move by 1/N of their velocity, within their halves.
2. The ball's velocity gains 1/N of the gravity, and the ball moves by
   1/N of its velocity.
3. The collisions are checked in a fixed order (walls, ceiling, net,
   your player, the computer's player), and each is resolved at once.
4. If the ball touches the ground, the point ends.

With N = 10 and the speed capped at 16 pixels a frame, the ball moves
at most 1.6 pixels a substep, a fifth of its radius. So no collision
is missed, and the overlap that each resolution removes is small.
Making N depend on the ball's speed, such as N = 1 + INT(speed / 2), would
save time while the ball is slow. V1.0 keeps a fixed N, as the time is
there to spare.

### Collisions

All collisions are elastic, and the ball is the only object that a
collision moves: the players, the net and the walls behave as if they
had infinite mass.

- **The walls and the ceiling**: the ball is put back to touch the
  surface exactly, and the velocity's component into the surface is
  reversed.
- **The net** is a rectangle whose two top corners are points, as in
  `tennis.c`. Its sides and top are handled as walls. A ball near a
  corner bounces off the corner as off a circle of radius 0, by the same
  rule as for a player.
- **A player** is a circle of radius R = 16 around its center on the
  ground. Only the upper half matters: a ball low enough to reach the
  lower half has touched the ground already. With d the vector from the
  player's center to the ball's, and the ball overlapping (|d| < R + 8):
  - n = d / |d|, the normal of the collision, with one `SQR`;
  - the ball is moved out along n, to exactly |d| = R + 8;
  - with v the ball's velocity and u the player's, if (v − u)·n < 0
    the ball is approaching, and its velocity becomes
    v − 2((v − u)·n)n: the velocity relative to the player is
    reflected, which is the elastic collision with a moving body of
    infinite mass.
- **The perturbation.** After each collision the velocity is turned by
  a random angle of up to ±2°, using `RND`, and after a hit by a player
  its speed is also multiplied by a random factor from 1.00 to 1.03, so
  the rallies speed up slowly. The speed is then capped at 16 pixels a
  frame. Without the perturbation, a ball and a still player can repeat
  the same rally forever.
- A collision found in a substep sets a flag, and the frame starts at
  most one sound effect for each kind of collision, not one for each
  substep.

The gravity is 0.08 pixels a frame², which gives a high, slow serve:
from its start at y = 160 the ball takes about 1.5 s to reach the
players. This and the other constants are at the top of the program,
to be tuned on the board.

### The computer's player

The computer's player has the same speed limit as yours, 4 pixels a
frame. It aims at a point a few pixels to the right of the ball's x, so
that it hits the ball's right side and sends it back to the left, over
the net. That is the AI of `tennis.c`. When the ball is on your side,
it goes back to the middle of its half. Missing a ball is down to its
speed limit and to the perturbation. V1.0 has no levels of difficulty.

### The sprites

`SPRITE N, ON, B` shows sprite `N` with bitmap `B`, and the first one
also shows the sprites over the text (#192). All three sprites are
32×32 bitmaps with 4 bits a pixel, and `MOVSPR` places each by its
top-left corner, so a sprite's position is the object's center less 16
in x and y.

| Sprite | Object | Bitmap | Palette |
|---|---|---|---|
| 0 | The ball, in front | 0: a filled circle of radius 8, centered at (16, 16) | Yellow, with a darker edge |
| 1 | You | 1: a semicircle of radius 16, its flat side on row 16, filling rows 0–15 | Light green |
| 2 | The computer | 1, the same bitmap | Light red |

The bitmaps are computed by the program at its start: a pixel is set
when its center is inside the circle, in color 2 within 1.5 pixels of
the edge and color 1 inside. Each row goes to `SPRDEF` as 32 hex
digits. There are no `DATA` lines of pixels. `SPRCOLOR` sets colors 1
and 2 of each sprite's palette. The `Q` key hides the sprites with
`SPRITE OFF`.

### Testing without the new statements

None of the statements of the issues above exist yet, so the program
cannot run as it is. For a check, a script makes a copy in which they
are procedures and functions that check their arguments: `MOVSPR`
inside the grid, `SPRDEF` rows of 32 digits, and `CHAR` inside the
80×32 screen. `ON FRAME` becomes a `GOSUB` in the main loop's wait, and
`KEY(N)` a stand-in for you that follows the ball. That copy runs in
`niceemu` with `--step-time`: rallies of 1 to 8 hits, points to both
sides, the end of a game and Q, with no errors and no bad arguments.
The script is not in the repository yet.

## Wanted from the platform later

V1.0 needs the issues of [Requirements](#requirements). These would
help the versions after it:

| Issue | What it gives this game |
|---|---|
| [NiceMonMEGA65#194](https://github.com/MJoergen/NiceMonMEGA65/issues/194) | UDP for BASIC programs, for the online version |
| [nice_cpu#232](https://github.com/MJoergen/nice_cpu/issues/232) | Collisions of the sprites, as a cheap check before the exact geometry (not needed) |

## Later

Left out of V1.0 on purpose:

- **Online multiplayer**, over the board's Ethernet. The design already
  keeps the way open: the simulation of a frame depends only on the
  state and the two players' commands for that frame. V1.0 seeds
  `RND` from the cycle counter with `RND(0)`; for lockstep the two
  boards would instead seed it with `RND(-seed)` with the same seed at
  the start of a point. On two boards with the same core, the FPU gives the same
  doubles. So two boards can run the game in lockstep and exchange only
  each frame's commands, a byte each.
- Jumping, and players that are more than a semicircle.
- Levels for the computer's player, such as predicting where the ball
  will land.
- Two players on one keyboard, which `KEY(N)` makes possible.
- Sampled sound effects with `SAMPLE`.
- A mockup drawn in the board's font, as `nice_touchdown` has, instead
  of the text above.
