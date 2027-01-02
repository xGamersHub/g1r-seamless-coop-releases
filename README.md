<div align="center">

# Gothic 1 Remake Seamless Co-op

**Two players. One Colony. Your own hero.**

Walk in together, fight together, loot together.
The host owns the world. Each of you keeps your own character.

[![Download latest](https://img.shields.io/badge/Download-latest%20release-c9a227?style=for-the-badge&logo=github&logoColor=white)](https://github.com/xGamersHub/g1r-seamless-coop-releases/releases/latest)
[![Report a bug](https://img.shields.io/badge/Bugs-Open%20an%20issue-8b1e3f?style=for-the-badge)](https://github.com/xGamersHub/g1r-seamless-coop-releases/issues)

![Latest version](https://img.shields.io/github/v/release/xGamersHub/g1r-seamless-coop-releases?label=latest&color=c9a227)
![Downloads](https://img.shields.io/github/downloads/xGamersHub/g1r-seamless-coop-releases/total?color=5b7c99)
![Status](https://img.shields.io/badge/status-beta-8b1e3f)

</div>

Fan project for **Gothic 1 Remake**. Each player needs their own Steam copy. Not affiliated with Alkimia Interactive or THQ Nordic.

> **Beta.** Expect rough edges, and please report what you find. Back up `%LOCALAPPDATA%\G1R\Saved\` before the first try.

---

## Why this is different

Most co-op mods give you a lobby and a new character. This one works like Elden Ring: you stay in **your own world**, and you step into your friend's when you want to.

| | |
|---|---|
| 🚪 **Drop in from your own world** | Load your save, then join your friend. No lobby, no new character. |
| 🛡️ **Keep your hero** | Your level, bag, armour and skills come with you. |
| 🏕️ **Share the Colony** | See the other player, hear them, fight the same NPCs, open the same doors and chests. |
| 🏠 **Come home again** | Leave when you want. Your own world is still there, as you left it. |
| 🔑 **Steam or password** | Steam friends join with nothing to type. Or use an address and a password. |
| 🔮 **Runes or keys** | Open, join and leave with three in-game runes, or with F8, F11 and F9. |

---

## Install (two minutes)

1. **[Download the latest release](https://github.com/xGamersHub/g1r-seamless-coop-releases/releases/latest)** and grab the zip from *Assets*.
2. Unpack it into your `Gothic 1 Remake` folder.
3. If the game closes on start, use the [UE4SS Enabler](https://github.com/BAH4EC/Gothic-1-Remake-UE4SS-Enabler).

The zip already includes UE4SS, so there is nothing else to download. If you already play with UE4SS mods, unpacking is enough.

Both players need the **same game version** and the **same mod version**.

Want the three runes? Set the Steam launch option to `-Mods="GothicSeamlessCoop"`. **F8**, **F11** and **F9** work without that.

---

## Play

Both of you load your own world first.

| Who | Do this |
|---|---|
| **Host** | Save once, then press **F8** or use the *Rune of the Open Barrier*. |
| **Guest** | Press **F11** or use the *Rune of Passage*. |
| **Go home** | Press **F9** or use the *Rune of the Sealed Barrier*. |

The host has to save once before the guest can join.

**Steam friends:** leave the settings alone.

**No Steam:** open
`G1R\Binaries\Win64\ue4ss\Mods\GothicSeamlessCoop\Scripts\seamless_settings.ini`
and use the same password on both PCs. The guest also writes the host's address.

---

## How it works

- The **host's world is the real one**: NPCs, fights, weather.
- **You still play your own hero.** A guest never writes over the host's saves.
- Everything between the two PCs is encrypted, and the host ignores anyone who doesn't know the password.

---

## Good to know

- Quests are not fully shared yet. Talks that an NPC starts can show for both.
- Some visual effects, such as the glow on a workstation, may not always show for the other player.
- Mostly tested on one PC with two game windows. Play between two real PCs is the big thing still to prove, so your reports help a lot.
- A game update can break the mod until a new version is out.

---

## Troubleshooting

| Problem | Try this |
|---|---|
| The game closes right after starting | Use the [UE4SS Enabler](https://github.com/BAH4EC/Gothic-1-Remake-UE4SS-Enabler). |
| Nothing happens when you press F8 or F11 | Check the mod folder is at `G1R\Binaries\Win64\ue4ss\Mods\GothicSeamlessCoop`, and that both of you are in a loaded world. |
| Guest can't join | The host must save once first, then open the world. Check you both run the same game and mod version. |
| Runes don't show up | Add `-Mods="GothicSeamlessCoop"` to the Steam launch options. |

---

## Found a bug?

[Open an issue](https://github.com/xGamersHub/g1r-seamless-coop-releases/issues) and tell us:

- whether you were **host** or **guest**,
- what you did just before it went wrong,
- what happened, and the game and mod versions.

---

## License

The mod packages are under the [MIT License](LICENSE). Gothic 1 Remake remains the property of its owners.
