<p align="center">
  <h1>Gothic 1 Remake Seamless Co-op</h1>
  <p><strong>Two players. One Colony. Your own hero.</strong></p>
  <p>
    Walk in together, fight together, loot together.<br>
    The host owns the world. Each of you keeps your own character.
  </p>
  <p>
    <a href="https://github.com/xGamersHub/g1r-seamless-coop-releases/releases/download/v18.3/GothicSeamlessCoop-v18.3-runes.zip"><img alt="Download v18.3" src="https://img.shields.io/badge/Download-v18.3-c9a227?style=for-the-badge"></a>
    <a href="https://github.com/xGamersHub/g1r-seamless-coop-releases/issues"><img alt="Report a bug" src="https://img.shields.io/badge/Bugs-Open%20an%20issue-8b1e3f?style=for-the-badge"></a>
  </p>
</p>

Fan project for **Gothic 1 Remake**. Each player needs their own Steam copy. Not affiliated with Alkimia Interactive or THQ Nordic.

> Back up `%LOCALAPPDATA%\G1R\Saved\` before the first try.

## What you can do

| | |
|---|---|
| **Drop in from your own world** | Load your save, then join your friend. No lobby, no new character. |
| **Keep your hero** | Your level, bag, armour and skills come with you. |
| **Share the Colony** | See the other player, hear them, fight the same NPCs, open the same doors and chests. |
| **Come home again** | Leave when you want. Your own world is still there. |
| **Steam or password** | Steam friends can join with nothing to type. Or use an address and a password. |

## Install

1. Download [GothicSeamlessCoop-v18.3-runes.zip](https://github.com/xGamersHub/g1r-seamless-coop-releases/releases/download/v18.3/GothicSeamlessCoop-v18.3-runes.zip).
2. Unpack it into the `Gothic 1 Remake` folder.
3. If the game closes on start, use the [UE4SS Enabler](https://github.com/BAH4EC/Gothic-1-Remake-UE4SS-Enabler).

The zip already includes UE4SS. If you already play with UE4SS mods, unpacking is enough.

Want the three runes? Set the Steam launch option to `-Mods="GothicSeamlessCoop"`.  
**F8**, **F11** and **F9** work without that.

Both players need the same game version and this same mod version.

## Play

**Steam friends:** leave the settings alone.

**No Steam:** open  
`G1R\Binaries\Win64\ue4ss\Mods\GothicSeamlessCoop\Scripts\seamless_settings.ini`  
Use the same password on both PCs. The guest also writes the host address.

Both of you load your own world.

| Who | Do this |
|---|---|
| **Host** | Save once, then press **F8** or use the Rune of the Open Barrier. |
| **Guest** | Press **F11** or use the Rune of Passage. |
| **Go home** | Press **F9** or use the Rune of the Sealed Barrier. |

The host has to save once before the guest can join.

## A few rules of the road

- The host's world is the real one: NPCs, fights, weather.
- You still play your own hero.
- A guest does not write over the host's saves.
- Quests are not fully shared yet. Talks that an NPC starts can show for both.

## Bugs

Found something broken? [Open an issue](https://github.com/xGamersHub/g1r-seamless-coop-releases/issues).  
Say if you were host or guest, and what happened.

## License

The mod packages are under the [MIT License](LICENSE). Gothic 1 Remake remains the property of its owners.
