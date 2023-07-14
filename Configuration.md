This mod uses [TheElectronWill/night-config](https://github.com/TheElectronWill/night-config) v3.6.6 with YAML format to store configuration.
The filename is `no-feeding-baby.yml`.

*Note: Hotkeys are managed by the built-in management system of Minecraft, not by this configuration.*

## Why YAML, not JSON
I prefer YAML.

YAML let ones, like modpack authors, edit config easier.

### Technical details
If you want to write config manually, note that night-config use [SnakeYAML](https://github.com/snakeyaml/snakeyaml), which is a YAML 1.1 processor. Therefore, your YAML should follow YAML 1.1 standard. It should not be a big deal if you write YAML normally. **Be sure to use true/false as Boolean values instead of yes/no.**

It seems night-config always output YAML in a favor like JSON (inline format), e.g., `list: [minecraft:cow, minecraft:sheep]`. But it is totally fine (and strongly recommended) to write in block format:
```yaml
list:
  - minecraft:cow
  - minecraft:sheep
```

**But if the list is empty, please write `list: []`.**

## Key: `whitelistMode`
The topmost key `whitelistMode` has a Boolean value.
- `true`: Use whitelist mode. The baby animals in the list can be fed, and the others cannot be fed.
- `false`: Use blacklist mode. The baby animals in the list cannot be fed, and the others can be fed.

## Key: `list`
The topmost key `list` has a list value. The list contains strings like `minecraft:cow`, which are *identifiers* of the animals.
**Don't omit `minecraft:` for vanilla animals.**

**If the list is empty, please write `list: []`.**

## Full Example
```yaml
whitelistMode: true
list:
  - minecraft:cow
  - minecraft:sheep
```