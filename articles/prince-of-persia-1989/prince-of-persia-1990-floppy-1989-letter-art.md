# Forgotten Disk Image Unmasks 40-Year-Old *Prince of Persia* Secret

![](./assets/hero_image.png)

A shipped 1990 game disk was not supposed to carry a freelancer's confession. It also should not have kept a studio's failed port or a debate over the hero's skin tone. Sector-by-sector cloning handed all of it to anyone who bothered to look. I was testing [FloppoScope](https://github.com/0ldStaph/FloppoScope), my browser-based floppy analyzer, on Internet Archive images. Disk 1 of [*Prince of Persia* v1.1 for MS-DOS](https://archive.org/details/prince-of-persia-v-1.1-1990-broderbund-software-inc.-kfx-360k/) looked routine at first. Past the game files, 119 KB of unallocated space was still full of data.

![Screenshot of disk1.ima in FloppoScope's file list showing high-level image details](./assets/image_list.png)
*Screenshot of disk1.ima in FloppoScope's file list showing high-level details.*

## Glowing Pink Sectors Hide a 1989 Confession

FloppoScope colors sectors by density and flags ASCII text in bright pink. On this image, the final third was full of 238 unmapped sectors. Compressed blocks were broken up by pink text streaks. Flipping on **Show sectors -> Unmapped** dimmed the retail game files. A 913-byte note stood out in the pink sectors. It was an August 21, 1989 letter from freelance artist [Jim St. Louis](https://www.oldgames.sk/en/person/james-st-louis) to creator [Jordan Mechner](https://en.wikipedia.org/wiki/Jordan_Mechner).

![Dimming the 1990 retail files leaves 119 unmapped clusters glowing, and clicking a single pink sector reveals a forgotten 1989 letter inside the hex view.](./assets/disk_layout.png)
*Dimming the 1990 retail files leaves 119 unmapped clusters glowing, and clicking a single pink sector reveals a forgotten 1989 letter inside the hex view.*

```text
               8/21/89


Hi Jordan,

   Here are files in various degrees of completion, which will be obsolete by
the time you receive them.  Even so, I want to get occasional sets out by mail
just in case the building burns down or whatever.

   I was unable to log in on the BBS that was supposed to be up until this
morning.  I haven't heard from Tony yet today, so I don't know why.  Oh well.

   More soon!  There's nothing pressing for all of my time, so progress has
been steady, and should remain so.

   I won't exceed the estimate of 120 hours even if it takes longer, since
that is at the high end of such retouching work.  I'm experimenting a lot,
and some of it is familiarizing me with the weird IBM color palette, so
I'm enjoying it and learning useful things.

   Later...






               Jim St. Louis
               POB 100
```

It's peak late-80s dev workflow. Backups went out by snail mail in case of a building fire. A downed BBS got an "Oh well." A freelancer capped his own 120-hour retouching quote while fighting EGA's color limits.

## One Floppy, Three Eras, and a Dev's Fingerprint

Per Mechner's published journals (*The Making of Prince of Persia: Journals 1985-1993*), St. Louis (ex-Atari and Lucasfilm) was initially floated alongside Doug Greene for the MS-DOS port in spring 1989. After scheduling friction and a formal split on June 19, 1989, Broderbund brought coding in-house under [Lance K. Groody](https://www.linkedin.com/in/lancegroody), while St. Louis stayed on to convert Apple II character animations into 16-color EGA Deluxe Paint (`.LBM`) sheets.

Tracing `disk1.ima`'s structures shows how multiple eras stacked up on one piece of magnetic media:

* **1985-1987 leftovers:** An MS-DOS 2.11 boot record (`PSA 1.04`) at LBA 701, 1985 PC-DOS 3.10 directory remnants inside `E2B2.LBM` slack at LBA 593, and July 1987 Logitech mouse driver fragments.

* **August 21, 1989 (`JSL GRAPHIC`):** St. Louis's mailed disk with 16 sprite sheets and `README`, later showing up as a deleted `0xE5` entry (`.SL GRAPHIC`).

* **June-July 1990 (`P O'PERSIA` v1.1):** Reformatted on June 11, 1990 with Norton Safe Format (`IBM PNCI`), which wrote a `FRECOVER.DAT` undo snapshot of the 1989 boot sector, FAT, and directory before the game build (and July 10 `INSTALL.EXE`) went on.

Slack space even caught a workstation fingerprint: a stray `AUTOEXEC.BAT` fragment at the end of `IBM_SND1.DAT` referencing Microsoft C, MASM, `dosedit`, `mouse.com`, and [BRIEF](https://en.wikipedia.org/wiki/Brief_\(text_editor\)) with `-mLKG`, pointing straight at Groody's rig.

![File slack space](./assets/file_slack_space.png)
*File slack space with ASCII preview.*

![Developer's AUTOEXEC.BAT fragment (-mLKG) caught in slack space](./assets/ram_slack_in_ibm_snd1.dat.png)
*Developer's AUTOEXEC.BAT fragment (-mLKG) caught in slack space.*

![Current Norton Safe Format's IBM PNCI boot sector vs saved MS-DOS 2.11 boot sector](./assets/frecover_snapshot.png)
*Current Norton Safe Format's IBM PNCI boot sector vs saved MS-DOS 2.11 boot sector.*

![Saved root directory inside FRECOVER.DAT](./assets/frecover_directory.png)
*Saved root directory inside FRECOVER.DAT.*

## Unreleased Sprites Survive a Double Erasure

Following the `FRECOVER` allocation map recovered four intact `.LBM` sheets plus a partial fifth. `E2B1.LBM`, `E2B2.LBM`, and `E3A1.LBM` (saved between 2:12 AM and 2:22 AM on August 21) stack monochrome Apple II rotoscopes above neon-magenta and yellow EGA test passes, complete with vertical striping.

| E2B1.LBM | E2B2.LBM | E3A1.LBM |
| :---: | :---: | :---: |
| ![E2B1 sprite sheet](./assets/E2B1_4x.png) | ![E2B2 sprite sheet](./assets/E2B2_4x.png) | ![E3A1 sprite sheet](./assets/E3A1_4x.png) |

*Raw Apple II-to-PC sprite conversions (`E2B1`, `E2B2`, `E3A1`) showing monochrome frames paired with early EGA passes.*

`E1A1J1.LBM` (dated August 16 and signed `E1A1.LBM jsl 8/89`) is the standout: 22 running frames testing darker skin tones, bold outfits, and dithered cloth textures, annotated in a green box arguing that Persians shouldn't be snow-white and pointing red arrows at his preferred dithered brush work.

![E1A1J1 sprite sheet](./assets/E1A1J1_4x.png)
*`E1A1J1.LBM` (August 16, 1989): St. Louis's color and dither pitch to Mechner.*

In the shipped game, the Prince kept high-contrast white and blonde styling. That helped him pop against dark bricks. Worse, Mechner's journals say he spent two weeks in January 1990 redrawing and recoloring the character animations himself. Even so, St. Louis stayed in the credits alongside Leila Bronstein and Avril Harrison. Mechner's rewrite and the June 1990 reformat overwrote the art twice. Sector-level duplication still shipped the scraps.

## X-Ray Recovery Built Straight Into FloppoScope

To automate what started as hex-clicking, FloppoScope now bundles a few low-level passes:

* **Two-stage unmapped recovery:** Parses `FRECOVER`-style snapshots into `[Unmapped Recovered]/FRECOVER`, then signature-carves remaining clusters into `[Unmapped Recovered]/Carved`.

* **Slack & raw search:** Flags non-zero RAM/cluster slack (surface-leveling the `-mLKG` snippet and DOS 3.10 tail) alongside whole-image ASCII/hex queries.

* **Boot-sector diffing:** Compares saved snapshot boot sectors against LBA 0 with OEM tags like `IBM PNCI` and `PSA 1.04`.

![FloppoScope's Filesystem tab](./assets/E1A1J1_file_preview.png)
*Unmapped recovery in FloppoScope's file browser with `.LBM` previews and export.*

Toggle on unmapped recovery and the 1989 folder sits right next to `PRINCE.EXE`, ready for preview or ZIP export. St. Louis figured his files would be obsolete by the time they arrived--he just didn't expect them to ride retail master copies for nearly four decades.

What other secrets are out there hiding in plain sight?
