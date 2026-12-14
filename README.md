# PSoXide demo disc

**[Download the latest version on itch.io](https://bonnie-studios.itch.io/psoxide-demo-disc)**, or [play it in your browser](https://bonnie-studios.itch.io/psoxide).

> **Largely written with agentic coding.** I direct the agents and test their work in two places: PSoXide's emulator, which profiles every cycle, and a real PlayStation, which shows me where the emulator is wrong. Working between them is where the accuracy and the speed come from. [How PSoXide is built](https://ebonura.github.io/PSoXide/how-its-built/)

One CD-R that boots on a real PlayStation into a menu, and chain-loads any of
the PSoXide programs burned alongside it.

| Demo Disc outer carousel | PSoXide Arcade selector |
| --- | --- |
| [![Demo Disc outer carousel](assets/readme/v028-carousel.png)](assets/readme/v028-carousel.png) | [![PSoXide Arcade selector](assets/readme/arcade-selector.png)](assets/readme/arcade-selector.png) |

## Public release

**v0.61** includes NitroXide 0.6.2 and VoXide 0.4.3. The browser and download
share the same nine titles. See [the changelog](CHANGELOG.md).

Set RELEASE_INPUTS to the directory containing scene-public, ART_SRC to the
cover repositories and RESTORED_ART to the restored games' launcher-art folder.
Press from the pinned scene manifest with the public covers.

```sh
make scene-disc EDITION=release/scene/public.ini DISC_VERSION=v0.61 VERSION=v0.61 RESTORED=1 \
  LAUNCHER_ART='$(PUBLIC_ART)' \
  REQUIRE_SDK=80d432926e69dc0bc6ac328c3c9b143a8d875754,270dabca7b91ca123a6f435ab8754e56ab3f4af2,e27e5e8b1bea2dfe0b494241c8398a06a0ac0911
```

The public disc includes Quake 1.06 shareware and excludes Half-Life.
Every deployment updates both the BIN/CUE download and the playable browser
disc. Stage them from the same tested image:

```sh
disc-tools deploy-public \
  --cue "/path/to/PSoXide Demo Disc v0.61.cue" --version v0.61 \
  --emulator ../PSoXide-emulator --out /path/to/new-release --publish
```

This builds the browser emulator with Trunk, verifies the public game and audio
layout, and proves the streamed audio/data reconstruct the original image.
The public disc has no CD-DA track (`deploy-public` refuses one). It ships as
a compact index (`demo-disc.pxi`) and a payload (`demo-disc.pxw`) of deflated 32-sector chunks,
which the page reads lazily over HTTP Range requests and caches in IndexedDB. Sync, header, EDC and ECC are
rebuilt on read; `deploy-public` builds the packer (`webdisc`, crate `psx-webdisc`) from the emulator checkout
at the `web_player` pin and the packer reads its files back and compares every sector with the image.
A payload that reaches itch.io's 200 MB file limit is split into `demo-disc.pxw.001`, `.002`, ... (the 0.48
disc packs to 178 MiB, one file). The pin in `release-components.json` must be an emulator that has `psx-webdisc`.
Omit `--publish` to prepare packages for review. `make release-public` runs the
whole sequence below, both itch channels.

After upload, check both live pages: launch NitroXide from the browser carousel,
check music and input, and confirm the downloadable version. Keep the existing
page colours unless a change is requested. Update both pages' player-facing
changelogs when gameplay changes ship.

The two itch.io pages are the only destinations. The private editions (anything
built with `HL=1`, `CS=1`, `HK=1` or the lineup flags that add WipEout and the
hardware tests) are for local hardware verification only. They are never
uploaded, shared on request or handed to anyone, and never go into either
public package.

