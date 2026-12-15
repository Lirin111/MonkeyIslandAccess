# Monkey Island Access

An accessibility mod that makes The Secret of Monkey Island: Special Edition (Steam, Windows) fully playable for blind players. Everything the game shows is spoken through your screen reader, and you play the whole game from the keyboard, in both the Special Edition mode and the original classic mode.

Mod developer: Lirin's Workshop.

## Download

Get the newest MonkeyIslandAccess zip (for example MonkeyIslandAccess-1.0.1.zip) from the Releases page of this repository. It contains:

- MonkeyIslandAccessibilitySetup.exe, the installer. It asks for its language, finds the game folder on every drive by itself, installs the mod and can remove it again. It only adds files to the game folder; the game's own files and your saves are never changed.
- Monkey Island accessibility readme.html, the full manual in six languages, with every key.

Close the game, run the installer, choose Install, then start the game from Steam as usual. You will hear "Monkey Island accessibility loaded" in the game's language.

## What the mod does

- Speaks every line of dialogue with the speaker's name, the narration, captions, part titles and the credits.
- Speaks the menus, settings as "Name: value", save and load slots, message boxes, the controls list, the How to play pages and the game's hint system.
- Full keyboard play: Left and Right arrows move between the objects, people and exits in a room, said with their direction from Guybrush ("left", "further back", "here"); Up and Down choose the verb; Enter does it through the game's own actions. Inventory, Use with, Give to, conversations and the island maps all work from the keyboard.
- Insult sword fighting: every insult and comeback is spoken as you choose it, and every reply.
- The treasure map, the forest directions and the catacombs under Monkey Island can all be followed by ear.
- Says the name of each place when you enter it; D describes the place, Shift+D the highlighted person.
- Audio descriptions of the intro, the cutscenes, LeChuck's scenes and the ending, in the pauses between the game's lines.
- F10 switches between the Special Edition and the classic mode at any time, and the mod says which mode is on. Everything works in both.
- F2 turns reading of voiced lines on and off, for players who understand the English voices. Turning Subtitles off in the game's settings does the same.
- Follows the game's language: English, French, German, Italian, Spanish and the Polish fan translation. The classic mode exists only in English, so there the mod speaks English too.

## Requirements

- The Secret of Monkey Island: Special Edition from Steam, on Windows.
- A screen reader such as NVDA or JAWS. Without one, the mod speaks with the Windows voice (SAPI).

## Recommended settings

Turn subtitles on (Help & Options, Settings, Subtitles). In classic mode, Subtitle Speed sets how long each line stays on screen.

## Problems and suggestions

Open an issue in this repository and describe what you were doing. The mod writes everything it spoke and every key you pressed to A11y\a11y.log in the game folder; attaching it helps a lot.

## Credits and licenses

- The Secret of Monkey Island: Special Edition is made by LucasArts. This mod is not made, endorsed or supported by LucasArts, Lucasfilm or Disney. You need your own copy of the game.
- Screen reader speech uses Tolk by Davy Kager (https://github.com/ndarilek/tolk, GNU LGPL 3.0) and the NVDA Controller Client by NV Access (GNU LGPL 2.1). Both are shipped unmodified as separate DLLs.
- Function hooking uses MinHook by Tsuda Kageyu (BSD 2-Clause license). Its copyright notice and license are in THIRD-PARTY-NOTICES.txt in this repository.
