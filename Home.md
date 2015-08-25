Welcome to the iFill wiki!

Please submit bug reports in the github issue tracker. For feature suggestions, post a comment on the devbukkit page.

## Usage
See the sections below for specific features available.

### Creating a fill wand
Hold an item that you want to create a wand for, and type `/fill`.

### Removing a wand
Hold the wand that you want to change back to normal, and type `/fill`.

### Filling a container
Make a wand if you haven't already, see above. Then, just hold the item and right click a container.

## Permissions

| Permission Node | Description | No-perms Default |
| --------------- | ----------- | ---------------- |
| `ifill.command` | Lets you use /fill | OPs Only |

## Configuration

| Config value | Type | Description |
| ------------ | ---- | ----------- |
| `fill-message` | Boolean `true`/`false` | Whether a message is displayed each time you fill a container |
| `fill-sound` | Boolean `true`/`false` | Whether a sound is played each time you fill a container |
| `worlds` | String List (See below) | List of world names in which the wand will work |

### Details on string list
    configpath:
      - value1
      - value2

## Todo:
* Make the command support direct filling without wands
* Make wands support custom names
