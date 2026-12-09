# Shipwright's Touch

A Valheim mod that lets you name your ships, color their sails any color, and put your own images on them, shared with everyone on your server. Servers can also offer **Safe Harbor**: monsters leave unattended ships alone, and a capsized ship can be turned upright before it's lost.

![A longship under a chequered sail](https://raw.githubusercontent.com/malafein/ShipwrightsTouch/main/Assets/Screenshots/hero.jpg)

## Features

- **Customization Panel:** Press `Left Shift + E` while looking at a ship (rudder, seats, mast, or hull) to open a panel where you name the ship, pick its sail color and sail texture, and choose who owns it. Changes preview live on the ship and are saved when you click Apply.
- **Any Sail Color:** Pick a preset swatch or type any `#RRGGBB` color. Your last few custom colors are kept as swatches for next time. Press `E` while placing a ship with your Hammer to cycle the presets before it's built.
- **Custom Sail Textures:** Four historically inspired Viking Age sails are included, and you can add your own PNG or JPG images and choose them in the panel. The sail color tints the image; pick white to show it as-is.
- **Sharing on Servers:** On a server with this mod, a texture you put on a ship is shared with the server the first time you use it, so everyone sees it. Only a clean PNG copy of the picture is ever shared. Server owners decide whether players may share, set limits, and can require a moderator's approval first.
- **Moderation:** Server admins, and moderators they choose, review shared textures in an in-game panel: approve, deny, or remove them.
- **Safe Harbor (server options):** Monsters stop picking on ships nobody is aboard, and a capsized ship no longer breaks apart on its own: hold your interact key on the hull to turn it upright. See Safe Harbor below.
- **Dynamic Hover Text:** The ship's name is displayed in yellow at the top of the hover text for all ship parts, including the hull and storage containers.
- **Builder Identity & Restrictions:** When a ship is constructed, the builder is recorded as its owner. Only the owner can customize or deconstruct it; a ship made public can be customized by anyone. The owner's name is displayed in the hover text.
- **Configurable Keybindings:** Every keybinding can be changed in the config, and the hover text always shows the keys you have set.
- **Mod Compatibility:** Designed to work alongside popular mods like `QuickStackStore`. Interaction prompts are disabled on containers to ensure no conflict with storage-specific features.

![The customization panel next to the ship it previews on](https://raw.githubusercontent.com/malafein/ShipwrightsTouch/main/Assets/Screenshots/preview.jpg)

## Installation

### Thunderstore / r2modman (Recommended)
- Install via Thunderstore Mod Manager or r2modman.  
-or-  
- Download the mod from [Thunderstore](https://thunderstore.io/c/valheim/p/malafein/ShipwrightsTouch/), and follow the Manual Installation instructions below.

### Nexus Mods / Vortex
- Install via Vortex Mod Manager.  
-or-  
- Download the mod from [Nexus Mods](https://www.nexusmods.com/valheim/mods/3200), and follow the Manual Installation instructions below.

### Manual Installation
1. Install [BepInExPack Valheim](https://valheim.thunderstore.io/package/denikson/BepInExPack_Valheim/).
2. Download the latest release of Shipwright's Touch from [GitHub](https://github.com/malafein/ShipwrightsTouch/releases).
3. Extract the contents of the zip's `plugins` folder (`ShipwrightsTouch.dll` and the `ShipwrightsTouch-Sails` folder) into your `<Valheim Install Folder>\BepInEx\plugins` directory.

**On a dedicated server**, install it the same way to share textures between players. Without the mod on the server, names and colors still work for everyone who has the mod, but custom textures show only to the player who chose them.

> **Compatibility**: tested with Valheim 1.0.

## Custom Sail Textures

### Included sails
Four sails come with the mod, styled after surviving Viking Age sails, all woven wool sewn together from strips of cloth:
- **Gokstad Stripes:** white wool with sewn-on red stripes, after the sail remnants found with the Gokstad ship.
- **Gotland Lozenge** and **Gotland Checks:** diamond and chequered sails, as carved on the Gotland picture stones.
- **Plain Wadmal:** undyed wool (*vaðmál*), the everyday sailcloth.

<img src="https://raw.githubusercontent.com/malafein/ShipwrightsTouch/main/Assets/Screenshots/customize-panel.png" alt="The customization panel listing the included sails" width="360">

On a server with this mod they're the server's own textures: everyone sees them, no download or approval needed. Sail packs installed with a mod manager work the same way: any `ShipwrightsTouch-Sails` folder under `BepInEx/plugins` is used.

### Your own sails
Put PNG or JPG images in `BepInEx/config/ShipwrightsTouch/sails` (the folder is created on first run) and pick them in the customization panel. Keep your own images here, not under `plugins`: mod managers replace a mod's plugin folder when it updates.

- The image is stretched to fill the sail, on every ship type. Square images work well.
- Up to 2048×2048 pixels and 4 MB. Servers may set lower limits for shared textures (1024×1024 and 2 MB by default, counted after conversion to PNG; see below).
- Transparent areas show as holes in the sail.
- The sail color tints the image: white shows it unchanged. Paint the background white or light if you want to recolor the sail with the sail color; an image with a colored background looks best with the sail color set to white.
- PNG and JPG images can both be shared. Before sharing, your game converts the image to a plain PNG holding only the picture: no camera location, no editor metadata, nothing else from the file. The server converts it again and only ever sends players its own copy.
- A converted PNG is often larger than the file you started with (about 1.5× for typical artwork, more for photos), and the server's size limit counts the converted size. The panel tells you before you share if it's over.
- Images are downloaded the first time a ship using them comes near, then cached in `BepInEx/config/ShipwrightsTouch/cache`.

Each texture's status shows in the panel's list: **shared** (everyone sees it), **pending** (waiting for a moderator's approval; until then only you see it), **denied** (only you see it), or **auto-denied** (the server turned it away automatically because the file held more than image data; ask a moderator if you think that's a mistake). If a texture can't be shared, the panel says why.

### Sharing settings
- **ShareMyTextures:** Set to `false` to keep your textures to yourself: they show only on your own screen.
- **ShowOtherPlayersTextures:** Set to `false` to show other players' textures as the vanilla sail. The server's own textures still show.
- **MaxTransferKBPerSecond:** A speed limit for sending textures, in KB per second: yours when you share one, the server's when it sends textures to players. `0` (the default) sends as fast as the connection allows. The game already limits each connection to 150 KB/s, shared with world updates, so a limit only slows transfers down to leave the world more room. Choices: `0`, `8`, `16`, `32`, `64` or `128`; any other value counts as `0`.

## Safe Harbor

Come back from foraging and the Greydwarves have chewed through your karve at the dock; or a wave rolls your ship over and it slowly breaks apart while you watch. Safe Harbor is two server options against that. Both are off by default; a server owner turns them on in the `[Server]` settings (in single player, your own settings apply).

- **EnemiesIgnoreUnoccupiedShips:** Monsters don't go after a ship with nobody aboard. It's not a shield: a monster that's already attacking keeps at it after you step off, until you come back and deal with it, and a ship next to a fight can still take a stray hit.
- **RescueCapsizedShips:** A capsized ship still takes damage, so there's reason to hurry, but never below 10% of its health. Hold your interact key (`E` by default) on its hull for two seconds and it turns upright. Anyone can do it.

Monsters and ships are run by the game of a player nearby, not by the server, so both options only hold if every player has the mod. Turning either one on also turns on **RequireMatchingMod** (see below), and it stays on if you later turn them off again.

## Server Setup

A server's own textures go in its `BepInEx/config/ShipwrightsTouch/sails` folder; every player sees them, no approval needed. The server sends players converted copies, kept in `BepInEx/config/ShipwrightsTouch/server-sails`; your files are never changed. Textures shared by players are kept, converted, in `BepInEx/config/ShipwrightsTouch/uploads`.

The server and its players need the same version of the mod to share textures: with a mismatch, players get a notice and their textures show only for them. 1.4 can't share with 1.3 or older, so update the server and every player together. **Upgrading from 1.2:** on first start the server converts the textures players already shared and keeps the originals and the old index in `uploads/pre-1.3.0`. Ships keep their sails.

The `[Server]` settings apply when your game is the server (a dedicated server, or you hosting). While connected to a server with this mod, they show the server's values, and its admins can change them live from Configuration Manager.

- **AllowCustomSailTextures:** Set to `false` to turn custom textures off for everyone, including a player's own textures on their own screen.
- **AllowPlayerSailTextures:** Set to `false` to stop new sharing. Textures approved earlier stay visible.
- **RequireApproval:** `true` (default) keeps a new texture visible only to its uploader until a moderator approves it. When `false`, it's shown to everyone right away; moderators can still deny it later.
- **MaxTextureFileKB:** Largest texture a player may share, in KB, measured after conversion to PNG. Default `2048` (servers set up with 1.2 keep their old value of `1024` until changed). This sets download time and the server's disk use; video memory depends only on the size in pixels.
- **MaxTextureSize:** Largest width or height a player may share, in pixels. Default `1024`.
- **MaxTexturesPerPlayer:** How many textures each player may share, denied ones included (a moderator's Remove frees a slot). Default `10`.
- **AutoDenyUnexpectedContent:** Set to `true` to deny an upload automatically when the file held more than image data. The game never sends such files itself, so one comes from a modified game or was made by hand. Players only ever get the server's clean copy either way. Off by default; a moderator can approve an auto-denied texture.
- **RequireMatchingMod:** Set to `true` to only let players join who have a version of Shipwright's Touch the server can talk to. Others get the game's "Incompatible version" message (with the mod installed, it also says Shipwright's Touch is required). If you turn it on while such players are connected, they see a 10 second countdown and are then disconnected; their character is saved. Off by default, but turned on by the Safe Harbor options.
- **EnemiesIgnoreUnoccupiedShips** and **RescueCapsizedShips:** see Safe Harbor above. Off by default.

### Moderation

Admins (the server's `adminlist.txt`) can moderate, and so can **moderators**: players listed in the server's `BepInEx/config/ShipwrightsTouch/moderators.txt`, one player ID per line, written the same way as in `adminlist.txt`. Moderators get only sail moderation, not the admin console, kick, or ban. The file is created the first time the server checks it, and changes take effect within about 10 seconds, without a restart.

Moderators open the moderation panel with the **OpenModeration** key (unbound by default), with the Moderate button in the customization panel, or by pressing `Left Shift + E` on another player's ship that uses a shared texture. The panel lists every shared texture, pending ones first, with a full-size preview, who shared it, how many ships use it, and who last approved or denied it.

- **Approve:** everyone sees it.
- **Deny:** ships using it show the vanilla sail to everyone but its uploader, and it can't be shared again. Approving it later undoes this.
- **Remove:** deletes it from the server and frees the uploader's slot; it may be shared again.

The panel also flags an upload whose file held more than image data (**unexpected content**), and notes when the uploader's game converted it differently from the server (usually a Windows and Linux difference, harmless).

Uploaders only see a texture's status, never which moderator decided.

<img src="https://raw.githubusercontent.com/malafein/ShipwrightsTouch/main/Assets/Screenshots/moderation.png" alt="The moderation panel with pending, approved and denied textures" width="640">

## Configuration

The mod generates a configuration file at `BepInEx/config/com.malafein.shipwrightstouch.cfg` after the first run. Settings can also be changed in-game with a configuration manager such as [shudnal's Configuration Manager](https://github.com/shudnal/ConfigurationManager).

### General
- **AssignBuilderIdentity:** Set to `true` (default) to assign your character as the owner when constructing a ship, restricting modifications to yourself.
- **AllowShipDeconstruction:** Set to `true` to allow removing ships with the hammer tool. Off by default, and we suggest leaving it off: the hammer's remove action takes a ship apart in one click, even one you're sailing, and anything aboard that isn't in a container can be lost. Somewhere at the bottom of the sea lies a growing pile of iron nails. Don't add to it.
- **ScrollSensitivity:** Mouse-wheel scroll speed in the panels' lists.
- **CompressTextures:** `true` (default) stores custom sail textures compressed in video memory, like the game's own textures: about a quarter of the memory each, with slight artifacts on hard edges and smooth gradients. Turn it off for exact images if your graphics card has memory to spare.

### Controls
- **CustomizeShip:** Open the customization panel for the ship you are looking at. Default `Left Shift + E`. (Called RenameShip in 1.1.1 and earlier; your saved key carries over.)
- **ChangeSailColor:** Quickly cycle the sail color presets of the ship you are looking at. Unbound by default.
- **ChangeSailColorWhilePlacing:** Cycle the sail color while placing a ship with the Hammer. Default `E`.
- **OpenModeration:** Open the moderation panel (moderators and admins only). Unbound by default.

Left and right Shift, Ctrl, and Alt are separate keys, as they are in the game. Plain `E` still works as normal on a ship: it takes the helm or sits you down.

If one of these keybindings is also bound to a game action, a warning is written to the BepInEx log (`LogOutput.log`) at startup and whenever a binding changes.

## Technical Details

- Custom data is stored in ZDO keys: `custom_ship_name`, `custom_sail_style`, `shipwrightstouch.sail_color`, `shipwrightstouch.sail_texture`, `shipwrightstouch.builder_id`, and `shipwrightstouch.builder_name`.
- A ship stores only its texture's hash (SHA-256); the image itself travels from the server on demand, always as a PNG the server wrote itself. The server remembers every hash that stands for the same picture (the original file, its converted copy), so ships keep working whichever one they hold.

## License & Development

This project is licensed under the **GNU General Public License v3.0 (GPLv3)**. You are free to modify and redistribute this mod under the same license terms.

The source code is open to the community to learn from, modify, and improve.

## AI Disclosure

Most of this mod's code was written by AI coding assistants: Claude (through Claude Code), and earlier Gemini and Google Antigravity. I lead the work: I design the features, direct the changes, review every change and test each release in-game before it ships. This README and the mod page text are also drafted with AI, and edited by me. The full source and its development history are on [GitHub](https://github.com/malafein/ShipwrightsTouch).