The current public destinations are
[itch.io](https://bonnie-studios.itch.io/psoxide-demo-disc) and the
[browser emulator](https://bonnie-studios.itch.io/psoxide).

## Releasing to itch

One command takes a pressed Public disc to both itch.io pages, the playable
build (`bonnie-studios/psoxide:html5`) and the download
(`bonnie-studios/psoxide-demo-disc:psx`):

```sh
make release-public-dry-run VERSION=v0.48
```

`make release-public VERSION=...` is the real thing (it asks for the version before it
pushes). Both run `disc-tools release`, which, in order:

1. refuses unless this repository is clean, on `main` and level with `origin/main`;
2. clones the emulator fresh and checks out the `web_player` pin of
   `release-components.json`;
3. reuses the Public disc (`--cue`), or presses it with `--lineup <json> --frontend <frontend>`;
4. runs `deploy-public` into an empty `build/release-<version>/out` (`--work` moves it),
   without `--publish`;
5. runs `public-only` on the web and download folders together, then `webdisc verify`
   of the compact payload against the download BIN;
6. runs the browser journey suite of the pinned emulator (`tools/web-journeys/run.mjs`,
   Node and Chrome) against the web folder (`--chrome` names another Chrome). The suite
   is split over `--shards` Chromes started together (3 by default; a stable hash of the
   journey name picks the shard) and the reports are merged into `journeys.md`: 1135 steps
   took 18.5 minutes that way against about 50 in one Chrome. `--smoke` (dry run only)
   runs one journey of each kind, 185 steps in about 9 minutes, as a rehearsal;
   it is not the release gate;
7. prints a summary, then waits for you to type the version. Anything else cancels.
   It re-hashes both folders so nothing changed since the checks, runs `butler push
   ... --userversion <version>` for both channels and `butler status` for both.

`--dry-run` stops before step 7 and prints the exact butler commands instead; it also
downgrades the repository-state refusals of step 1 to warnings so a branch can rehearse
a release. `--emulator-source` clones the emulator from another URL or path. `butler`
must be installed and logged in. The private editions are never released this way:
`public-only` fails on them.

## Release inputs

A lineup (`release/lineup-<version>.json`, one Public and one Private per pressing)
names every program as a cue plus BIN with a sha256, and the git mirror of the source
it was built from. All of those live under one folder outside the repository,
`RELEASE_INPUTS` (default `~/Desktop/repos/campaign-2026-10-15/release-inputs`):
`<version>/<program>/` for the images and receipts, `src/<repo>.git` for the mirrors.
Nothing a lineup presses from may sit in a lane directory, the games library or an
app-support folder, because cleaning those must never break a re-press.

`make lineup-check LINEUP=release/lineup-v0.52.json` proves it without pressing: every
path is under `RELEASE_INPUTS`, every file and mirror exists, every image still hashes
to the lineup, and every input is hash-gated. `lineup-prepare` (the first step of every
pressing) refuses a lineup that reaches outside `RELEASE_INPUTS` (`SELF_CONTAINED=0`
lifts that for a lineup older than v0.52), and the host tests run the check on the
newest Public and Private lineups. Large images are copied with `cp -c` (APFS clone,
no extra disk).

The pressed bytes depend on the checkout path (seen on 2026-10-29: the v0.52 discs
pressed from a second clone differ from the library's in the loader and launcher code,
not in any input; pressed in the original path they are byte for byte the same). The
likely cause is cargo mixing the absolute path of a path dependency into its crate
metadata, which `trim-paths` does not touch. To re-press a released disc exactly, press
from the checkout path the release was made in.

## How it boots

Every program on the disc runs on one resident scene core (the SDK's `psx-core`, scene-system
CORE-ABI): 8,192 bytes at `0x801FDF00` that own the CD drive and every switch between programs,
byte for byte the same in each program on the disc. The BIOS reads `SYSTEM.CNF` (its stack starts
below the core's window) and runs `PSX.EXE`, the launcher, which is the disc's first program: its
`__core_boot` places the core, it plays the SDK splash once (from boot-only memory, gone after
boot), then reads `SCENES.TBL` (LBA 22) and its own table of contents, `DEMOTOC.BIN` (LBA 23), in
one read (`scene-layout/`). `SCENES.TBL` is the core's table of what is on the disc; the table of
contents keeps the shelf's presentation (names, blurbs, versions, songs, shots), and carousel entry
`i` is started by scene `i + 1`.

On a selection the launcher stops the song, seeks the drive to the program during the launch
animation, and calls `psx_core_switch`. The core loads the program's payload below its window in
256-sector reads, checks it and enters it at its own disc base, with the launcher's last frame left
on screen. Nothing returns to the menu.

Each game is its own scene disc (built with `mkisopsx --scenes`), nested whole in the image, so it
reads its own `SCENES.TBL` and files at its own base exactly as it does standalone. The outer table
holds one row per game, for the game's boot program; a game that is several programs (an intro, then
the game) switches between them with its own table. `mkdisc --core-image` (`make scene-disc`)
writes the outer table, refuses a game that is not a scene disc or whose table does not match the
exe it sits next to, and refuses any program built on another core, naming the game and the
program: the core would refuse that switch on the console (`tools/mkdisc/src/scenes.rs`).

Which programs an edition carries is an edition file, one section per program in carousel order
(`image =`, `version =`), with the shelf text and art id of every program in
`release/scene/programs.ini` (`tools/mkdisc/src/edition.rs`):

    make scene-disc EDITION=release/scene/<edition>.ini HL=1 HK=1 OOT=1 LAUNCHER_ART=...

Pressings of v0.59 and before chain-loaded each program through the `loader` blob at `0x801C8000`
(`chainload-layout/`); they are re-made from their release tags, and the lineup targets here refuse
to press with the scene-core launcher.

## The architecture gate

The launcher and the loader build under the SDK's architecture gate (`sdk/docs/GATE.md`): `psx-gate.toml` at the
root is this repository's file and holds no exceptions. `make launcher` builds the launcher through
`psoxide-pgo apply`, which runs the gate and writes a receipt into the executable; `make loader` runs `psx-gate`
over the loader first. The launcher prints nothing (psx-rt's `host-tty` is a diagnostic feature the SDK refuses on a
disc that ships), so the gates judge the image that ships: see "How the gates tell programs apart" below.

`mkdisc` writes disc images with `psx_iso` itself, so it does what GATE.md asks of such a caller: before it builds
an image it runs `psx_gate::press::check` on every executable it is going to put on it, and stops, naming the
program, when one carries no receipt and is not listed. Those are the launcher, each `--game` EXE, and every PSX-EXE
that starts a sector of the data track of each `--image` (Half-Life has two, the Arcade collection four). Each is
judged as the program `mkdisc` was given a name for, against the pinned SDK's `sdk/profile.toml`
(`--sdk-profile`) and that program's own `psx-gate.toml` (`--gate-file NAME=path`). A lineup row carries the file as
`gate_file` and `gate_file_sha256`, staged next to the image from the program's repository at the revision it was
built from; `disc-tools lineup prepare` turns the rows into `GATE_ARGS` in `lineup.mk`. A program whose build does not
run `apply` yet lists itself in that file (`kind = "no-receipt"`), under the name of its executable, which is its file
stem and which the bytes do not carry: the row names it in `gate_programs` (a bare `--game` EXE is known by its file's
stem). A program that has a receipt must not be listed. A determined bypass is what GATE.md names: a forged receipt (anyone with the
SDK can call `psx_iso::receipt::write`), a lineup row pointing at a gate file that lists a program that should not be
listed, an executable placed somewhere a first stage unpacks it (not at the start of a data sector), or a disc
written by something other than `mkdisc`.

## The outer edge and shared files

The owner's console reads a burned CD-R reliably only up to disc time 74:40 (the v0.59 Private burn of 2026-11-25:
360X's film was marginal from 74:40, QD Up's reads failed from 75:07; LBA 335,850 with LBA 0 at 00:02:00; the radius
sweep of 2026-10-19 had read a different burn to 77:28). On v0.58 a game whose tables sat at 78:13 never reached gameplay. `mkdisc` therefore refuses a
layout in which data a program needs ends past that limit, naming the member, the file and its position, and prints the
layout table (member, LBA and time range, where its needed data ends, what fills its tail) with the margin left. Only a
member's declared edge-tolerant tail may sit past the limit: trailing files a bad read cannot hang or corrupt the program
with, which in practice means streamed music the program never waits on (lineup row `edge_tail`, `--edge-tail
NAME=FILE`; the files must run back to back to the image end). Placement keeps the carousel order when it passes the
rule; otherwise the member with the longest declared tail goes last. The limit and its source live in
`tools/mkdisc/src/layout.rs`. The table also goes beside the image as `<disc>.layout.json` and into the release receipt
(`layout`).

One copy of a file can serve several programs: a lineup's `aliases` add outer-root directory records that point at a
file inside a member image (`--alias OUTER=MEMBER:FILE`). The launcher's menu songs are NitroXide's `MUSIC1.XA` and
`MUSIC2.XA` byte for byte, so aliasing them saves 35,100 sectors; `mkdisc` checks the bytes and refuses an alias whose
menu song file differs. The receipt records every alias with its LBA, size and sha256, checked against the pressed root
directory.

## How the gates tell programs apart

`disc-tools programs`, `chainloads` and `celeste-nav` (so `gates-private` and `gates-public`) read no text a program
prints. They read the machine, through logs the emulator writes for an untouched shipping disc: the route log (display
flips and RAM words, `--route-watch-u32`, read without touching the guest), the PC samples and the CD command log.
The executables come from the disc itself: every PSX-EXE that starts a data sector, with its load address, size and
entry point from the header and, when there is one, its gate receipt (the program's name; the check prints it).

All the programs load low in RAM, so an address range does not say who is running. The words of its text do: for each
executable the tool picks four words of its text, after the entry point, at addresses where no other executable on the
disc has that word (or covers the address); a program is resident when those four read back as the disc has them. An
executable that cannot be told from the others (fewer than four such words) stops the gate with that message.

- "The launcher booted": its words are resident before the launching press, the PC was sampled in its code, and the
  menu's display flipped at least 20 times.
- "It chain-loaded X": after the launching press one of X's executables (an image may hold several: Half-Life's intro
  hands over to its game, the Arcade's menu to each cabinet game) becomes resident, the launcher's words never come
  back, the display flips at least 10 more times and the PC is sampled in that executable's code.

Every stronger check stays: the payload checksum and EXE LBA from the table, the CD reads of the loader and a read after
it, VRAM and display hashes, the gameplay frame counts, Celeste's route finals, the two replays agreeing byte for byte.
`--expect-as NAME` (on `programs` and `chainloads`) judges each route as if it should have landed in NAME's code; it
has to fail, and is how the gate is shown not to pass on the wrong program.

## Layout

| Piece | What it is |
| --- | --- |
| `loader/` | the chain-load blob, its own linker script, no `psx-rt` |
| `launcher/` | the menu, a normal PSoXide program |
| `games/PSoXide-sdk/engine/crates/psx-carousel/` | shared ring and decorative geometry, host-testable |
| `games/PSoXide-sdk/engine/crates/psx-disc-toc/` | shared PSXDEMO1 table format, used by `mkdisc` and the launcher |
| `tools/mkdisc/` | host disc builder, on top of PSoXide's `psx-iso` |
| `games/` | the source repos, as submodules |

## Sharing a disc

A program built for its own disc has that disc's geometry baked in: pack LBAs
cooked at 1024, CD-DA tracks numbered from 2. `mkdisc` does not re-cook
anything. It drops each game's *existing* disc image onto the big one verbatim
and records two numbers: how far the image moved, and how many CD-DA tracks sit
ahead of it. The loader passes those to the game's `_start`, and
`psx_io::disc_base` applies them inside the three places the SDK addresses the
disc. Both default to zero, so the same binary boots standalone unchanged.

Relocated sectors get their BCD MSF header rewritten so the drive's seeks land.
That is safe in place: Mode 2 Form 1 ECC is computed with those bytes zeroed.

## What is on it

The current layout has seven outer programs plus Credits on the standard
pressing; Half-Life, Counter-Strike and Hollow Knight are opt-in additions. PSoXide Arcade contains three games
of its own, and Celeste Collection contains both Celeste Classic games.
Every disc has one data track and no CD-DA. The menu music is XA inside the
launcher's own ISO (`MUSIC1.XA`, `MUSIC2.XA`, six songs) and each program that
has music carries its own XA files inside its image (interim design: a song
shared by two programs is stored twice until the shared pool described in
`xa-migration/PLAN.md` lands). Disc size and image hashes are recorded in each
build's receipts rather than fixed here. Automated evidence is recorded per
program and is not an original-hardware claim. See [the dated split
validation](docs/repository-split-validation-2026-09-05.md).

| Program | How it ships |
| --- | --- |
| Cortex Ignition | the Graybox Reach project as a whole image, two songs as XA after UI.PAK (the default 0.4b project does not link on editor main yet, so Graybox Reach holds this slot) |
| Half-Life | whole image, music as XA, `HL=1` only |
| Counter-Strike (cs-psx) | whole image, no music, `CS=1` only |
| Hollow Knight (hk-psx) | whole image, music as XA, `HK=1` only |
| Voxide | whole image, WORLD.PAK assets and four XA music pieces |
| NitroXide | whole image, WORLD.PAK arena atlas and six XA songs |
| Celeste Classic Collection | bare EXE |
| PSXcel | bare EXE |
| PSoXide Arcade | whole collection image: Breakout, Space Invaders and Magikarp Pong; Goncharov as XA |
| Quake shareware | whole image, eight ambient loops as XA |

Celeste and PSXcel never read the disc after boot, so they ride as bare EXEs
and do not care which SDK built them: a `_start` that ignores the loader's
arguments is still a correct `_start`. Voxide and NitroXide load `WORLD.PAK`
at startup, so their complete images ride the same relocation path as the
larger streaming games.

`CORTEX IGNITION` is the active new-engine entry. It comes from the exact
`editor/projects/default` project (formerly `cortex-ignition-tech-demo-0.4b`,
renamed when it became the editor's New Project template) at the exact editor
revision recorded in `release-components.json` and the Makefile. Both editions
expose this early tech demo directly on the shelf. `QUAKE SHAREWARE` is a
default program rather than a variant. Quake streams `WORLD.PAK`,
so a bare executable is not sufficient; the entry uses the same caller-provided
LBA offset that relocates
Voxide, NitroXide, and the other streaming programs. Its image is a
lineup input like every other program: hash-gated, with the source revision it
was built from. See [the Quake notes](docs/quake-shareware.md).

The standard order is PSoXide Arcade, Celeste Collection, NitroXide,
Voxide, Quake Shareware, Cortex Ignition, then PSXcel; the credits are a
screen of their own, opened with Select. PSoXide
Arcade opens a dedicated cabinet selector for Breakout, Space Invaders and
Magikarp Pong. The optional programs sit between Voxide and Quake Shareware in
HK, CS, HL order.
The order lives in the Makefile's `MKDISC_ARGS`, which the public and the
private lineup pressings both lay out; `tools/disc-tools/tests/carousel_order.rs`
fails if PSXcel stops being last or a private lineup in `release/` lists its
programs in another order.

## Menu music

Music: Mulula VGM Loops, Ambient Jungle Vol 1, Vol 2 and Ambient Jungle D&B
Vol 3, CC BY 4.0, <https://mululavgmloops.itch.io/>. The loops are chained
into six pieces (JUNGLE 1 A and B, JUNGLE 2 A and B, JUNGLE DNB A and B). The
credit is on the launcher's credits screen (Select), in `audio/README.md`, the CHANGELOG and the release notes.

The pieces are packed with the SDK's `psx-audio-cook xa-pack` (37.8 kHz stereo,
two files, 35,100 sectors) and ride in the launcher's ISO. The launcher finds
`MUSIC1.XA` and `MUSIC2.XA` in the root directory, plays them with
`psx_io::cd::xa::Player`, and stops the song before it loads a program, since
a song is a read in progress. Authoring again (only when the songs change):

```sh
make music MUSIC_WAVS="a.wav b.wav ..." XA_COOK=/path/to/psx-audio-cook
```

`XA_COOK` needs a `psx-audio-cook` that has `xa-pack`; that is SDK branch
`feat/shared-xa-encoder-2026-10-15` until it reaches main, and it is not in
the pinned SDK. The command writes `audio/launcher/` (the XA files, the song
table `songs.rs` that the launcher compiles in, and `menu.spectrum`); commit
those. The song order of `MUSIC_WAVS` is the song numbering of the table, the
titles in the Makefile and the spectrum file.

No program on the disc borrows the menu songs by CD-DA track number any more.
The old convention (the menu songs are CD-DA tracks 2 to 5) is gone from
`mkdisc`; builds of Quake and NitroXide from before that carry the convention
and find fewer than five CD-DA tracks, which they treat as no music.

## The menu

The Shelf: the programs as jewel cases standing on a floor, one in focus, in
the look of the PSoXide home shell at 320x240 (near-black blue-grey, a soft
teal glow, white type, one cyan accent). The focused case lifts, brightens
inside corner brackets and sways on its hinge; its neighbours recede in scale
and light and lean toward it. Under the row sit the program's name with its
own version beside it, its description in English or Italian, and the start
button. The cover on each case is a picture baked into the launcher by
`tools/menu-art` (a program the launcher has no picture for gets a plain cover
and still starts). The hardware tests' shelf shots stay in `assets/shots`;
every program's cover art lives in its own repository, below.

A program's art can instead live in its own repository, in a `launcher-art/`
directory with the same layout for every game: a `manifest.txt` (per program an
`id`, a `front` picture, one or two `back` pictures and the `shots` of the shelf's screenshot panel, each cut from a capture; the baker scales it to the cover, stretching one that is not 4:3)
and those pictures. The disc build bakes them (`menu-art ext`, run by `make
launcher`), so no baked blob is stored in a game repository, and
`LAUNCHER_ART="dir1 dir2"` names the directories to take (make bakes them when it reads the
Makefile, writing `build/launcher-art/shots.mk` too, which cooks the `shots` pictures for the
`--shot` arguments). `cover.rs` lists every program's words in the shelf's order; `build.rs`
lists the same ids and writes `art.rs`, each program's blobs or `None`, and the launcher
keeps the entries of its edition that have art. There is no cfg flag per program, so the
launcher's code does not depend on which art was supplied; without a directory the case is
plain. A table past the VRAM pages' capacity (`MAX_COVERS`, 18) does not build, and neither does
a VRAM map whose regions overlap: `launcher/src/gfx.rs` holds the map (every size's pages are a
`PageSet`, so another page is another coordinate) and checks it at compile time; `cover.rs`
derives `MAX_COVERS` from the pages and checks the table's back-cover shots against their cells.
The shelf's and the attract tour's row arrays are sized from the same numbers (`MAX_ROWS`).
Every program works this way (Arcade, Celeste, NitroXide,
VoXide, Quake, PSXcel, Cortex Ignition on a Public disc; the Private games, the restored 360X and QD Up
included, on a Private one).
`LAUNCHER_ART` is a list typed by hand: a Public press names the seven Public programs'
`launcher-art` directories, a Private one adds the others.

| Control | Does |
|---|---|
| Left, right (d-pad or left stick) | browse the shelf |
| Cross or Start | start the program |
| Triangle | switch the descriptions and hints between English and Italian |
| Select | open the credits screen (Circle or Select to leave) |
| L1, R1 | skip through the six songs and the MUSIC OFF slot |
| L2 + R2 | the CD debug overlay (song state, drive head, refusals), for console photos |

The header carries the wordmark, the disc's name and version (the build's
`DISC_VERSION`), the Language key beside the EN/IT switch, and a level meter;
the song's name sits under it at the right. The six songs play as a shuffled
playlist, none twice until all have played. The meter is not keeping time, it
is listening: `mkdisc analyse` runs an FFT over each song when the music is
authored and the result ships in a `SPECTRUM.BIN` region the launcher reads at
boot, indexed by song time from the XA player (eight bars, each the mean of two
of the sixteen analysed bands).

Everything the menu shows about a program (name, version, descriptions, its
order) and about the music (titles, the credit line, the analysis) comes off the
disc's table, so one launcher serves every pressing. The only build-time choice
inside the launcher is the `private` cargo feature, which compiles in the covers
and names of the bring-your-own-assets programs; the Makefile turns it on for any
pressing that carries one, and a Public launcher holds neither. Which programs a
pressing has is decided when the disc is built, and nothing can be revealed at
run time.

The credits screen has the music attribution (author, works, licence, link),
the project links behind their platform marks, and the QR code for the link hub.
After 20 seconds without a button the menu hands over to its attract mode
(`launcher/src/attract.rs`): the text and hints fade out and the camera tours the
shelf, lifting each case in turn, turning it to show its spine and then its back
cover (a blurb and two small screenshots, `back_<id>.art`, baked by
`menu-art ext`), and turning it home; the grid floor lights from the level
meter (each cell is one band, older rows further away), the light pools swell on
every beat and the PSoXide logo's X catches a sweep of light. The line at the foot
of the screen alternates between "press any button" and the music credit. Any
button ends it at once, on the case it was showing, and is not also taken as a
menu command.

The disc is meant for a DualShock in analog mode. The launcher reads port 1
through the SDK's `psx_pad::Controllers`, whose first poll of a pad locks it in
analog mode (an empty port is probed once in 60 polls); until the port holds one,
the menu shows a notice in English and Italian and ignores the buttons.

Choosing a program is an event: the case comes to the middle of the stage, its
cover swings open on the left hinge like a real jewel case, the disc lifts out
of the tray, flies to the middle of the stage and spins up (72 frames,
`launcher/src/launch.rs`). From the first of those frames the launcher stops the
song and sends the drive's head to the program's first sector, so the long seek
out of the music file happens during the animation (`launcher/src/chain.rs`).
The animation does not end in a flash or a fade: the chain loader that takes
over draws the same disc (the code is one file, `loader/src/disc_art.rs`, that
both the launcher and the blob include), carrying its spin-up and glow on from the
same frame number, so it turns at the same rate from the same
phase, with "LOADING" fading in under it in the menu's face, and keeps it
turning while the program streams in. It animates from the transport's `tick`
(after every sector, once per spin of a seek wait, every 4 KiB of the checksum
pass; at half the frame rate there, since that stretch is CPU-bound) between two
buffers, repainting only the parts the disc and label can
change, and dims the scene over the last 12 frames of the checksum pass so the
program takes over from a dark screen. The label's glyphs are sprites from the
menu atlas, which the launcher leaves in VRAM; the loader uses the launcher's
own two buffers (rows 0 and 240), not the rows below them where the atlas's
palette sits.

The menu's type is baked by `tools/menu-art` into one 4bpp atlas: the titles
and button labels are anti-aliased Michroma (12 and 9 px); everything small
(descriptions, footer hints, header, version labels, credits, back covers) is
Tiny5 at its own 8 px size, kept as whole pixels (1-bit), so it stays crisp when
a player scales the 320x240 picture up (a phone, a browser tab) and does not
smear the way the anti-aliased 9 px face it replaced did. Michroma and Tiny5
are SIL OFL; both sit in the editor's `psx-font/vendor/google-fonts`.

The menu's geometry and easing use no floating point and no 64-bit integers.
The case's picture, frame, brackets and glare all go through one GTE transform,
so a tilted case stays one object.

## Status

The combined-disc structural and Quake gates are verified headlessly. The
Quake gate uses the frontend's embedded-playtest path: the first executable
boot is HLE, while the launcher still reads the pressed table and chain-loads
the relocated guest from the built `.cue`. This is emulator evidence, not a
real-BIOS or original-console claim:

- the standard shelf holds seven programs including Cortex Ignition
- the relocated images of the real games stream from where they sit on the disc: the chain-load gate proves, for each
  program, the loader read its executable and the program read the disc after it (`hello-pack`, the early payload for
  this, reported ALL PASS 220 sectors in)
- two CD-DA discs on one image play 440 Hz and 1000 Hz respectively, so the
  second one's track base shifted it off track 2
- PSoXide Arcade owns the Goncharov song by
  [magikAAAAArp](https://www.youtube.com/@magikAAAAArp/videos), used with the
  band's permission; it is `MUSIC1.XA` inside the Arcade image and Magikarp
  Pong finds it through the relocated ISO

## Building

Install Rust through rustup, Make, Git, an authenticated GitHub CLI, Python 3
(for the editor and emulator repositories' own `bootstrap-components.py`,
which `make components` runs),
host C/C++ build tools, and `mipsel-none-elf-objdump` on `PATH`. The release
tools also call `rsvg-convert` (link icons), `flac` (browser delivery),
`trunk` and `butler` (public deploys) when those steps are run. Native frontend
builds on Ubuntu also need `pkg-config libasound2-dev libudev-dev
libxkbcommon-dev`; headless renderer checks need a working GPU backend, such
as Mesa Vulkan. Private repository/submodule access is required.

```sh
git clone --recurse-submodules https://github.com/EBonura/PSoXide-demo-disc.git
cd PSoXide-demo-disc
make components
make release-frontend
```

The host tools (receipts, release checks, menu-image cooking, the label and
its QR codes) are one Rust crate, `tools/disc-tools`. `make disc-tools` builds
it; the examples in this file call the binary as `disc-tools`, which is
`tools/disc-tools/target/release/disc-tools`, and `disc-tools help` lists its
subcommands. `make check` runs its tests.
Pressing needs the lineup's inputs under `RELEASE_INPUTS` (see "Release inputs"
below) and the authorized audio inputs in [audio/README.md](audio/README.md).
Nothing is rebuilt from the game submodules: a lineup takes each program as it
was already built and played.

`release-components.json` locks the SDK (which carries the engine) and the
emulator. Their source receipts are checked before building. The editor is not
a component: the Cortex programs are lineup inputs, built in the editor
repository, with their editor revision in the lineup's source block. The
launcher, loader, mkdisc and chainload-probe read the SDK crates, the engine
crates and the shared audio straight from `games/PSoXide-sdk`, so the shared
collection crates and the direct SDK dependencies resolve one physical source
path. `make components` checks the SDK and emulator checkouts against the pins
before building. The host disc packer
uses the same engine-owned catalog format and a separate SDK ISO dependency;
its Cargo graph does not link the guest renderer. Games and Quake use the same
locked SDK/engine tuple. Carousel geometry and the PSXDEMO1 wire format have one
engine owner, shared with Arcade; the format and layout constants are unchanged.

Each pressing receives a `.components.json` receipt containing all game
revisions, nested component locks, the emulator hash and the final image hashes.
The existing Quake and HL release receipts remain additional verification.
See [the repository map](docs/repositories.md) for ownership and dependencies.


## Release channels

One release is one `VERSION` (`v0.NN`) and a lineup pair,
`release/lineup-<VERSION>.json` (Public, for itch) and
`release/lineup-<VERSION>-private.json` (Private, the disc that is burned; Half-Life,
Hollow Knight, WipEout, Ocarina of Time, 360X and QD Up ride only here, and the Public edition is
never burned). One Make target per step replaces the old wrapper scripts:

```sh
make release-inputs-check VERSION=v0.53   # inputs under RELEASE_INPUTS, present, hashes verified
make press-public  VERSION=v0.53          # -> build/press/v0.53/public
make press-private VERSION=v0.53          # -> build/press/v0.53/private
make gates-public  VERSION=v0.53          # preburn check, program boots, chain-loads, Celeste navigation
make gates-private VERSION=v0.53          # preburn check, program boots, chain-loads
make install-public  VERSION=v0.53        # into the games library: temp name, sha256 verify, rename, provenance
make install-private VERSION=v0.53
make release-public-dry-run VERSION=v0.53 # stage and test both itch packages from the library Public disc
make release-public VERSION=v0.53         # the same, then asks for the version and runs butler
```

The release targets use the PGO emulator (`RELEASE_FRONTEND`, the one emulator
checkout's `target/pgo/release/psoxide-emulator`) and write the image, the release
and component receipts and the gate evidence beside each pressing. `PSOXIDE_LIB`
selects another library, `PRESS_ROOT` another output folder. The Private edition is
pressed for an 80-minute blank (359844 sectors) with a 4500 sector zero filler after
the last program; `mkdisc` fails with each program's share when a layout is over
`DISC_MAX_SECTORS`, and `make lineup-budget LINEUP=...` prints that table without
writing an image.

The optional programs of a lineup are chosen with flags (`HL=1 CS=1 HK=1 WO=1 OOT=1
HWT=1 CITADEL=1 RESTORED=1`, each independent; `RESTORED=1` adds 360X and QD Up, which have no
cover art yet and show with the launcher's plain cover); any flag makes the pressing Private. The disc name
gains `HL` when it carries Half-Life. `LEAVE_OUT="ARCADE PSXCEL"` drops those
entries with their shots, version and description.

## Pressing from a lineup

A lineup pressing takes each program exactly as it was built and played for the
PS1 games library, listed in `release/lineup-<version>.json` with its sha256,
source revision and build receipt. (Rebuilding every program from the submodule pins,
the old `make disc`, was retired on 2026-10-29.) Below the release channels:

```sh
make lineup-disc LINEUP=release/lineup-v0.40.json HL=1 CS=1 HK=1 \
     DIST=<out dir> FRONTEND=<frontend>
```

The Makefile cannot take a path with spaces in a prerequisite, so from a
checkout under "Application Support" run it through a space-free symlink and
pass `ROOT=<symlink>`. The disc is named `PSoXide Demo Disc HL <git describe>`,
so commit and tag first; a dirty tree names the disc `...-dirty`. The public
pressing comes from the same lineup without `HL=1 CS=1 HK=1`: it is named
`PSoXide Demo Disc <git describe>` and its receipt leaves the optional programs
out.

When a game gets a new build, the re-run is:

1. Edit that game's row in the lineup file: the new `cue` (or derived source),
   `cue_sha256`, `bin_sha256`, `version`, `source.revision`/`ref`, `build` and
   `receipt`. Nothing else in the repo changes for a game-only update. Half-Life,
   Counter-Strike, Hollow Knight, Quake, Cortex, VoXide and the Arcade are
   whole images taken as they are. Celeste and PSXcel ride as their image's
   boot EXE, and NitroXide is sliced to its data track.
   An input whose library build has since moved on can be lifted back out of
   the previous pressing with `from_disc` (see `disc-tools lineup`).
2. `make lineup-budget ...` with the same arguments: it verifies the lineup and
   prints the sector table without writing an image.
3. Commit, tag, `make lineup-disc ...`. The release and component receipts are
   written beside the image; `disc-tools lineup receipt` fails if any pressed entry
   differs from its lineup input.
4. `disc-tools chainloads --frontend F --cue C` (Cortex,
   Quake, Half-Life, Counter-Strike and Hollow Knight, each
   replayed twice and required byte-identical) and
   `disc-tools programs --frontend F --cue C --out D` (the rest), then
   look at a launch frame of every game.
5. `disc-tools celeste-nav --frontend F --cue C --out D`
   checks both Celeste games after launch from the actual pressing. It covers
   pause-menu quits and Select+Start with digital and analog pads, credits
   entry and Cross exit, then longer analog routes with held buttons and three
   successive game entries. The output directory must be
   new; it retains disc and emulator hashes, route commands, logs and frames.
   `--suite basic` selects the eight short routes and `--suite stress` the two
   longer ones. `--suite save` tests both analog carts after changing SFX
   volume in the pause menu, requires the changed setting in a fresh memory
   card file, then checks menu and credits navigation. All twelve routes run
   by default. A passing route confirms those emulated inputs only; it does
   not resolve a console-only controller failure.

6. `disc-tools audio-relocation --cue C --input NAME=CUE ...`
   (one `--input` per program that carries CD-DA, `--no-audio NAME` for the
   bare games) hashes every program track in the pressing against the cues
   they came from. The order of the programs' tracks
   is read from the disc table, so a reordered carousel needs no edit.

## Recent changes

Source snapshot **2026.09.05**: Documented the SDK, engine/editor, emulator and game revision pins used by the disc.
See the [changelog](CHANGELOG.md) for the remaining changes and published download versions.

## Maintenance notes: Cortex is off the disc

No Cortex program is pressed since v0.56 (`CORTEX` and `CITADEL` default to off; the v0.54 and v0.55 Private
lineups and every Public lineup up to v0.53 still list them and need `CORTEX=1` or `CITADEL=1` to re-press). Left in
place, unused and removable together: the `CORTEX IGNITION` and `CORTEX CITADEL` entries of `launcher/src/cover.rs`
with their art (their art is in the editor repository's `launcher-art/`), the shots
`assets/shots/cortex-*.png`, the `CORTEX_ARGS` and `CITADEL_ARGS` blocks and `CORTEX_*_DESC` in the Makefile, the
Cortex entries of `tools/disc-tools/src/chainloads.rs` (both optional targets) and the Public Cortex gate in
`tools/disc-tools/src/lineup.rs`, the Cortex line of `PRESSED_PROGRAMS` in `tools/mkdisc/src/main.rs`, and the Cortex
cases in `tools/menu-art`.
