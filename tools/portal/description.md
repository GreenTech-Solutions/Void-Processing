## What it is

Void Processing Next adds a new tier of science after promethium. To build a void core, your supply chain has to pass through all five Space Age planets. The reward is high-quality science packs without quality cycling, plus Void, a quality tier above legendary. The last upgrade to Void happens at a black hole, and it can cost you a legendary data disk.

There is no new planet to settle. The new destination is Oratl, a black hole off the route to the shattered planet. On the way you pass asteroid fields, then stop in clear space at Oratl.

![A space platform parked at Oratl, a black hole](https://raw.githubusercontent.com/GreenTech-Solutions/Void-Processing/master/tools/portal/inline/oratl.jpg)

This is a fork of [Void Processing](https://mods.factorio.com/mod/VoidProcessing) by RustyNova. I ported it to Factorio 2.1 and added item-specific void data disks, void synthesis and the Void quality tier.

## Before you install

You can add the mod to an existing Space Age save. Its tech tree opens after the technology that unlocks promethium science packs.

Vanilla recipes stay as they are. Assembling machine 3 can also make the void control unit and the void assembler, and labs and biolabs accept void science packs.

## How it plays

The void culture grown on Gleba has to reach Aquilo before it spoils. On Vulcanus the heated core base has to go into a cryogenic plant right away, or it cracks.

![Heated core bases go from a foundry into cryogenic plants on Vulcanus](https://raw.githubusercontent.com/GreenTech-Solutions/Void-Processing/master/tools/portal/inline/core-annealing.jpg)

A tuned void pylon on a platform stopped at Oratl records the black hole's data onto a disk. You decode that data in space while it keeps changing form, then combine it with void cores to make void science packs.

Void science unlocks writing an item onto a void data disk. You can refine the disk up to legendary, and each try can lose it. A disk makes copies of its item at its own quality and is rarely used up. With Void quality on, you can take a legendary disk to Oratl and try to raise it to Void. A failed attempt destroys the disk. A Void-quality science pack holds ten times the research of a normal one.

![A platform at Oratl and a tuned void pylon raising a disk to Void quality](https://raw.githubusercontent.com/GreenTech-Solutions/Void-Processing/master/tools/portal/inline/void-quality.jpg)

## Settings

All of them are startup settings.

- "Learnable items" picks which items get a void data disk. The void science pack and eligible items registered by other mods are always on the list. The default adds eligible science packs. The second choice adds eligible science packs and modules, and the third adds nothing more. Void modules have the same stats as legendary ones.
- "Void quality" turns the quality above legendary on or off. Back up your save before turning it off if you have Void items. They may disappear or change quality.
- "Disable new music"

## Coming from Void Processing?

Use Factorio 2.1.18 or later. Back up your save, turn off Void Processing and turn on this mod before loading.

## Compatibility

**Requires:** Space Age, [Finely Crafted Graphics](https://mods.factorio.com/mod/finely-crafted-graphics), [PlanetsLib](https://mods.factorio.com/mod/PlanetsLib)

Finely Crafted Graphics supplies the void assembler textures and PlanetsLib is a library, so no other content mod is needed. Mods with special handling are listed in [COMPATIBILITY.md](https://github.com/GreenTech-Solutions/Void-Processing/blob/master/COMPATIBILITY.md).

## Bugs and feedback

**GitHub:** [Source](https://github.com/GreenTech-Solutions/Void-Processing) · [Issues](https://github.com/GreenTech-Solutions/Void-Processing/issues)

Bug reports and feedback are also welcome in the Discussion tab.

## Credits

- RustyNova, the author of [Void Processing](https://mods.factorio.com/mod/VoidProcessing). The original mod's assets are in [RustyNova016/Factorio-Assets](https://github.com/RustyNova016/Factorio-Assets).
- Hurricane for the void assembler textures
- onseshigo for the Russian translation of the original mod
- [factorio-mod-template](https://github.com/fgardt/factorio-mod-template) for the original CI
