This mod provides some commands to let ops manage configuration.

I don't think this is useful, though, since this mod is more meaningful in client.

## Main Command `/nofeedingbaby`
This command is visible if you have op level `>= 2`.

### List Mode Command `/nofeedingbaby mode`
This subcommand is for the list mode.

#### `/nofeedingbaby mode whitelist`
Switch the list to whitelist.

Always return `1`.

#### `/nofeedingbaby mode blacklist`
Switch the list to blacklist.

Always return `0`.

#### `/nofeedingbaby mode toggle`
If whitelist mode is active, switch to blacklist mode, and vice versa.

If the mode is switched to whitelist mode, return `1`, or `0` otherwise.

### Animal Command `/nofeedingbaby animal`
This subcommand is for the list.

#### `/nofeedingbaby animal add [id]`
Add `[id]` into the list.

Return `1` if the list is modified, that is, the animal was not in the list. `0` otherwise.

#### `/nofeedingbaby animal remove [id]`
Remove `[id]` from the list.

Return `-1` if the list is modified, that is, the animal was in the list. `0` otherwise.

#### `/nofeedingbaby animal toggle [id]`
If the animal is in the list, remove it, and vice versa.

Return `1` if the animal is added into the list. `0` otherwise.

#### `/nofeedingbaby animal status [id]`
Ask if `[id]` is in the list.

Return `1` if the animal is in the list. `0` otherwise.