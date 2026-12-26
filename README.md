<p align="center"><img src="assets/banner.png" alt="No Relationship for GTA VI" width="100%"></p>

<h3 align="center">Nothing breaks Jason and Lucia up. They stay Hot Together.</h3>

<p align="center">A <a href="https://github.com/letilav0/VISE">VISE</a> mod for GTA VI's <b>relationship</b> between Jason and Lucia.<br>It works on every PC port VISE supports (VODKA, LarpCity, Larp-AMD, VIctory-Bogdy, GIMZZY, ReVive, Kelvaroq, xmem on Linux, ...) and comes with a one-click Easy Setup.</p>

<p align="center"><a href="https://github.com/noburuboer/gta6-no-relationship/releases/latest"><b>Download the latest release</b></a> · <a href="https://github.com/noburuboer/gta6-relationship-editor">Relationship Editor</a> · <a href="https://github.com/noburuboer/gta6-no-honor">No Honor</a></p>

<p align="center"><img src="assets/milestone-1000.png" alt="Thank you for 1,000 downloads" width="75%"></p>

<p align="center"><sub>Thank you to everyone who downloaded it, starred it and told others. If it helped you, a ⭐ on GitHub helps other players find it.</sub></p>

## What it does

<img src="assets/social-preview.png" alt="No Relationship" width="100%">

- Jason and Lucia's relationship stays **Hot Together (4/4)**, the best of the four.
- Nothing the game counts against them makes it worse: the mod puts it back the next frame.
- There is nothing to set up: install it and play.
- While the story itself locks the relationship for a scene, the mod waits and takes over again after it.

