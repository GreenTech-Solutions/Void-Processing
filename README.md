> Players: the description, downloads and discussion are on the [mod portal page](https://mods.factorio.com/mod/VoidProcessing-Updated).

# Void Processing Next

Source of the `VoidProcessing-Updated` mod for Factorio 2.1 and Space Age.

## Upstream

A fork of [RustyNova016/Void-Processing](https://github.com/RustyNova016/Void-Processing). The base is upstream commit `6dd19a8` (`chore(release): 2.0.3`). The first fork commit on top of it is `3c4935a`. The fork ports the mod to Factorio 2.1, lets saves with `VoidProcessing` switch over (`migrates_from` in `info.json`, `migrated_storage.lua`), fixes bugs and adds part 3: a void data disk for each learnable item, refining, ascension, synthesis and the Void quality.

Prototype and setting names match upstream. Do not rename them: saves depend on them.

## Layout

| Path | What |
| --- | --- |
| `data.lua`, `data-final-fixes.lua` | Data stage entry points. `data.lua` also requires `base-data-updates.lua`, which patches vanilla machines and labs |
| `prototypes/` | Items, recipes, technologies, entities, Oratl and its space connections, the Void quality |
| `prototypes/void_learning/` | Part 3: the list of learnable items, disk items, recipes and technologies generated from it |
| `framework/`, `globals/`, `lib.lua` | Helpers and shared constants (surface conditions, technology helpers) |
| `control.lua` | Turns the tuned void pylon on only at Oratl, takes the storage of a migrated `VoidProcessing` save, restores part 3 recipe unlocks |
| `migrations/` | Save migrations |
| `migrated_storage.lua` | Copy of `lua/migrated_storage.lua` from factorio-mod-tools. The check fails if it differs |
| `locale/` | English and Russian text |
| `tools/portal/` | Mod portal page: text (`description.md`), other fields (`details.json`), pictures in the text (`inline/`) and the gallery (`images/`) with the script that sets it (`images.sh`) |

## API for other mods

Add an item to the learnable list in `data-updates`, keyed by its prototype name:

```lua
data.raw["mod-data"]["voidp-learnable-items"].data["iron-plate"] = true
```

The startup setting "Learnable items" (`voidp-learnable-scope`) decides whether science packs and modules are added on top of the list.

## Checks and releases

Checks, the load test and releases run through [factorio-mod-tools](https://github.com/GreenTech-Solutions/factorio-mod-tools) (`.github/workflows/release.yml`). Run `factorio-mod-check` locally before a pull request. A pull request with a release-triggering commit needs a `changes/<name>.<type>` fragment or the `no-notes` label (details in the factorio-mod-tools README). The release workflow writes the version and `changelog.txt`, so do not edit them by hand.

The mod portal page is set from `info.json` and `tools/portal/` on a push to `master` that changes them and after a release (`portal.yml`). The gallery is set on a push that changes it (`gallery.yml`).

## License

- Code: [MIT](./LICENSE).
- Graphics and sounds: [GPLv3](./LICENSE-ASSETS). Edited Factorio assets keep Factorio's asset policy and can be reused only in Factorio mods. GPLv3 covers only the assets you take from this mod. Assets made by others keep their authors' terms. Using the assets outside Factorio modding is not allowed.

## Credits

- RustyNova, the author of Void Processing. Assets: [RustyNova016/Factorio-Assets](https://github.com/RustyNova016/Factorio-Assets)
- Hurricane for the void assembler textures
- [factorio-mod-template](https://github.com/fgardt/factorio-mod-template) for the original CI
