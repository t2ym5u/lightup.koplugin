# Changelog

All notable changes to this project will be documented in this file.

## [1.7.2] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.7.1] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: thick lines from the Display setting reach
  more boards, the board zoom keeps clue bands on every side, and board
  refreshes go through the screen.

## [1.7.0] - 2026-12-09

### Added
- Zoom for the boards whose cells are under 7 mm (14×14): title-bar menu →
  "Zoom in on the board" shows part of the board magnified, cells about 8 mm
  wide; drag on the board to move the view, a grey dashed edge marks where
  the board goes on. Taps and long presses act on the cell under the finger.
  "Show the whole board" goes back; the choice is kept. Smaller boards are
  unchanged.
- Thick grid lines from the shared Display setting (title-bar menu →
  Display) also thicken this board's own grid lines.
- Records (menu → Records): puzzles solved per size and level, and the
  streak of days with a puzzle solved. A puzzle solved with a hint or with
  the solution shown does not count. A Daily Challenge solved is reported to
  the Dashboard, which marks it done on the solve rather than on launch.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.6.8] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.6.7] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.6.6] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.6.5] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.6.4] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.6.3] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.6.2] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.6.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.6.0] - 2026-11-05

### Changed
- The three levels now really differ, and in the right order. Up to 1.5
  the only difference was the share of black cells, and it worked
  backwards: Easy (fewest walls) built the hardest grids, and about half
  of the Easy and Medium grids could only be finished by trial and error
  ("put a bulb here and see what breaks"). Every puzzle is now checked by
  a solver that never guesses, and graded by what it needs:
  - Easy: the basic rules only (count the bulbs around a number, light
    the cell that only one cell can still light), with many numbers.
  - Medium: one or two steps that need a named pattern (three at 14×14):
    the cell diagonal to a number that can spare only one of its open
    neighbours, or the corner cell that would block the last two ways to
    light a dark cell. Fewer numbers.
  - Hard: at least three such steps (four at 14×14), few numbers.
  No level ever needs trial and error. Puzzles are new, and today's Daily
  Challenge puzzle changes once.
- Generation is faster: 14×14 Easy took up to 4 s on a desktop (well over
  a minute on a Kobo); the slowest case is now 14×14 Hard, about 0.07 s
  (under 2 s on a Kobo, with the progress bar).

### Fixed
- A numbered wall with the wrong number of bulbs next to it no longer
  counts as solved: the game used to declare a win as soon as every cell
  was lit and no two bulbs saw each other.

## [1.5.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.5.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.5.0] - 2026-11-04

### Changed
- Every puzzle now has exactly one solution. Easy grids were often
  ambiguous even with every wall numbered (10×10 Easy about 4 times in 5,
  14×14 Easy nearly always); such a grid now gets a few extra numbered
  walls where the other solutions differ (Easy grids have about 2-3% more
  black cells than before). Puzzles are new.
- Much faster: 10×10 Easy took up to 6 s on a desktop (minutes on a Kobo),
  now under 0.02 s; every size and difficulty stays under 0.02 s (about
  0.5 s on a Kobo).
- Opening the game no longer builds a puzzle it then throws away (it was
  generated even when a saved game was about to be restored).
- A "Generating puzzle…" progress bar shows when a puzzle takes more than a
  moment. Needs game-common 1.12.0.

## [1.4.3] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.4.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.4.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.4.0] - 2026-10-30

### Added
- "Daily Challenge" in the menu, right after "New game": today's puzzle at
  your size and difficulty, the same grid for everyone playing it today.
  Needs game-common 1.7.0.

## [1.3.0] - 2026-10-30

### Added
- "New game" once the puzzle is solved (or revealed): the action bar shows
  it in place of Undo, Check, Hint and Reveal, so the next puzzle no longer
  needs the menu.

### Changed
- Redesigned play screen, in line with the other games: a full-width action
  bar, a larger board that fills the available room, and one frame around
  it. The status line reads "size · difficulty · Lit: n/m · Bulbs: n" and
  wraps in landscape instead of being cut off; the tap/hold help moved from
  the status line to the rules.
- Title-bar menu shows the current values: "Size: …" and "Difficulty: …"
  instead of bare values.
- The dot marking a cell that can't hold a bulb is a painted disc, easier to
  see than the tiny "·" glyph it replaces.
- New README screenshot.

### Fixed
- Using Hint wiped the saved game: the board was saved as nothing. And when
  a hint fills the last cell, the status now shows the win message.
- Clue digits outgrew their cells on high-DPI screens.

## [1.2.2] - 2026-10-07

### Fixed
- The Tools menu entry is translated again. `main.lua` took `_` from
  KOReader's `gettext`, which knows nothing of this plugin's strings, so the
  menu label stayed English while the game's own screen, which goes through
  `i18n`, was translated. `_` now comes from `i18n` here too.


## [1.2.1] - 2026-10-01

### Fixed
- Picks up game-common v1.5.0. Play statistics were recorded under a key no
  tool could match: `ReaderUI`/`FileManager:registerModule()` rewrite a plugin
  instance's `name` to `reader<id>` / `filemanager<id>` right after it is
  built, so this game's sessions were split across two rows and neither
  carried its plugin id. Rows written under the old keys are merged back on
  first read. The same release brings the `stopPlugin()` /
  `deletePluginSettings()` hooks KOReader 2026.07 calls when a plugin is
  deleted from the device (PR #15240).

  No change to this plugin's own code -- it inherits all of it from the
  shared library.

## [1.2.0] - 2026-09-30

### Added
- **Hint** button. Two taps, not one: the first says which cell is about to
  give, the second acts on it -- a player who is told where to look usually
  finds the rest themselves, and only pays for the full reveal if they want
  it. A cell that contradicts the solution is always reported before a fresh
  one is revealed, and on a mistake the hint empties the cell rather than
  solving it.

## [1.1.16] - 2026-07-31

### Fixed
- `board_widget.lua` referenced Blitbuffer color constants that don't
  exist (COLOR_GRAY_C), which evaluated to `nil` and crashed the
  color-comparison in `paintTo()` as soon as the corresponding
  highlight was drawn. Now uses the correct constant name(s)
  (COLOR_LIGHT_GRAY).

## [1.1.12] - 2026-07-29

### Fixed
- Generated puzzles had no uniqueness verification at all — measured as
  0% unique at Easy/Medium across every grid size, and only ~13% unique
  even at Hard. Added a uniqueness solver (with proper wall-forcing and
  illumination-forcing constraint propagation) and reworked generation
  to escalate how many black cells reveal their wall number before
  accepting a puzzle. 7×7 and 10×10 puzzles are now unique far more
  reliably; 14×14 is a documented partial improvement (see README).
