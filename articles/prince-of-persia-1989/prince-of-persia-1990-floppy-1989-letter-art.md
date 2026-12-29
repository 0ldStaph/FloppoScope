# Finding a 1989 Letter and Unreleased Art in the Unallocated Sectors of a 1990 Prince of Persia Floppy

![](./assets/hero_image.png)

I was simply testing [FloppoScope](https://github.com/0ldStaph/FloppoScope) (my browser-based floppy disk analyzer) on a batch of classic disk images downloaded from the [Internet Archive](https://archive.org/).

Then I dropped in Disk 1 of the original [*Prince of Persia* v1.1 for MS-DOS](https://archive.org/details/prince-of-persia-v-1.1-1990-broderbund-software-inc.-kfx-360k/).

On the surface, it looked completely ordinary: 360 KB (5.25" DD), 40 cyl x 2 heads, 9 x 512 B image with no issues detected. However, the image revealed 119 KB of unmapped data.

![Screenshot of disk1.ima in FloppoScope's file list showing high-level image details](./assets/image_list.png)
*Screenshot of disk1.ima in FloppoScope's file list showing high-level details*

## A Flash of Pink in the "Empty" Space

FloppoScope paints every track and sector across both sides of a virtual floppy, coloring each wedge by data density and flagging bursts of readable ASCII text in bright pink. On a genuinely blank region of a disk, those outer rings fade into flat gray filler.

On the *Prince of Persia* v1.1 disk, the entire outer third was packed with 238 unmapped sectors - dense bands of compressed data broken up by unmistakable streaks of pink text. Switching on FloppoScope's **Show sectors -> Unmapped** spotlight dimmed the 1990 retail game into the background and left supposedly empty sectors glowing in isolation.

![Dimming the 1990 retail files leaves 119 unmapped clusters glowing, and clicking a single pink sector reveals a forgotten 1989 letter inside the hex view.](./assets/disk_layout.png)
*Dimming the 1990 retail files leaves 119 unmapped clusters glowing, and clicking a single pink sector reveals a forgotten 1989 letter inside the hex view.*

Curious, I clicked straight onto one of those bright pink sectors to open the sector inspector, and I was floored by what stared back out of the raw bytes:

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

Sitting untouched inside a 1990 retail game disk was an unindexed, 913-byte letter from freelance artist [Jim St. Louis](https://www.oldgames.sk/en/person/james-st-louis) to *Prince of Persia* creator [Jordan Mechner](https://en.wikipedia.org/wiki/Jordan_Mechner), written from Graton, California, weeks before the original Apple II version even hit store shelves.

It reads like a dispatch from another era of game development. Before GitHub, cloud storage, or reliable email, off-site backup meant mailing physical floppies across California to outrun a building fire, and shrugging "Oh well" when a dial-up Bulletin Board System went offline. In a disarming moment of freelancer candor, St. Louis even capped his own bill at 120 hours because he was having too much fun experimenting with the rigid, garish 16-color EGA palette.

## How Jim St. Louis Entered the Picture

Jordan Mechner's published development journals (*The Making of Prince of Persia: Journals 1985-1993*) fill in the missing backstory behind this disk - and reveal that St. Louis was originally hired for a much bigger role than retouching sprites.

In late March 1989, as Broderbund pushed for an MS-DOS conversion to follow the Apple II original, veteran programmer Doug Greene was reluctant to tackle the PC port alone and recommended his friend Jim St. Louis, a seasoned hacker who had previously worked at Atari and Lucasfilm. After an early April meeting at Greene's place in Cazadero, Mechner struck a deal on April 4, 1989 (adjusted a few days later to a six-week trial period) for Greene and St. Louis to build the MS-DOS version. By late April and early May, they were setting up their IBM development hardware and visiting Broderbund.

The programming partnership unraveled quickly. By the end of May 1989, St. Louis was getting pulled back into last-minute fixes on an Atari project, frustrating Greene and slowing the conversion to a crawl. Although St. Louis resumed work briefly in early June, Mechner grew increasingly uneasy about how the port was going and formally pulled the plug on the programming arrangement with Greene and St. Louis on June 19, 1989.

Within weeks, Broderbund brought the MS-DOS coding in-house under staff programmer [Lance K. Groody](https://www.linkedin.com/in/lancegroody), who officially signed on in mid-July 1989. Even after exiting the programming contract, however, St. Louis stayed involved on the art side - taking on the job of converting Mechner's Apple II character animations into 16-color EGA sprites. A month later, on August 21, 1989, he wrote that `README` note and dropped his work-in-progress floppy in the mail.

## Multiple Lives on One Piece of Plastic, and a Programmer's Fingerprint

Peeling back the rest of `disk1.ima` turns that single 5.25-inch floppy into a physical timeline of late-1980s software production:

- **1985-1987 (Prior DOS media):** The unformat snapshot preserves an older Phoenix Software Associates OEM MS-DOS 2.11 boot record (`PSA 1.04`) at LBA 701, while file slack at LBA 593 inside `E2B2.LBM` retains leaked 1985 PC-DOS 3.10 directory entries (`KEYBSP.COM` through `ATTRIB.EXE`). By July 1987, the disk had been used as a Logitech mouse driver disk, leaving behind faint menu fragments and `M123.SCR` remnants (`1987-07-30`).
- **August 21, 1989 (`JSL GRAPHIC`):** Jim St. Louis repurposed the disk, labeled it `JSL GRAPHIC` (still visible in LBA 5 as the deleted `0xE5` entry `.SL GRAPHIC`, dated `1989-08-21 11:52:20`), loaded it with 16 Deluxe Paint sprite sheets plus his `README` letter, and mailed it to Mechner. Because Broderbund's in-house PC team was handling the DOS port, St. Louis's art floppy naturally migrated onto Lance Groody's desk.
- **June-July 1990 (`P O'PERSIA` v1.1):** Ten months later, on the afternoon of June 11, 1990 - over two months after the original IBM version signed out of QA on March 29, 1990 - someone in Broderbund's PC studio needed a 360 KB disk for a *Prince of Persia* v1.1 build, grabbed St. Louis's old art backup off the pile, and reformatted it.

Even the programmer's workstation left a fingerprint behind: tucked into the slack bytes at the tail end of `IBM_SND1.DAT` sits a stray fragment of a DOS `AUTOEXEC.BAT` configured for Microsoft C, Microsoft Macro Assembler, `dosedit`, `mouse.com`, and the [BRIEF](https://en.wikipedia.org/wiki/Brief_(text_editor)) programmer's editor launched with a personal macro flag: `-mLKG`. Those initials, paired with a full PC C-and-assembly toolchain, point straight at Lance Groody's machine.

![File slack space](./assets/file_slack_space.png)
*File slack space with ASCII preview*

![Developer's AUTOEXEC.BAT fragment (-mLKG) caught in slack space](./assets/ram_slack_in_ibm_snd1.dat.png)
*Developer's AUTOEXEC.BAT fragment (-mLKG) caught in slack space.*

Best of all, the boot sector carries the tag `IBM PNCI` - Peter Norton Computing, Inc., the signature of Norton Safe Format. At 3:43 PM on June 11, 1990 - just two minutes before the floppy was relabeled `P O'PERSIA` (bumping `JSL GRAPHIC` to a deleted `0xE5` slot) and loaded with the June 11 `PRINCE.EXE` build, later updated with a July 10 `INSTALL.EXE` - Norton Safe Format quietly tucked a complete emergency "undo" snapshot (`FRECOVER.DAT`) of St. Louis's 1989 boot sector, directory, and allocation table onto the far edge of the disk.

![Current Norton Safe Format's IBM PNCI boot sector vs saved MS-DOS 2.11 boot sector](./assets/frecover_snapshot.png)
*Current Norton Safe Format's IBM PNCI boot sector vs saved MS-DOS 2.11 boot sector*

Because the 1990 game only filled about two-thirds of the floppy, the final third, along with that entire 1989 treasure map, survived completely intact. And because disk duplicators of the era cloned master floppies sector-for-sector without wiping unused space, Jim St. Louis's letter and unfinished art quietly hitched a ride onto shipped copies of *Prince of Persia* v1.1.

![Saved root directory inside FRECOVER.DAT](./assets/frecover_directory.png)
*Saved root directory inside FRECOVER.DAT*

## The Prince That Almost Was - and Why Jim's Art Vanished Twice

Following that hidden 1989 allocation map pulled four complete, pixel-perfect Deluxe Paint (`.LBM`) sprite sheets, plus a partial fifth, out of the unallocated space.

Three of the intact sheets - `E2B1.LBM`, `E2B2.LBM`, and `E3A1.LBM`, saved between 2:12 AM and 2:22 AM on August 21, 1989 - capture the raw halfway point between two legendary computers. Across dozens of frames of the Prince hanging from ledges, crouching, walking, and landing, Mechner's stark white-on-black Apple II rotoscoped silhouettes sit stacked directly above neon-magenta and yellow PC test conversions, still streaked with vertical black striping left over from the Apple II's display hardware.

| E2B1.LBM | E2B2.LBM | E3A1.LBM |
| :---: | :---: | :---: |
| ![E2B1 sprite sheet](./assets/E2B1_4x.png) | ![E2B2 sprite sheet](./assets/E2B2_4x.png) | ![E3A1 sprite sheet](./assets/E3A1_4x.png) |

*Saved between 2:12 AM and 2:22 AM on August 21, 1989: raw Apple II-to-PC sprite sheet conversions (E2B1, E2B2, E3A1) showing Mechner's original monochrome frames paired with early magenta-and-yellow EGA color passes.*

Then you open the fourth file, `E1A1J1.LBM` - dated five days earlier and signed `E1A1.LBM jsl 8/89` in the corner - and it stops you cold.

![E2B1 sprite sheet](./assets/E1A1J1_4x.png)
*`E1A1J1.LBM` (August 16, 1989): Jim St. Louis's painted color pitch to Jordan Mechner, experimenting with darker skin tones, bold outfits, and dithered cloth textures across 22 running frames.*

Across 22 frames of the Prince at a full sprint, St. Louis turned the sprite sheet into a direct visual pitch. Rather than leaving the hero as a stark white figure, he painted a rapid-fire runway of bold alternatives: rich dark skin tones and black hair, vivid magenta tunics, pink-striped trousers, deep blue outfits, and intricately woven red-and-blue fabrics.

Painted right over the top of the canvas in a blazing green box, St. Louis makes his case straight to Mechner:

> "No race on Earth is snow-white. Caucasians are pink. Persians are most often dark like this:"

And below it, with hand-drawn red arrows pointing straight at his favorite textured frames, he adds:

> "My own preference is to use A sweeping dithered brush to simulate cloth."

Anyone who played the 1990 MS-DOS classic knows how the debate ended: the final Prince kept his famous bright white outfit and blonde hair, designed to pop cleanly against dark dungeon bricks. What Mechner's journals reveal, however, is that St. Louis's color pitch wasn't the only thing left behind.

In late January 1990 - five months after St. Louis mailed this disk - Mechner sat down at an IBM machine in Lance Groody's and Brian Eheler's offices expecting to spend a couple of days polishing St. Louis's EGA character animations. Instead, he was dismayed by how rough the conversions looked and realized he had to overhaul them completely. Over two grueling weeks, Mechner redrew and recolored the character frames himself, in some cases going all the way back to his original Apple II artwork.

Because Mechner worried about hurting St. Louis's feelings if he saw his work erased from the finished game, **James St. Louis** kept his graphics credit alongside Leila Bronstein and Avril Harrison when the IBM version finally signed out of QA on March 29, 1990. That gives this recycled floppy an extraordinary irony: St. Louis's EGA character art was overwritten *twice* - first artistically by Mechner in January 1990, and then physically when the disk was reformatted in June 1990. Almost none of his original animations survived intact in the shipped `PRINCE.DAT`, yet his raw August 1989 `.LBM` sheets hitchhiked out of the studio inside the unallocated sectors of the retail disk itself.

## Building Low-Level Forensics Straight Into FloppoScope

Stumbling onto that pink streak of 1989 text - and realizing an entire hidden art archive was sitting right next to it - changed what I wanted FloppoScope to be. Spotting unmapped sectors visually was already exciting, but extracting them shouldn't require digging through raw hex by hand.

Now FloppoScope supports those exact forensic workflows directly:

- **Automatic unmapped file recovery:** Whenever you drop a FAT disk image onto FloppoScope, a two-stage recovery engine automatically sweeps its unallocated space. First, it looks for forgotten safe-format snapshots like `FRECOVER` to resurrect exact original filenames, timestamps, and intact or partial cluster chains inside a virtual `[Unmapped Recovered]/FRECOVER` folder. Next, it carves any remaining unclaimed clusters by file signature - images, executables, MIDI sequences, archives, and plain text - placing them under `[Unmapped Recovered]/Carved`.
- **File slack-space inspection & raw disk search:** FloppoScope scans the trailing clusters of live and recovered files for non-zero RAM slack and cluster slack (surfacing Lance Groody's `-mLKG` `AUTOEXEC.BAT` snippet and the 1985 PC-DOS 3.10 directory tail automatically), while a disk-wide ASCII/hex search sweeps the entire raw image in one pass.
- **Snapshot boot-record diffing & vintage OEM database:** Whenever an unformat snapshot preserves an older boot sector, FloppoScope diffs it side by side against LBA 0 and annotates vintage OEM tags like `IBM PNCI` and `PSA 1.04`.

![FloppoScope's Filesystem tab](./assets/E1A1J1_file_preview.png)
*Unmapped recovery built directly into FloppoScope's file browser: the 1989 `FRECOVER` snapshot appears automatically alongside the 1990 game, complete with live `.LBM` image previews and one-click file download.*


Opening `disk1.ima` in FloppoScope now feels like flipping on an X-ray machine. Right alongside `PRINCE.EXE` in the regular file browser - controlled by a single "Show unmapped recovered" toggle - Jim St. Louis's August 1989 folder appears automatically. Click `README`, and his letter fills the preview pane. Click `E1A1J1.LBM`, and his green artist boxes and running Princes appear immediately, while their surviving 1989 clusters light up on the disk map and can be exported to a ZIP in one click.

When Jim St. Louis sealed his envelope in August 1989, he warned Jordan Mechner that everything on the disk would already be "obsolete by the time you receive them". He couldn't have known how right he was: five months later Mechner would redraw the animations from scratch, and eleven of the sixteen sprite sheets would be overwritten when the 1990 build took over the floppy. Yet because someone at Broderbund ran Norton Safe Format on a June afternoon - and because a flash of pink on a disk map refused to let "empty space" stay invisible - those throwaway 2 AM experiments hitchhiked out of the studio and survived nearly four decades to tell their story.