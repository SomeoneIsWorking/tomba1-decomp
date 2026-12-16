# Save file and title menu

Read from DSPSUB2 (`SYSTEM/DSPSUB2.BIN`, at `0x800E7388`, SHA-1 `631440078f95b983bcff158554b2e072df41a7e9`) and
OPTSUB00 (`SYSTEM/OPTSUB00.BIN`, same base, landed as 7 sectors, SHA-256 `969ac141427e7c8d...`), names after
Tombi-Decomp (MIT), whose USA C for these functions this matches.

## The save image

`func_800E954C(slot)` (DSPSUB2) builds the 0xC00 bytes `memCardWriteFile` writes to `bu00:BASCUS-94236TOMBA-NN`
(`0x800E7468` and `TOMBA-%02d`, 15 files 00..14) in the buffer `0x800E1188` (cleared for 0x2000 bytes):

- before the copy it writes into GAME (`0x8009BCC8`): +0x954 = the 12 bytes at `0x800A53A8` (player position), sh
  +0x22 = 0, sb +0x12 = 1, sb +0x986 = `0x8009E744` (u16, the button configuration), sb +0x984 = `0x8009C9E4`, sb
  +0x985 = `0x8009E450`, sb +0x32 = `0x8009C97A` (u16);
- +0: `S`, `C`, 0x13, 0x01; +4: the 64-byte title `0x800E74F4` (`ＴＯＭＢＡ！　［００］　０００：００　Ｐ＝００　Ｌｅｖｅｌ０`) with
  fullwidth digits from the table `0x800F5424` (u32 pointers, digit n = 0x82, 0x4F + n): slot at +0x14, play time
  (GAME +0x08, 1/60 s; hours = t / 216000 mod 1000, minutes = t / 3600 - hours' whole count x 60) at +0x1C, +0x1E,
  +0x20 and +0x24, +0x26, lives (GAME +0x20) at +0x2E, level (GAME +0x13) at +0x3E;
- +0x44..+0x5F zero, +0x60 the icon CLUT `0x800F55CC` (0x20), +0x80 the icon `0x800F544C` (0x180);
- +0x200: GAME's 0x988 bytes; +0xBFF = `memCardStoreChecksum` (`0x800E9C54`): the XOR of +0x200..+0xBFE.

The load (`memCardFileListStep` `0x800E7ECC`, sub-state 9 then 10): `initGameConfig` (`0x800177D8`), read 0xC00
bytes, `memCardVerifyChecksum` (`0x800E9C94`), GAME = +0x200 (0x988 bytes), sb GAME+0x5BC = `0x8009E744`, GAME+0x10 =
GAME+0x11. The title's LOAD runs it from `gameLoadSaveState` (`0x8001A774`, gameMainTask's state 2): 0 loads the card
page and its sounds, 2 runs the page, 3 starts the field (GAME+0x14 = 0, GAME+0x07 = 0, `FUN_8001F110(0)`, record
+0x48 = 1, +0x4A = 1, +0x4C = 0, +0x4E = 0).

## The title menu

`loopTitleScreen` (`0x80019E68`, the title task `0x80019844` in record state 4) state 3 with step +0x4C = 0 turns the
selection +0x69 (0..2) with the pressed word `0x1F8001FC` (left 0x80, right 0x20; `updatePadInput` `0x800223E0`
builds it) and sets the carousel target +0x6B from `0x80076E80` {0xE4, 0xAC, 0x74}; step 1 eases the angle +0x6A
by 4 a frame. Cross or Start (0x4008): 0 NEW GAME (+0x68 = 0, `setTask(gameMainTask)`), 1 LOAD GAME (+0x68 = 1), 2
OPTIONS (+0x48 = 2).

OPTSUB00 `titleDrawMenuCarousel` (`0x800E8E78`, angle, selection) walks the s16 glyphs `0x800E95E4` (0 a space,
-3 the end; glyph = letter - 'A' + 0x20; three spaces, NEW GAME, 7 spaces, LOAD GAME, 9 spaces, OPTIONS) at 4 angle
units each from the angle: a glyph whose (angle + 0x20) & 0xFF < 0x40 is drawn flat at its place in that front run,
the others on the ring, through `titleDrawCarouselGlyph` (`0x800E90CC`, glyph, place or angle, -1 or 4, palette)
with one palette byte per drawn glyph from `*0x800E9CFC` (USA: 4, 1, 6 by word). With step 0 it draws the arrows
through `titleDrawString` (`0x800E8B6C`, item, 0, 1, 1), item {x, y 0xA6, tp 6, string, font `0x800E9348`,
palette}: selection 0 right (0xCC), 1 left (0x64) and right (0xD0), 2 left (0x70); left string `*0x800E9C9C` and
palette `*0x800E9D00`, right `*0x800E9CA0` and `*0x800E9D04`.
