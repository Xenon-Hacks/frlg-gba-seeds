# FireRed and LeafGreen title-screen seeds for Game Boy Advance

Title-screen seeds for the English Game Boy Advance versions of **Pokémon FireRed and LeafGreen**, version 1.0 only. For every one of the 65,536 seeds there is at least one way to get it, in each game.

For Nintendo Switch, use [frlg-switch-seeds](https://github.com/Xenon-Hacks/frlg-switch-seeds). The seeds are different there.

## What was checked, and what was not

- **Checked on a New 3DS running the game through open_agb_firm:** 92 test runs in LeafGreen and 149 in FireRed, a few of them repeating the same seed. Every run gave the seed computed on the PC.
  - 202 of these 241 runs (72 in LeafGreen, 130 in FireRed) used a way that is listed here, and gave the seed listed here. 16 of them were on later title screens: 10 on number 4, 2 on number 6 and 4 on number 11.
  - The other 39 used ways that are not listed here: 17 with a button held at startup, 20 with a second button, and one per game on the first title screen after the lists end, where the seeds repeat.
- **Computed on a PC:** everything else.
- **Not checked:** an original Game Boy Advance, a DS, and any version other than English 1.0.

## What decides the seed

- the frame on which you press the button at the title screen
- the Sound and Button Mode saved in the game's options
- the button: A, START, or L (L only with Button Mode L=A)
- whether you **hold** the button or **tap** it. The two usually give different seeds.
  - **Held:** keep it down until the title screen is gone.
  - **Tap:** press and let go straight away. The tables were computed with a press of 4 frames. On FireRed a press of a single frame can be missed by the game.

## The save file matters

These lists are for a save with **both save slots filled**, which means the game has been saved at least twice. The game checks the save before the intro, so with one filled slot or no save the title screen comes at another moment and these lists do not fit.

## Files

`leafgreen/` and `firered/` hold 112 tables with 273,056 rows, named `<game>-title<NN>-<held|tap>.csv`. They cover LeafGreen title screens 1 to 35 and FireRed title screens 1 to 21, every frame from the first to the last on which a press counts, for all 14 combinations of settings and button.

- **title NN** is which showing of the title screen it is. If you press nothing, the intro and the title screen repeat. 01 is the first.
- Each file has two header rows, then one row per frame:

| Column | Meaning |
|---|---|
| Seed index | the row number, from 0 |
| Frame | the frame on which the button goes down |
| Time (ms, GBA) | the same moment in milliseconds after power-on, calculated from the frame |
| Time (ms, DS Slot 2, calculated, not tested on a DS) | the same frame in milliseconds for the cartridge in Slot 2 of a DS or DS Lite, calculated from the frame |
| the other 14 columns | the seed for each Sound / Button Mode / button |

Two more files per game list one way for each of the 65,536 seeds. They answer different questions, and both show the wait from power-on to the press:

- **`<game>-one-button-per-seed.csv`:** the earliest moment at which you only have to hold one button, however long the wait is. Where holding never gives the seed, it lists the earliest tap. The longest wait is 35:45 (minutes:seconds) in LeafGreen and 25:17 in FireRed.
- **`<game>-short-wait-per-seed.csv`:** a way on title screens 1 to 4, so at most about 5 minutes, but some of these ways also need a button held at startup or a second button.

If the wait in the first file is too long for you, look the seed up in the second.

One button:

| | LeafGreen | FireRed |
|---|---|---|
| one button, held | 65,536 | 65,512 |
| one button, tapped | 0 | 21 |
| no such way: taken from the short-wait list | 0 | 3 |
| one button, wait up to 1 minute | 14,747 | 13,920 |
| one button, wait up to 2 minutes | 26,972 | 25,902 |
| one button, wait up to 5 minutes | 52,168 | 51,036 |
| one button, wait up to 10 minutes | 62,860 | 62,405 |
| one button, wait up to 15 minutes | 65,010 | 64,847 |
| one button, wait up to 20 minutes | 65,435 | 65,403 |

Short wait:

| | LeafGreen | FireRed |
|---|---|---|
| seeds listed | 65,536 | 65,536 |
| hold the button | 59,624 | 59,236 |
| tap the button | 5,586 | 5,923 |
| second button needed | 326 | 377 |
| of all these: also hold a button at startup | 31,258 | 31,651 |
| on title screen 1 | 51,688 | 50,655 |
| on title screen 2 | 11,689 | 12,867 |
| on title screen 3 | 1,892 | 1,737 |
| on title screen 4 | 267 | 277 |

- **Also hold at startup:** hold this button too, and let go of it when the title screen is showing, before you press. "From power-on" means it is already down when you switch the game on. "From the black screen" means you press it on frame 460, about 7.7 seconds after power-on.
- **Second button:** press A and START on the listed frame. Keep START down until the title screen is gone, and let go of A on one of the frames listed in the last column, counted from the press. This is hard to do by hand.

`firered-51-frames.csv` is explained below.

## Frame numbers

Frame 1 is the first frame after power-on. One frame is 280,896 / 16,777,216 of a second, about 16.74 ms. The first press that counts on title screen 1 is frame 2009, and the last is 4446. The title screen comes back every 4,323 frames in LeafGreen and every 4,325 in FireRed.

The lists stop at title screen 35 in LeafGreen and 21 in FireRed because the seeds repeat after that: the next title screen gives the seeds of the first one again, each with the same fixed number added. This was compared on a sample of 52 frames on each of the next two title screens, in all settings.

[Ten Lines](https://github.com/lincoln-lm/ten-lines) counts differently: its first row is frame 2031 where this list says 2009. Add 22 to a frame here to get its number.

The times are calculated, not measured with a stopwatch. Calibrate your timer as usual.

**DS and DS Lite, cartridge in Slot 2:** a DS runs these games a little slower, about 16.76 ms per frame. The DS column uses 16,756,991 / 280,896 frames per second, which is the exact form of the rounded 59.6555 in the "NDS - Slot 2" setting of [EonTimer](https://github.com/DasAmpharos/EonTimer). It leaves out the time the DS itself needs before the game starts, so take care of that with your timer's calibration. These times are calculated and were not tested on a DS, and neither were the seeds. The Wait column is for the GBA; on a DS the longest waits are about 2 to 3 seconds longer.

**New 3DS with open_agb_firm:** these games ran at 59.656 frames per second on one New 3DS, measured against its own clock over 15 minutes in each game. That matches the DS rate above, so the times in the DS column also fit there, again leaving out the time before the game starts.

## 51 FireRed seeds that differ from the published list

For 51 entries on 50 frames of the first title screen, FireRed gives a different seed here than in the published FireRed list. Frame 2302 is listed twice, for A and for L. The 3DS gave the value listed here in 51 of 51. This was not checked on an original Game Boy Advance, and the reason for the difference is not known. The 51 entries are in `firered-51-frames.csv`.

## Credits

- **[Ten Lines](https://github.com/lincoln-lm/ten-lines)** by Lincoln (lincoln-lm), for the tool and the published lists it brings together.
- **[imablisy](https://github.com/notblisy)**, who created and improved the seed farming process, and **po** and **[10BenAgain](https://github.com/10BenAgain/Seed-Farm-Bot)**, who farmed the published LeafGreen list.
- The Pokémon RNG community, whose years of published research made this possible.

The published lists are not copied here. They were used for comparison.

## License

MIT, see `LICENSE`. Use the lists in your own tools; a mention is welcome.

This is a fan project by Xenon-Hacks, for information only. It is not affiliated with, endorsed or sponsored by Nintendo, GAME FREAK or The Pokémon Company. Pokémon and the names of the games are trademarks of their owners. No game code is included.