Want to pick a different relationship yourself? Use **[Relationship Editor](https://github.com/noburuboer/gta6-relationship-editor)** instead.

## The four relationships

You see the relationship in the pause menu (**View**, or **V** on a keyboard) on the **JASON & LUCIA** page.

<table align="center">
<tr>
<td align="center" width="25%"><img src="assets/hearts/hot.png" width="80" alt=""><br><b>Hot Together</b><br><sub>4/4 · value 86 to 100</sub></td>
<td align="center" width="25%"><img src="assets/hearts/crazy.png" width="80" alt=""><br><b>Crazy in Love</b><br><sub>3/4 · value 61 to 85</sub></td>
<td align="center" width="25%"><img src="assets/hearts/partners.png" width="80" alt=""><br><b>Partners in Crime</b><br><sub>2/4 · value 21 to 60</sub></td>
<td align="center" width="25%"><img src="assets/hearts/empty.png" width="80" alt=""><br><b>Running on Empty</b><br><sub>1/4 · value 0 to 20</sub></td>
</tr>
</table>

The game keeps the relationship as a value from 0 to 100 and shows one of these four for it. No Relationship holds the value at 100.

## Works with

Every PC port VISE supports, with any launcher or none. All it needs is GTA VI **1.0.2.1** and [VISE](https://github.com/letilav0/VISE) (0.5 or newer; the Easy Setup installs the newest).

| Port | Install |
| --- | --- |
| **VODKA**, **VODKA-RDNA** | Easy Setup, or VODKA's own **Mods › VISE** tab and the script by hand |
| **LarpCity / CNF-Larp**, **Larp-AMD**, Smoothlarp, larp-more-better | Easy Setup (it picks the `bin` folder with `larp.exe`) |
| **VIctory-Bogdy** | Easy Setup (it finds the version the VIctory-Bogdy Launcher uses) |
| **GIMZZY**, **ReVive**, **DarlingLucia**, **Clancy**, **JustCity**, **Kestrel-Next**, Palmline, ReVIctory, Vesper, Darner, Foxhound, CoinTosser, LarpSandwich, LMB, Hustler, Yotikz, ViBox and the other runners VISE knows (60+) | Easy Setup |
| **Kelvaroq**, **Coroq** | Add VISE for Kelvaroq as a script hook ([VISE's guide](https://github.com/letilav0/VISE/blob/main/docs/kelvaroq.md)), then the Easy Setup puts the mod beside the hook |
| **VIctory-xmem / xmem**, **PengVIn** (Linux) | Install VISE with its `Install-VISE.sh`, then run `./install-linux.sh` from the release |

Tested in the game on VODKA; the other ports run the same VISE and the same game build.

## Did it work on your port?

Tell other players on **[No Relationship on PortWatch](https://portwatch-vi.xyz/mods/#no-relationship)**: click **Did it work?**, pick the build you played on and answer. Every answer puts your port on the mod's compatibility list.

## Install

### Easy Setup (recommended)

1. Download `NoRelationship-…-EasySetup.zip` from the [latest release](https://github.com/noburuboer/gta6-no-relationship/releases/latest).
2. Extract it (right-click it, then **Extract All**).
3. Double-click **Install No Relationship.cmd**.
4. Pick your runner when the setup asks, then start the game.

The setup:
- finds your runner (any of the ports above) wherever your launcher keeps it, or the VISE for Kelvaroq hook;
- installs or updates [VISE](https://github.com/letilav0/VISE) from its official releases, after checking the download's SHA-256 against VISE's own list (not for Kelvaroq, whose VISE hook has its own bundle);
- puts the mod in place, and shows how to [hide the game's pop-ups](#hide-the-pop-ups).

It needs no admin rights and changes nothing outside the runner's folder. **Uninstall No Relationship.cmd** removes the mod again.

> If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. The setup is a plain-text PowerShell script (`setup.ps1`) that you can read first.

### By hand

1. Install VISE: download `VISE-Runner-Bundle-…-windows-x64.zip` from [its releases](https://github.com/letilav0/VISE/releases), extract it and run `Install-VISE.cmd`.
2. Copy `scripts/no_relationship.luau` from `NoRelationship-….zip` into the `scripts` folder next to your runner's exe.
   Kelvaroq: into the `scripts` folder beside `vise_kelvaroq_hook.dll`. Linux: `./install-linux.sh` does it for you.
3. Start the game. A notice says No Relationship is on.
4. Optional: [hide the pop-ups](#hide-the-pop-ups).

## In the game

Open **VISE Menu** (**Insert**, or **F4** on older installs) › **Extensions & Custom Menus** › **No Relationship**:
- **Keep them Hot Together**: on or off. When it is off, the game's own relationship takes over from where it is.
- **Show the relationship**: what the JASON & LUCIA page shows now, and its value.

## Hide the pop-ups

The game can still show a small notice on the right when something hurts the relationship. With No Relationship on, it changes nothing: Jason and Lucia stay Hot Together.

To hide it, open this in the game:

> **Settings › UI › HUD Notifications › Relationship › Off**

It is the game's own setting, so it works on every port. You only do it once, and you can switch it back on in the same place.

## FAQ

**Which launchers and builds does it work with?**
All ports VISE supports, with any launcher or with none: see [Works with](#works-with). All you need is GTA VI **1.0.2.1** and VISE.

**I still see a relationship notice. Does the mod work?**
Yes. It is only the game's notice, and the relationship stays Hot Together. You can [hide the pop-ups](#hide-the-pop-ups).

**I can't find the menu.**
VISE 0.6 and newer open their menu with **Insert** (an older VISE that was updated keeps **F4**). On a controller: **LB + D-pad right**. Then **Extensions & Custom Menus**. `vise.log` beside your runner's exe has a line starting with `no relationship: ` once the mod runs.

**Does it change my save?**
The game saves the relationship the mod holds. If you uninstall the mod, your saves stay Hot Together and the game takes over from there.

**What if Relationship Editor is installed too?**
Relationship Editor decides and No Relationship waits. Keep only the one you want.

**Does it work with No Honor?**
Yes. No Honor holds the criminal profile and No Relationship holds the relationship: they touch different parts of the game.

**Is it single-player only?**
Yes. It only touches your own story save.

## How it works

Jason and Lucia's relationship is one value from 0 to 100 in the game's player manager. A moment after it changes, the game works out which of the four relationships it shows. Many of the game's scripts lower the value. No Relationship writes 100 back on the next frame. It does not patch the game or its files.

| Native (rage.tools name) | Hash | Use |
| --- | --- | --- |
| `PLAYER::_GET_RELATIONSHIP_VALUE` | `0x90E741FD01D39097` | reads the value (0 to 100) |
| `PLAYER::_SET_RELATIONSHIP_VALUE` | `0xE511D254B392363D` | writes the value |
| `PLAYER::_GET_RELATIONSHIP_STATE` | `0x079CC8ACD422F8FD` | the relationship the game shows (0 to 3) |
| `PLAYER::_IS_PROTAGONIST_RELATIONSHIP_LEVEL_LOCKED` | `0x7FDE211BF54D8DD8` | the story locks it: the mod waits |
| `PLAYER::_IS_PROTAGONIST_RELATIONSHIP_LEVEL_SUPPRESSED` | `0xD91F18C8268DCF73` | the story suppresses it: the mod waits |

The ranges were measured in the game, the same going up and down. The mod never calls the natives that change the save for good (`_LOCK_PROTAGONIST_RELATIONSHIP_LEVEL`, `_PERMANENTLY_SUPPRESS_PROTAGONIST_RELATIONSHIP`, `_SET_RELATIONSHIP_STATE`), and it leaves the limits the story puts on the value alone.

To build: `src/relationship.luau` is the script body, which it shares with Relationship Editor, and `setup/` holds the Easy Setup (`setup.ps1` for Windows, `install-linux.sh.in` for Linux). `python tools/build.py` writes `scripts/no_relationship.luau`, the release ZIPs and `SHA256SUMS.txt` to `dist/`.

## Credits

- **noburu**: the mod. Fluxer: `noburu#5904`. GitHub: [@noburuboer](https://github.com/noburuboer)
- [VISE](https://github.com/letilav0/VISE) by letilav0 and contributors: the script runtime, its menu and its installer
- [rage.tools GTA VI natives](https://github.com/ragetools/vi-natives): the research behind the natives

## License

MIT, see [LICENSE](LICENSE).

This repository holds no game files. It is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive. Grand Theft Auto VI and its logo are trademarks of Take-Two Interactive Software, Inc.
