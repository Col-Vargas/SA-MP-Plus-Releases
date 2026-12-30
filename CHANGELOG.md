# SA-MP+ Release History and Patch Notes

## v0.46.0 — 2026-12-31 02:44 UTC+3

- **Date:** 2026-12-31 02:44 UTC+3
- **Protocol:** `v51` (`SAMP 0.3DL-R2`)
- **Source commit:** `0375c5a`
- **GitHub Release:** [v0.46.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.46.0)

### Patch Notes
- New: **change scripts without a restart**. `gmx`, `changemode`, `loadfs`, `unloadfs` and `reloadfs` work in the server console and with `/rcon`. Players stay connected: they see the class selection again after a new gamemode and notice nothing when a filterscript changes. A broken file is refused and the server runs on.
- New: **groups with rights**. `access.cfg` says which server commands a group may use; `grant <player id> <group>` puts a player with an Epic account confirmed by Easy Anti-Cheat into one.
- New: **bans by Epic account** for servers with Easy Anti-Cheat. `EAC_Ban` and `eacban` close your server to an account, whatever name or address it comes with. The banned player sees why and for how long. `#include <sampplus.ac>` has the natives and callbacks.
- New: with `eac required` the game is checked **before** the player comes in. Nobody sees a player who does not pass, and nobody has to wait for the first spawn.
- New: **webhook** for servers with Easy Anti-Cheat. `eac_webhook` in `server.cfg` or `EAC_SetWebhook` sends bans, findings and your own events as signed JSON to an address of yours.
- New: `HTTP()` takes `https://` addresses.
- **No more limits except `maxplayers`**: vehicles, objects, pickups, labels, actors, textdraws, zones, classes, timers, PVars and more go as far as their id allows; streamer objects have no limit. Scripts that need larger arrays define `MAX_VEHICLES` and the like before `#include <sampplus>`.
- Fixed: flickering patches on walls, ivy and signs in the distance.
- Fixed: glass buildings downtown flickered, and distant roads, floors and walls shimmered.
- Fixed: lights on the ground were cut off in a straight line when seen from far away.
- Fixed: objects close to you appeared late, above all from a helicopter. The nearest ones load first now.
- New: **open car doors are solid**. Bullets hit them, and walking into a door pushes it open or shut. Other players see how far your doors are open.
- Fixed: more than 32 timers due at the same time were delayed.
- Fixed: an object made while nobody was online could be missing for the first player.
- Fixed: textdraws of two scripts could overwrite each other.
- Security: a wrong RCON password is no longer written to the log, and the public client no longer contains the developers' test driver.
- New: **the server decides what of the map each player gets**. Objects made for a virtual world, an interior or one player go only to those players; the rest of the map comes as you get near. The same for vehicles, pickups, 3D texts and actors. Joining a server with a big map is much faster.
- `CreateDynamicObject` now honours its `worldid`, `interiorid` and `playerid`: objects of another world are no longer visible.
- New native `TogglePlayerMapStreaming(playerid, bool:enable)`: send nothing of the map until the player has logged in.
- Custom files go only to players who need them, and the list is signed: the game remembers each server's key and refuses files that somebody else put in. The server makes `server.key` at the first start with custom files; keep a copy and never share it.
- Fixed: a player who spawned, or came back from a pause, beside 28 or more others was disconnected.
- Smoother on full servers: the work for all players no longer falls into one moment.
- Protocol 51: client and server must both be v0.46.0. Compiled scripts keep working; the new `sampplus.inc` is only needed for the new native.

### SHA-256 Checksums
```text
2559df5f6d93e723babdc7dca121e5e624f7a508a8772259c9b3990c03c11444  SA-MP-Plus-Setup.exe
be77f123274351c1fe4484c568efcd00fb21315ae58d226a53ac639880eeaecc  samp-launcher.exe
4e6d72a33e09c8bf6a902fcc3c66fe64efb238be8f631be37934e097017b8ba7  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
7501b6754041d145efb8c62ae7a96a4cfb21494d02875d3e2e6e629d0132b410  samp-server-windows-x64.exe
1f29b2a14566e590d0c04bf1d42284d4b9808a4f6636cba567c227a28f3521b4  samp-server-windows-x64.zip
db9173ee7dce4a83fb92dd87d165bd9be0c82cfe4cd62a6eb2d637b8a4ead7c2  samp-server-linux-x64
077dbd62a3da9e56632b9e057a1e8c1b0f88c4469dca04c4458eccadef4f08bf  samp-server-linux-x64.tar.gz
8964a2d7d8d4c267e6bb80d5917091524aef430e896a4595eac0928132880606  server.cfg.example
```

---

## v0.45.0 — 2026-12-27 07:31 UTC+3

- **Date:** 2026-12-27 07:31 UTC+3
- **Protocol:** `v50` (`SAMP 0.3DL-R2`)
- **Source commit:** `582e3d2`
- **GitHub Release:** [v0.45.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.45.0)

### Patch Notes
- New: **spatial audio**, controlled by the server. A sound can sit in a vehicle, on a player or at a place. In the car it is full; from outside it comes from the car's direction, gets quieter with distance and sounds dull behind closed doors and walls. Servers choose for each sound, and for each player, whether it plays spatially, normally or not at all, and set distance, muffling and echo (`CreateSound`, `SetSoundMode`, `AttachSoundToVehicle` and more). Files come from the server's `models` folder or from a web address. Needs the `bass.dll` of your game folder.
- Car sounds: with a door or window open the music spreads outside as if you sat in the car; with everything shut it is muffled.
- Places have their own acoustics: halls, garages, tunnels and metro stations echo. The game recognises closed places by itself; servers can set them (`CreateSoundRoom`, `SetSoundRoom`).
- More control for scripts: `SetSoundOpen`, `SetSoundArea`, `MoveSound`, `FadeSound`, `SetSoundPitch`. Test it with `/metro`, `/room`, `/carwindows`.
- Server security: a modified game can no longer drive a car it does not sit in, touch pickups and checkpoints from far away, or repair parked cars.
- `RepairVehicle` and `SetVehicleHealth` hold while the car is being driven; late reports no longer undo them.
- Drive-by for passengers as in the original: `H` leans out, `H` again sits back in the car, `Q` and `E` change the weapon.
- A new splash screen, and the launcher logo in high resolution.
- Fixed: a passenger who went back in after a drive-by stayed in the leaning pose, on every screen.
- Fixed: `InterpolateCameraPos` and `InterpolateCameraLookAt` moved the camera backwards, from the end to the start.
- Fixed: Esc on the Chat page of the SA:MP+ settings closed the whole menu. It goes back one page now.
- A smaller SA:MP+ mark in the pause menu.
- Test gamemode: `/radio`, `/boombox`, `/soundmode`, `/sounddist`, `/soundoutside`, `/soundecho`, `/soundvol`, `/soundoff`.
- Protocol 50: client and server must both be v0.45.0. Compile your scripts again with the new `sampplus.inc`.

### SHA-256 Checksums
```text
5761fb2532b462c444e9db1f27e4dd87f4ce76fc42ac832389c0abc9124f8289  SA-MP-Plus-Setup.exe
21d2488a6bf11e3772dc5fcde2377b582503e848f5e1bd819624872a7d0c48ed  samp-launcher.exe
b509564900a63eeee93d37d19c7c1d3e41cc2530ad4b5389476ed487c30dff3a  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
8274ed8f6292b50f25be1c8bde73330cf18c5d3922812d43220aeaefd77c01b4  samp-server-windows-x64.exe
7e30bb26c9b8d2dfdf790174cd5ee0343e3ebdb14d00d2cbf6a66465c0b37eaf  samp-server-windows-x64.zip
dc3b0a63c5aa1e756924fb1735ff000c378aed3c39815f1677296116223a3a75  samp-server-linux-x64
9e93f41730cf1eda0e8077a371b3074ea2b21624c2863478a318be131bf27df6  samp-server-linux-x64.tar.gz
d93a2b3c53eacc50747984ba9299124daae9d3c722f04bc270a57c817c11388b  server.cfg.example
```

---

## v0.45.0 — 2026-12-27 07:06 UTC+3

- **Date:** 2026-12-27 07:06 UTC+3
- **Protocol:** `v50` (`SAMP 0.3DL-R2`)
- **Source commit:** `126b297`
- **GitHub Release:** [v0.45.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.45.0)

### Patch Notes
- New: **spatial audio**, controlled by the server. A sound can sit in a vehicle, on a player or at a place. In the car it is full; from outside it comes from the car's direction, gets quieter with distance and sounds dull behind closed doors and walls. Servers choose for each sound, and for each player, whether it plays spatially, normally or not at all, and set distance, muffling and echo (`CreateSound`, `SetSoundMode`, `AttachSoundToVehicle` and more). Files come from the server's `models` folder or from a web address. Needs the `bass.dll` of your game folder.
- Car sounds: with a door or window open the music spreads outside as if you sat in the car; with everything shut it is muffled.
- Places have their own acoustics: halls, garages, tunnels and metro stations echo. The game recognises closed places by itself; servers can set them (`CreateSoundRoom`, `SetSoundRoom`).
- More control for scripts: `SetSoundOpen`, `SetSoundArea`, `MoveSound`, `FadeSound`, `SetSoundPitch`. Test it with `/metro`, `/room`, `/carwindows`.
- Server security: a modified game can no longer drive a car it does not sit in, touch pickups and checkpoints from far away, or repair parked cars.
- `RepairVehicle` and `SetVehicleHealth` hold while the car is being driven; late reports no longer undo them.
- Drive-by for passengers as in the original: `H` leans out, `H` again sits back in the car, `Q` and `E` change the weapon.
- A new splash screen, and the launcher logo in high resolution.
- Fixed: a passenger who went back in after a drive-by stayed in the leaning pose, on every screen.
- Fixed: Esc on the Chat page of the SA:MP+ settings closed the whole menu. It goes back one page now.
- A smaller SA:MP+ mark in the pause menu.
- Test gamemode: `/radio`, `/boombox`, `/soundmode`, `/sounddist`, `/soundoutside`, `/soundecho`, `/soundvol`, `/soundoff`.
- Protocol 50: client and server must both be v0.45.0. Compile your scripts again with the new `sampplus.inc`.

### SHA-256 Checksums
```text
02200f81106cc5b80143d1951f50bad3e44741f9334910fd3439abe49b821cdd  SA-MP-Plus-Setup.exe
d8dac58e36a6e99bdc7f4a05f6e07ae166732439bef27857dd6a2a3ecf8ae65f  samp-launcher.exe
65b8d38ba74a4efe3979b7c89597b5311a880eb0e79fa0fe8977289d106ebb80  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
0975efb81ce8ee395f0c85534c1efbed410da62362f89c40aaa489236fcd67fc  samp-server-windows-x64.exe
c84a557dde5ed8e63a65e1ba80b7589fbca0a8eba7550ef98205c999c8682e4a  samp-server-windows-x64.zip
dc3b0a63c5aa1e756924fb1735ff000c378aed3c39815f1677296116223a3a75  samp-server-linux-x64
cd6c59a8c70db82df517d4a7b053d51ce7dc6234ba4a53ab6e23c2067c6b0f1b  samp-server-linux-x64.tar.gz
d93a2b3c53eacc50747984ba9299124daae9d3c722f04bc270a57c817c11388b  server.cfg.example
```

---

## v0.44.0 — 2026-12-27 03:09 UTC+3

- **Date:** 2026-12-27 03:09 UTC+3
- **Protocol:** `v49` (`SAMP 0.3DL-R2`)
- **Source commit:** `6a67e08`
- **GitHub Release:** [v0.44.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.44.0)

### Patch Notes
- Custom vehicles: servers can add their own cars with their own model, handling and engine sound (`AddVehicleModel`, `SetVehicleHandling`, `SetVehicleModelEngineSound`).
- Custom weapons: own model, name, damage, clip, fire rate, range and shot sound (`AddCustomWeapon`, `SetWeaponStat`, `SetWeaponFireSound`).
- Custom skins and objects (`AddCharModel`, `AddSimpleModel`) are now visible in the game.
- Better frame rates: the sound files, vehicle shadows and the chat need much less of the processor.
- MapFix by Nexius is built in: holes in the map of San Andreas are closed. Servers can switch it off with `EnableMapFix(false)`.
- Official anti-cheat support: `EnableAntiCheat` and `OnAntiCheatDetection` report weapon, rapid fire, speed, teleport, jetpack and vehicle warp cheats.
- Fixed: honest players were kicked for "Remote Jack" or "Seat Weapon" while driving or shooting. Scripts now know where each vehicle is and how much ammunition is left.
- Fixed: speed, damage and fuel gauges of servers stayed at 0.
- Fixed: tyres of empty cars burst when shot. As in the original, only the car you drive loses its tyres.
- Fixed: key `Y` and other keys at streamer areas, commands without parameters, and handcuffs.
- Fixed: settings that a server makes in `OnGameModeInit` (name tags, zone names, markers, NPCs, world time and weather) were lost.
- F5 and `NetStats` show the real packet loss.
- `PlayerPlaySound`, crime reports and audio streams play. Streams need the `bass.dll` of your game folder.
- Scripts: SQLite (`db_open`), `HTTP` and many missing natives and callbacks were added.
- Discord shows the SA-MP+ application.
- Protocol 49: client and server must both be v0.44.0.

### SHA-256 Checksums
```text
cc83bee29649af972798c234d98cb485d99c72b854a78cf0d3d157d62dcfd80a  SA-MP-Plus-Setup.exe
b7813955c375d1661419d439ff4d6e674a12a59950a535edab691e7f9919aef1  samp-launcher.exe
508edf56edf1c13216b459e7319ed64cb6c86a6d080d12cd88f74ea5ae497f20  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
a98c893fd671a618a03374320541353f370ee73a976788522669dfc0336c740f  samp-server-windows-x64.exe
27ce64dc37ac19825e6882f383b222a3e508ea6c3917f0031137f1d9815546ac  samp-server-windows-x64.zip
7d95ca07bfe9c17ca7f0d3d50659c1adf6cf03a2fb700c919e5dc1dcb4f6cd5a  samp-server-linux-x64
038a7370006d185a4e09ebc57bac57506fa3f7b4043e0d13dc1f4d1e5177092d  samp-server-linux-x64.tar.gz
d93a2b3c53eacc50747984ba9299124daae9d3c722f04bc270a57c817c11388b  server.cfg.example
```

---

## v0.43.2 — 2026-12-26 04:51 UTC+3

- **Date:** 2026-12-26 04:51 UTC+3
- **Protocol:** `v48` (`SAMP 0.3DL-R2`)
- **Source commit:** `6eba36f`
- **GitHub Release:** [v0.43.2](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.43.2)

### Patch Notes
- Objects attached to players are now visible: laser pointers, handcuffs, hats, bags and other accessories, on you and on everyone else, with their colours.
- Fixed: police cars and some other vehicles were locked. Every car is open unless the server locks it.
- Fixed: bullets landed above the crosshair in windowed and borderless mode. They now go exactly where the crosshair points, on every screen shape.
- The chat outline is the original one again on screens wider than 1280 pixels.

### SHA-256 Checksums
```text
7f84c8e80a73b1b8fdd2ff6b9f68e864db3b6e0b8b9c3708db7a66040deb8151  SA-MP-Plus-Setup.exe
4fe433a160479bc1b175166801cfe740b329bac22dd83e0e5eb14fdba6b20a86  samp-launcher.exe
07380c96f7085ffc880ddcfe2d0c189b77412ec81e36164d532efed99f8631b0  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
44511bd06a04b2e74f6d9fdbd0f8f9a9cd73fb91ab17d538bd64df61e39ac55f  samp-server-windows-x64.exe
19c04b5ad5c039e2e304be97ea487bfa6da2cae39d1b2167882f8bf1f95b8e20  samp-server-windows-x64.zip
d3eff7edcf8eda838e1029a0506d1e678cda84367f29ded3efb527c83e50317b  samp-server-linux-x64
4b15bf383b2d6a7e46e14693be965500b8b50e597a92d6c290e48400585c3dfd  samp-server-linux-x64.tar.gz
d93a2b3c53eacc50747984ba9299124daae9d3c722f04bc270a57c817c11388b  server.cfg.example
```

---

## v0.43.1 — 2026-12-26 02:08 UTC+3

- **Date:** 2026-12-26 02:08 UTC+3
- **Protocol:** `v48` (`SAMP 0.3DL-R2`)
- **Source commit:** `a53112e`
- **GitHub Release:** [v0.43.1](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.43.1)

### Patch Notes
- Textdraws show Turkish letters and other languages (Polish, Czech, Russian, Greek and more) in all four fonts. Send plain text, no replacement codes needed. `GameText` shows the letters GTA has; the others lose their mark.
- Fixed: after a teleport into a busy map the ground, buildings and cars could take up to 20 seconds to appear. They are now there at once.
- Fixed: F4 works while a dialog or the chat is open, and also on servers that respawn dead players by themselves (weapon-config).
- The black outline of chat, 3D labels and name tags is thinner on screens wider than 1280 pixels.
- A refused spawn no longer shows the white "denied this spawn request" line, as in the original.
- Scripts: `GetPlayerScore` always returned 0, and `GetPlayerSkin` returned 0 after class selection. Both are fixed.
- Scripts: `sscanf` reads a number that is followed by a space, as the plugin does. Vehicle lists that did not load now load.

### SHA-256 Checksums
```text
a55c32b4642e93a25a8a4d631f7a05e0c12ba1c5848437ce6d3bd08f513379f9  SA-MP-Plus-Setup.exe
ff5cea614610dee586d6e8134a795aa0671d65fb2dcfcc5eae681b35a8d70f45  samp-launcher.exe
bacb76abff573e123756d7f3f145e251324c524cbe9dd8136d5d0d5beb8e0c66  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
5d4580d8b677b251b0c5bb700e7631ebcdf74e1c08e52077d466a8159cd3c059  samp-server-windows-x64.exe
0766788ea18ccce95bcd64f606d04d13b4271e24f02fba53d7da7d997a890d15  samp-server-windows-x64.zip
eef7fc8f2f4f50fffa4ff8f58de30e479829b483e2bc664e9c8cf8b53e5886cd  samp-server-linux-x64
ccb9418d1845b70efb0e0d2e357267b959ab7d5286d811741768ebacd144162a  samp-server-linux-x64.tar.gz
d93a2b3c53eacc50747984ba9299124daae9d3c722f04bc270a57c817c11388b  server.cfg.example
```

---

## v0.43.0 — 2026-12-26 00:14 UTC+3

- **Date:** 2026-12-26 00:14 UTC+3
- **Protocol:** `v48` (`SAMP 0.3DL-R2`)
- **Source commit:** `0dee53e`
- **GitHub Release:** [v0.43.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.43.0)

### Patch Notes
- Fist fights are in sync: punches, lunges and hit reactions play once and at the same place on both screens.
- Climbing and jumping: other players no longer cut the animation short, jump twice or teleport onto the ledge.
- Fixed: a plane or car that had flown away hung in the air where you last saw it. Far vehicles now leave your game and come back at their real place.
- Burning players show their flames on every screen, also from far away. Explosions are visible from further away.
- Maps: objects show as far as the script asks (`CreateObject` and streamer draw distance), up to 4000 at a time instead of 1000. The map is sent once per player, not once per script, and loads nearest first.
- Maps look right: object textures no longer stay missing, and coloured materials are lit instead of black.
- Fixed a crash with coloured objects at the change between day and night colours.
- World boundaries (`SetPlayerWorldBounds`) work as in the original: you are pushed back and told to stay inside.
- `OnPlayerTakeDamage` is called for falls, water, fire and explosions too, so servers with their own health system have fall damage again.
- Weapons that SA-MP does not allow (19-21 and everything above 46) cannot be given by any script.
- Fixed holes in the world: when you turned the camera, the ground far away was missing for a moment and the sky showed through. Some far roads and rocks were missing all the time.
- Fixed holes and strips in the sea when you look at it from high up or with a wide view.
- Better frame rates, most of all at night: lamps, light cones, light pools, sounds and object streaming need less of the processor.
- Protocol 48: client and server must both be v0.43.0.

### SHA-256 Checksums
```text
1b3bd6a94f27ee35bc231ee82ee62496d514fcf12980e3c028ba94fa7034fc79  SA-MP-Plus-Setup.exe
bf1a15a24dffbf209cc77161b2d8ff46dae80283b95962bbc6bb712bdf87de71  samp-launcher.exe
8ff8e2c8a9d85c0697b43effb1d14a2c582742a3f99bfe5d168e05431a9a681a  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
eefdd744b5d8600e092e5e2c8e59492fa63f8cd495cf3ed7cf634f5ca11848f5  samp-server-windows-x64.exe
549221fa8404b1726e18aacab5d12c7c9d14db6124d1493ba990acf28a7569fe  samp-server-windows-x64.zip
a0c6b0ab321d1d4f73d206ee4b76b5c1e59e363e4b8097883d4a0008a60d4cbb  samp-server-linux-x64
d8a330796d5d28a9c4938b61e422dcd8fc677583b9494264baea96239d1cf9d3  samp-server-linux-x64.tar.gz
d93a2b3c53eacc50747984ba9299124daae9d3c722f04bc270a57c817c11388b  server.cfg.example
```

---

## v0.42.0 — 2026-12-25 05:17 UTC+3

- **Date:** 2026-12-25 05:17 UTC+3
- **Protocol:** `v47` (`SAMP 0.3DL-R2`)
- **Source commit:** `5c3532c`
- **GitHub Release:** [v0.42.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.42.0)

### Patch Notes
- Discord Rich Presence: pure-Rust native Windows Named Pipe integration showing the active server name, game mode, live player count, elapsed session timer, and clickable HTTPS server link (`discord=1` in `sa-mp.cfg`, toggleable in Launcher Settings and in-game `F2` Display settings).
- Server logos & banners on Discord and Launcher: automatic HTTPS `logo` -> HTTPS `banner` -> embedded `sampplus_logo` fallback chain for Rich Presence artwork, plus crisp square server logos next to the title inside the Launcher's Server Properties dialog.
- One-click Discord Game Invites ("Join" & "Invite to Play"): party & join-secret support for publicly routable servers (with automatic localhost/LAN invite protection), `discord-<APP_ID>://` URI registration in Setup and Launcher self-repair, and a safe server-switch confirmation prompt when GTA:SA is already running.
- Server config & Pawn API: new `logo`, `discord_url`, `discord_invites`, and `discord_display` keys in `server.cfg`, `logo` rule in `SMP2` UDP rule replies, and Pawn natives `SetServerLogoUrl`, `SetServerBannerUrl`, and `SetPlayerDiscordState`.
- Protocol 47: client and server must both be v0.42.0.

### SHA-256 Checksums
```text
3188f4791a5310082126add24bdedd53f7dfbae2784e79f1f1edec2e9dca3aa2  SA-MP-Plus-Setup.exe
4b3a60199e7164c32393f739eec6358fd4bff88a4512c32ee7d9f70ac4b18ad2  samp-launcher.exe
145d48ff596454440a6d912148543704f0d69fe1bb1471c837a37e1beeacbf67  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
1a0a1b3af611abd821dce2fcdd6d494d913df5ded810ab831eca73ff655c78d5  samp-server-windows-x64.exe
563e185a9b02a20ab9c16bfbeeb7045f71e7a8dda2fcb2034f57ecf14250f2af  samp-server-windows-x64.zip
a574c26487f69a200c247fdda87565c53a51359e0c0b9b892aa07df490ec0b6b  samp-server-linux-x64
ffa64bed35c02447912c736ab10b2488a3c646bed422aa5c46b981fa9f5f0a8f  samp-server-linux-x64.tar.gz
d93a2b3c53eacc50747984ba9299124daae9d3c722f04bc270a57c817c11388b  server.cfg.example
```

---

## v0.41.3 — 2026-12-25 03:02 UTC+3

- **Date:** 2026-12-25 03:02 UTC+3
- **Protocol:** `v46` (`SAMP 0.3DL-R2`)
- **Source commit:** `cec15d7`
- **GitHub Release:** [v0.41.3](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.41.3)

### Patch Notes
- Fixed: a dialog no longer disappears when the script sets the health, shows a game text or spawns the player right after it. Job and command windows at spawn work again.
- Fixed: `ShowPlayerDialog`, `SetPlayerScore`, `GameTextForPlayer` and `ForceClassSelection` work for any player, not only the one who triggered the callback. The login dialog could stay away on some servers, and rewards or messages for another player were lost.
- Fixed: `SetPlayerHealth` and `SpawnPlayer` in a loop over several players now reach every player, not only the last one.
- Fixed: dialogs, chat lines and labels with characters such as `•`, `…` or curly quotes are shown. Dialogs with them were refused before.
- Protocol 46 (unchanged). This is a server fix: update the server.

### SHA-256 Checksums
```text
7e8d9d8fb8c48674944bcaf8f9356488923e43138cc8af0ce07247862d1a7f1e  SA-MP-Plus-Setup.exe
2829a9777b693968ed92bdd7dcd1a09a11b2d2d56d5ea40dad67da78bf08bc24  samp-launcher.exe
c94eed245c2134219c7572f5cbe738d89814f395fbe97552fe5ad9f4839525d8  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
c8a0038b34d30d1ab2ab6867818b98c205d08b4b43bac24662a492e8d849a1aa  samp-server-windows-x64.exe
05b5c1a46fb1794ae2ac5d9d7d53dee847119b53357fac881ca2c8bc7d9eca50  samp-server-windows-x64.zip
4a388c6a8d3ad8e8a1c3620ec17d2dbd6deb754b8c134a4a83a7633c71a54362  samp-server-linux-x64
b8cecba738f18e6783d8173f2cdb48c18e69f048e53bc8f7d60d7d6d5e23914d  samp-server-linux-x64.tar.gz
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.41.2 — 2026-12-25 01:45 UTC+3

- **Date:** 2026-12-25 01:45 UTC+3
- **Protocol:** `v46` (`SAMP 0.3DL-R2`)
- **Source commit:** `c0fdbff`
- **GitHub Release:** [v0.41.2](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.41.2)

### Patch Notes
- Background: with another program in front, the game is silent, draws nothing, takes no keys or mouse, and leaves your mouse pointer alone. Overlays such as Discord cannot open over it there. Servers see you as away (AFK).
- Chat: text you typed stays when you close the chat with ESC or a click; only sending or deleting it clears it. The black outline of chat lines is as thin as in the original.
- Fixed: `F4` followed by dying brings back the class selection, at the class you had.
- Fixed: `KEY_YES` and `KEY_NO` (`Y`, `N`) reach the server in vehicles too.
- Fixed: scripts no longer see player states 4 to 6 while a player gets in or out of a car, so car text draws disappear when you leave.
- Fixed: class selection listed every class twice when a filterscript was loaded.
- The camera passes through objects attached to vehicles. Loose objects still stop it.
- Fixed: a new object could hang on a car because an older, destroyed object with the same id was attached to it.
- Protocol 46 (unchanged): compatible with v0.41.0 servers. Update the server too for the class, state and AFK fixes.

### SHA-256 Checksums
```text
9f911fb2999004901726f284e4fe1d178b140839f1b3c2f14cb5bfadc8dc99a7  SA-MP-Plus-Setup.exe
439646dac697818dd333adcacfa02ab46d0283651db4b07dcaec3e82cc8180ee  samp-launcher.exe
a96d8a4142a83f332b2c5fc7fd983cd7fdff5686fd387bea1409aa455f53807f  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
91d4ebd36016b8b4015db27a1b1ce325798d8c9ef62abc234cf51e43a0dff84e  samp-server-windows-x64.exe
49c98dbc5fdc838804bcbeea4da58fccc50c930d46a2170d9ee88e2290077589  samp-server-windows-x64.zip
d7238e0e066fed308ff448164c2a9ff45b1e03bc1175dfe3a0a12b776e9df0e0  samp-server-linux-x64
3bc24f681b6d58e11ce4321c65f238d9dc6603375834c157d08be035ef8a3bb1  samp-server-linux-x64.tar.gz
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.41.1 — 2026-12-25 00:43 UTC+3

- **Date:** 2026-12-25 00:43 UTC+3
- **Protocol:** `v46` (`SAMP 0.3DL-R2`)
- **Source commit:** `6d0cd18`
- **GitHub Release:** [v0.41.1](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.41.1)

### Patch Notes
- Launcher & Setup languages: full English, German, and Turkish UI support, with a quick language selector on the launcher toolbar and a language prompt in Setup.
- Server Properties on double-click: classic-style Server Properties dialog with per-server Player Name, smart Server Password lock state, and RCON Password auto-login on connect.
- Server tabs & LAN discovery: Favorites, public Internet directory, and automatic local network (LAN and localhost) UDP discovery under Hosted are now cleanly separated.
- Cleaner launcher UI: modernist outline lock icons without text clutter, clean left-aligned Player and Rule lists, an empty Player pane when no players are online, and a smooth minimalist Ping graph.
- Protocol 46 (unchanged): compatible with v0.41.0 servers.

### SHA-256 Checksums
```text
6e525efdf5abca17edb2d8d2312695cc6f970673ae19f64ec38a1ae473462310  SA-MP-Plus-Setup.exe
99f030ff4cb161a1d45dfeb8ab9e828874c66becfd9d3eab5e2bedaef1d0230c  samp-launcher.exe
9cc162496fea6a0c40e1040a37dc19487d9d766bcbfe32f1bea1b73c3381a738  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
828bb14faf86f12b524ffcb0894063c50e381c42b4ba3ade3adfcf069bc9691c  samp-server-windows-x64.exe
337a4d2f0899a60437228bb4258d010186e0d52dfb4bb2a8ac7e18a2f711acae  samp-server-windows-x64.zip
698ad1a2de652ac523c8461b54028033ad487ae02ae3126a0ed4757b22e71233  samp-server-linux-x64
69ae0edfc3d4f2b3d84dec1545db8cd23ff6620f6fa3dc171f28cea5a9d1ab86  samp-server-linux-x64.tar.gz
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.41.0 — 2026-12-25 00:32 UTC+3

- **Date:** 2026-12-25 00:32 UTC+3
- **Protocol:** `v46` (`SAMP 0.3DL-R2`)
- **Source commit:** `4d4cae8`
- **GitHub Release:** [v0.41.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.41.0)

### Patch Notes
- New map renderer: buildings are drawn in large batches instead of one by one. The picture stays the same, and busy places with long view distance run much faster. If your graphics card shows a problem, set `mapbatch=0` in `sa-mp.cfg`.
- Fixed a small hitch several times a second on servers that remove many buildings, and a waste of CPU time in the game's sound code.
- Weapon animations: other players hold, aim, fire and reload with their real weapon skill, also while they step sideways.
- Getting in and out of cars, jacking, bikes and scripted exits play the same animation for everyone, also on slow connections.
- The game keeps running when its window is in the background. You no longer slide or walk on for other players, and coming back needs no catching up.
- Players who are away take no damage, and nobody can damage the car they sit in.
- Fixed: effects volume 0 went back to 75% after leaving the game window.
- Fixed: the game had no sound when Windows had muted it in the volume mixer.
- Fixed: respawning reset the weapon skills that a server had set.
- Fixed: the Discord overlay minimised the game again and again.
- Flamethrower, spray can, extinguisher and rocket launcher show the same flames and flashes to everyone.
- Climbing: other players grab, pull up and drop at the same moment as on their own screen.
- Fixed: a lost packet while joining no longer ends in "Server closed the connection."
- Protocol 46: client and server must both be v0.41.0.

### SHA-256 Checksums
```text
748ffb9841c7c906794a3ec34886af8c164a36d9208497c5bf586e2095354550  SA-MP-Plus-Setup.exe
a471f024718c323ee0d82a177f084aed1770fcb477eb934dfe9fc14d81c721e2  samp-launcher.exe
747f1d374f24a1c7b483e61c2b1e8da090eeb7c6fb4a3de07cf06f240488641c  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
a363893dd58b262c0943f9731ef6abdfb650514ea221fc8b799e3d21386f924e  samp-server-windows-x64.exe
cd672a43019123b0ef577177b7ce6ff774705daf288827788a5aefb0ed6c46eb  samp-server-windows-x64.zip
9c67e45816c400540e168be7626beb99d03d45c36e96ed1ece3e6a18444f300e  samp-server-linux-x64
16828ebf66d740502933f58915ca415b556571957d92533dfc479d2df02c8ffd  samp-server-linux-x64.tar.gz
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.40.5 — 2026-12-24 22:20 UTC+3

- **Date:** 2026-12-24 22:20 UTC+3
- **Protocol:** `v45` (`SAMP 0.3DL-R2`)
- **Source commit:** `196b495`
- **GitHub Release:** [v0.40.5](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.40.5)

### Patch Notes
- Dialogs now follow original SA-MP: same skin, sizes, positions, colours, hover and pressed buttons, scroll bar, Tab and arrow key focus.
- Class selection (`<<`, `>>`, `Spawn`), the scoreboard, the chat input box, the chat scroll bar, the F1 help and the model download panel use the original look too.
- The original skin and mouse cursor are built into the client. A `sampgui.png` or `mouse.png` in your GTA folder still replaces them.
- Password fields show dots, and long text in an input box scrolls with the cursor.
- Empty lines in a list dialog no longer make a row, so `listitem` matches original SA-MP.
- Protocol 45 (unchanged): works with v0.40.4 servers.

### SHA-256 Checksums
```text
8fcdc0da913a0cdbc34bdf5c72234e1dead2c286caf3da6e2ac8d821390a1861  SA-MP-Plus-Setup.exe
38ff6d829a3171d7802e63d9a4ed1eaf4e0e244414f53f220f2b2e1e95dfb694  samp-launcher.exe
1bdec0632acdf45be9f520df2b319601fa284d9a27f885656be2cd2bc7ea548e  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
2053be95cb1a1d9f2048b59d9cd9e70ae7a89c5d0344dc0d416dd32b8a397199  samp-server-windows-x64.exe
7b031907e4f78de399c1a8860f9fac7938483a3d7ad52c0e3498515ed4eaa0e4  samp-server-windows-x64.zip
4bafe32859c137a8e7707bbc2823c7638707cf1f995d2149ff83ca38e20d1f1e  samp-server-linux-x64
17758b6c4b061b51f41eb1c9fec1a6f7a1eceb182e27779a753559e3ecb700e6  samp-server-linux-x64.tar.gz
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.40.4 — 2026-12-24 02:37 UTC+3

- **Date:** 2026-12-24 02:37 UTC+3
- **Protocol:** `v45` (`SAMP 0.3DL-R2`)
- **Source commit:** `9c6b68e`
- **GitHub Release:** [v0.40.4](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.40.4)

### Patch Notes
- Driving sync: other players' cars are relayed at the original SA-MP rates (every packet within 150 m), so nearby cars no longer trail behind or stutter.
- Smoother remote cars: drivers send their position every 30 ms, and other players' cars blend corrections gently over GTA's own physics (as in MTA) instead of snapping to each packet.
- NPC test cars take right turns smoothly (no more snapping through corners) and no longer jump when their route loops.
- Death sync: a dead player keeps receiving everyone's movement, so other players no longer look frozen or keep shooting on the dead player's screen; the body keeps its nametag.
- Vehicle damage: shooting an NPC's car damages and blows it up for everyone nearby, and the NPC dies inside the car.
- Shared fires: molotov, flamethrower, grenade and car fires burn in the same place for everyone, and an extinguisher puts them out for everyone.
- Climbing: other players climb at the same moment and on the same ledge as on their own screen.
- Returning from a pause shows everyone at their current position at once.
- Players, cars, fires and muzzle flashes are visible from much farther away.
- Fast bikes, boats and aircraft trail less behind on slow connections.
- Fixed: boarding a boat, or driving a car into deep water, blew up the vehicle.
- Fixed: a crash when a player was removed from a vehicle that no longer existed.
- Fixed: a cause of the game freezing while loading.
- Protocol 45: client and server must both be v0.40.4.

### SHA-256 Checksums
```text
e7fb2a83f9f18bbb4d5404c7371ba316dc7e678c5b9f47c6dd018ceba239783e  SA-MP-Plus-Setup.exe
1e67aebeb10ca224640f2d427bd8fd2c358a3f278cc00b43d26c116acc9a506f  samp-launcher.exe
95ac0f2e07ea59a869a3c85538be396a94f4484c9b9a0c84e765f4efc7f549ec  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
a51a188e947fb2911fb5cdc15f9871b45182eb1c761fba2dcde95651ebfc0e37  samp-server-windows-x64.exe
f023277b09b06a2ae56864c057cdd74db8c6b8739d71b6a6a49e1d3e1aa49a7f  samp-server-windows-x64.zip
718d99e2def6880632d73410d67512942024513650ca334a38c3cec3be7212b4  samp-server-linux-x64
1be9c7ffe7e7adae8b652ac1d9c2938954e29d8fa5b25969ec5bb03e8b1d1c2e  samp-server-linux-x64.tar.gz
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.40.1 — 2026-12-23 02:53 UTC+3

- **Date:** 2026-12-23 02:53 UTC+3
- **Protocol:** `v43` (`SAMP 0.3DL-R2`)
- **Source commit:** `f68c57e`
- **GitHub Release:** [v0.40.1](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.40.1)

### Patch Notes
- Server-side hit registration: a gun hit counts only for a bullet the server accepted.
- The server console follows the original SA-MP layout and writes server_log.txt.
- New server packages: samp-server-windows-x64.zip and samp-server-linux-x64.tar.gz, with the SA-MP server folder layout, the include files, the Pawn compiler (Windows) and a new freeroam gamemode.
- Fixed: PutPlayerInVehicle right after CreateVehicle did not seat the player.

### SHA-256 Checksums
```text
2525984303d9d987ed534a89977355b9d0302581028639185ef9fa51ceb0bbe1  SA-MP-Plus-Setup.exe
671d8d8b870fc4c6741531c70bee949108087ee6afc718946e6f862fb0fad24d  samp-launcher.exe
9a932a6a87764507202c42ad0331e578f8c4921b80445f2268c97560a1262d5b  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
114c21e83a3470c005afc6bc58664c4d9b6c26a6180b59a3045a55dbd0a3716b  samp-server-windows-x64.exe
519e2f9e44d79c05ac5d806a4a7943ee80124a362188e925e0b1499ef64ecbd5  samp-server-windows-x64.zip
850d68426f635f4f59c70484427c3c29a53d36f73ae8528d1ddcea7a272136a6  samp-server-linux-x64
5cfcbc5c6d8921c8fac387df0f84252172725d93ab06f6ed6704fa0b9bad3f22  samp-server-linux-x64.tar.gz
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.40.1 — 2026-12-23 00:44 UTC+3

- **Date:** 2026-12-23 00:44 UTC+3
- **Protocol:** `v43` (`SAMP 0.3DL-R2`)
- **Source commit:** `13220bc`
- **GitHub Release:** [v0.40.1](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.40.1)

### Patch Notes
- Server-side hit registration and the original SA-MP server console (v0.40.1) (`13220bc`)

### SHA-256 Checksums
```text
b054832c388a7084d48e1cb61a93855d23906a73db2aeb143b5dfb36be4ec7a3  SA-MP-Plus-Setup.exe
6dff97ba6bef27e8eb8cc309ec67fee08eda1aac951dbdbda8b1d089e27d8ec5  samp-launcher.exe
8b5fb4d72ef523f03c1a19fad79aff179e068c640d890801a4615f2014cf8b10  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
a990d1270cdc47ba99ed926caedd7f7fb0742f110adbf8f8169de0766e2f1c6c  samp-server-windows-x64.exe
850d68426f635f4f59c70484427c3c29a53d36f73ae8528d1ddcea7a272136a6  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.40.0 — 2026-12-23 00:08 UTC+3

- **Date:** 2026-12-23 00:08 UTC+3
- **Protocol:** `v43` (`SAMP 0.3DL-R2`)
- **Source commit:** `0aa7659`
- **GitHub Release:** [v0.40.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.40.0)

### Patch Notes
- Protocol 43: vehicle enter/exit flow, state callbacks and sync fixes (v0.40.0) (`0aa7659`)

### SHA-256 Checksums
```text
16d5bad3082ee91861563f1d68a3f8b5ec35e7f5ae27efac7561d50bd302d6c0  SA-MP-Plus-Setup.exe
4ab5c3e460bbade770b3dc743a36e9a5eb25eb9b129e41e5857df00e807f2223  samp-launcher.exe
7c45cc17bf36b292add130fc049d2e119ce38bd125fb6906f2ee12f1fb67bddf  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
7ca199088b7ac53a29080dba91c1955bce027a74eb04194c771b677930952b81  samp-server-windows-x64.exe
d0a068051b06e260017446d4ac76545cfd80af43abca8655eb96daace4035f43  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.38.0 — 2026-12-22 19:41 UTC+3

- **Date:** 2026-12-22 19:41 UTC+3
- **Protocol:** `v42` (`SAMP 0.3DL-R2`)
- **Source commit:** `88d56ba`
- **GitHub Release:** [v0.38.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.38.0)

### Patch Notes
- 2DFX: tyre marks and stains on the ground are drawn again, better FPS on the Advanced setting, version 0.38.0 (`88d56ba`)

### SHA-256 Checksums
```text
312820eb74a8587a2f78ed04be7305ade038398136e17a5ea74e002459bce807  SA-MP-Plus-Setup.exe
2126f221bc1365e995a67ea64f864b5c8e799e2b49ffbcc7afc049b9dbf45899  samp-launcher.exe
964154a8a7315554fad6ad4d8ed859c53cbae77237894007d7dcc92e1f04a0b2  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
5d313d4fa848d2859072c5c0074e2620b89ec1eae276d613695ef888a0529214  samp-server-windows-x64.exe
35a5daa422f36dc9998eee476451017d05bdda246a9ea3d1e3062b026cd6084b  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.37.0 — 2026-12-22 18:25 UTC+3

- **Date:** 2026-12-22 18:25 UTC+3
- **Protocol:** `v42` (`SAMP 0.3DL-R2`)
- **Source commit:** `d852cce`
- **GitHub Release:** [v0.37.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.37.0)

### Patch Notes
- 2DFX frame cost: lamp registration, searchlights and light pools are faster; version 0.37.0 (`d852cce`)

### SHA-256 Checksums
```text
722bdf66613d987746f5bd6a0e14fe14576eae2b1699f13634cb13a5f377b006  SA-MP-Plus-Setup.exe
7ffb92a0d287d6e2e325b7a291fcd1f3255c71a36899dca29e39d2f54352f10b  samp-launcher.exe
4e6b04de5fb88d79657d6e1127cc6a45a8be27cc00d9df721e93ff9c90867e9d  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
c32225d44309396a46358ddbf2d6d7149af0ef86415b31c44ec091bb426b1b55  samp-server-windows-x64.exe
86d216c5127a6bd2e3917c224401571ed2cce461785c8ad140996e9c49060f7e  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.36.0 — 2026-12-22 00:48 UTC+3

- **Date:** 2026-12-22 00:48 UTC+3
- **Protocol:** `v42` (`SAMP 0.3DL-R2`)
- **Source commit:** `d2b8722`
- **GitHub Release:** [v0.36.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.36.0)

### Patch Notes
- Version 0.36.0: the public v0.35.0 overwrote a local install with a DLL that lacked the .asi fix (`d2b8722`)

### SHA-256 Checksums
```text
e0da96eb1a752ccb981a9e27fb3c58fa6c848d6d36ef2ba8faeefdce153d6963  SA-MP-Plus-Setup.exe
e6db9663d7246383cfb74deffd72b330681e0a50684d56cf0e09e68ff9dd17a3  samp-launcher.exe
9f1d930b8c279204551df752b40b907a454b62d1180b3a5ebc8c130a65fb6483  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
7dab397fd1f9ae4c2ce88393629ac2185f03ecbf1acc6500ee920038a9c6862d  samp-server-windows-x64.exe
6af73b19170ace18405abd51a218c8ea5ddc73c52bfdd0b5214cefe9d06af13a  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.35.0 — 2026-12-22 00:23 UTC+3

- **Date:** 2026-12-22 00:23 UTC+3
- **Protocol:** `v42` (`SAMP 0.3DL-R2`)
- **Source commit:** `97b33c6`
- **GitHub Release:** [v0.35.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.35.0)

### Patch Notes
- .asi mods load on original SA-MP servers: the vorbisFile forwarder replaced the ASI Loader, so safe.asi never started (C-77) (`97b33c6`)

### SHA-256 Checksums
```text
0b805a026daa371db4ebe92144188d83557e3e1b401c754b1ea2dc8cadbc4d6d  SA-MP-Plus-Setup.exe
ec50612982c7ff9c88e486520055118d236c1546b435f90158fdaa42e79ec92a  samp-launcher.exe
5ed4fb7d6c72cc3a5fcb43050289fb46c6e759e76ee1ce19740ab1dcd5520dc0  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
c15cfef35afe3428dfbc3a4170f82a768395ef03f71f6ba01eb57bf6c0f4b8e4  samp-server-windows-x64.exe
9c2e5cc5f6b37b31b9b0624b9ce82cfd8e4bf7ea4b7df5ec3bd7708b576ae4a5  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.35.0 — 2026-12-21 23:46 UTC+3

- **Date:** 2026-12-21 23:46 UTC+3
- **Protocol:** `v42` (`SAMP 0.3DL-R2`)
- **Source commit:** `da71f89`
- **GitHub Release:** [v0.35.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.35.0)

### Patch Notes
- Version 0.35.0: the public v0.34.0 replaced the local DLL with a protocol 41 build (`da71f89`)

### SHA-256 Checksums
```text
7325ba35e483565eaadff519163dbd7834e06615b2d7d4b5d7a4f490ad0bd9d2  SA-MP-Plus-Setup.exe
638675939d1560eddc8c1db5ee73c2b0a1906e9e3f5dc2e106f00c777b38e9ff  samp-launcher.exe
007819fd21976c8961c28b75b9a78446c5a29b0540501fb5e918c78a0681448d  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
129ad07c86c25f1937d783f2af59b3edc9d9ab6ad41fdf76c8fdf79879df244c  samp-server-windows-x64.exe
9c2e5cc5f6b37b31b9b0624b9ce82cfd8e4bf7ea4b7df5ec3bd7708b576ae4a5  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.34.0 — 2026-12-21 23:34 UTC+3

- **Date:** 2026-12-21 23:34 UTC+3
- **Protocol:** `v42` (`SAMP 0.3DL-R2`)
- **Source commit:** `1c7ce31`
- **GitHub Release:** [v0.34.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.34.0)

### Patch Notes
- Per-second blinking, checkpoint blips, textdraw transparency and object materials work as in the original (protocol 42) (`1c7ce31`)

### SHA-256 Checksums
```text
c1b056b35e591dda14d4d6c02a818b8c353c6c9774bb3d8c27d71f3f0f837e58  SA-MP-Plus-Setup.exe
5041440280d886d28997c29dc23cf77602e4b92c330ef317c459a2c727f1e7b0  samp-launcher.exe
e221d33afac7fadc06a16217336f7da7c73037349346cf0afe2a588a536a0db2  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
f2e1e8e5aa224f8b4d51ce22330003fdcbc88ff9b293a6643b77884098204eb2  samp-server-windows-x64.exe
6ca06efd9947a16491c7cd87dad686a0c00e052c5056bb88cfb247d5e06bc362  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.34.0 — 2026-12-21 22:34 UTC+3

- **Date:** 2026-12-21 22:34 UTC+3
- **Protocol:** `v41` (`SAMP 0.3DL-R2`)
- **Source commit:** `38d6f1c`
- **GitHub Release:** [v0.34.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.34.0)

### Patch Notes
- Fixed HUD blinking, objects of two scripts getting mixed up, and interior objects (protocol 41) (`38d6f1c`)

### SHA-256 Checksums
```text
e447ccc3cb721e32c9b3f9a6bdc01df4da72304ac8ccbb3b8a06f507626b5b1b  SA-MP-Plus-Setup.exe
e584c3ec81341904d11ac1ae8c9d8ecd26b1a4c6602959a960544ca7d76e05d1  samp-launcher.exe
4e1050d74ca96da49ec378657b7c5afeaf83a0d362d295e8113771c679212e60  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
b8db870b2911b63abbb8aacc042e22c713333e71f917e7e50b67cd423e495912  samp-server-windows-x64.exe
7491ca2af5883e131678c1fe9d2c6901df63cd083de92ad77f5b56cbeb9ac535  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.34.0 — 2026-12-21 18:35 UTC+3

- **Date:** 2026-12-21 18:35 UTC+3
- **Protocol:** `v40` (`SAMP 0.3DL-R2`)
- **Source commit:** `b502464`
- **GitHub Release:** [v0.34.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.34.0)

### Patch Notes
- Streamer object selection and editing, material text, streaming of distant objects (`b502464`)

### SHA-256 Checksums
```text
1f87bacabf7fee5463925c54dfa9a2cc79f12dd62a9a0b182d0a3411bb05879f  SA-MP-Plus-Setup.exe
7c4153b49b23306e7202f8eef20d9403e6c062d93494e349f146e336fb4a8434  samp-launcher.exe
0e3c4025258436163e67f952b80113063305f62e6b2ec58d1608deee35b78c1d  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
f1ab4fae1157dc91411aff9c3aaa4eee075395d8d28d4db400cfa9c27aa87cae  samp-server-windows-x64.exe
65d03c0579eb08d3574230320394bb27b5030406c00ba817551c98488dd97c2e  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.34.0 — 2026-12-21 17:43 UTC+3

- **Date:** 2026-12-21 17:43 UTC+3
- **Protocol:** `v40` (`SAMP 0.3DL-R2`)
- **Source commit:** `ebb2dd3`
- **GitHub Release:** [v0.34.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.34.0)

### Patch Notes
- Object materials per object, object streaming natives, labels as in the original (protocol 40) (`ebb2dd3`)

### SHA-256 Checksums
```text
5c4b22ab87864dcaadd8613690aa37810baea6e76d18f3741f566b7d55127fea  SA-MP-Plus-Setup.exe
3ecaeb2aeb14d78d05414e4c985453f58985f56308b7400cc9b7416b740aace8  samp-launcher.exe
198cb938c5c1bc6df38d35391f336e999e2acb6991503041d36c17ebc4d6c15f  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
fa7df9f5812d9075b6fcef127c24c18ba32de159a69158f7d56f856ba0506c6b  samp-server-windows-x64.exe
256e11d199ab8088feac5f7ee0bab30a01b69b6c952300ed608555eefdcbc1a6  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.33.0 — 2026-12-21 05:47 UTC+3

- **Date:** 2026-12-21 05:47 UTC+3
- **Protocol:** `v39` (`SAMP 0.3DL-R2`)
- **Source commit:** `8dbce8e`
- **GitHub Release:** [v0.33.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.33.0)

### Patch Notes
- Ported Project2DFX again from upstream 4be7368 and fixed the root cause of the world popping in and out (`8dbce8e`)

### SHA-256 Checksums
```text
d987885b680fc0b3faf8fa4965fc47123e8b5234600d58055f8fb3a81d62e663  SA-MP-Plus-Setup.exe
272bb94c53f9d91afb70d415b1144eef24e377caec24d0d453c1d13041d9552f  samp-launcher.exe
84fcad58fa607d5d2fc8468230b55922764a5db527a61a2669006d3e2001fddd  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
2acd2417b417b308d9c1e4a08e13bb893aebdd5a60a75f420373ce128a8d0052  samp-server-windows-x64.exe
d1d15dd900144308bc4e412e55adfc9fd99afaa2a3f96967407827481d2fb3c3  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.32.1 — 2026-12-21 04:26 UTC+3

- **Date:** 2026-12-21 04:26 UTC+3
- **Protocol:** `v38` (`SAMP 0.3DL-R2`)
- **Source commit:** `78cf10e`
- **GitHub Release:** [v0.32.1](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.1)

### Patch Notes
- Project2DFX v0.32.1: ObjectDistance/IPL parity, TimeCycle restore and a corona overflow fix (`78cf10e`)

### SHA-256 Checksums
```text
341eefe6393cac55dc0b0bf4b467280df366227266bdd90759220da093312738  SA-MP-Plus-Setup.exe
5cf9d67d09a3ef50bbb7dfe8cd779786ec0534a8ced778bc9f9d1b204ed3d943  samp-launcher.exe
b3174a8a7983816f950189d1a498d472258deb6317c60d3304a15032515d4fdb  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
1b2f07d5d5506a1a880390638710967a9787c345f56cf136dafcbeddab7e63c7  samp-server-windows-x64.exe
443f7c1d25dcabaeb5a9654d230c309575d941f42a8b73f819ba1fa41d283e8f  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.32.0 — 2026-12-21 03:02 UTC+3

- **Date:** 2026-12-21 03:02 UTC+3
- **Protocol:** `v38` (`SAMP 0.3DL-R2`)
- **Source commit:** `6ba7f57`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- CRITICAL F-2026-12-21a: documented the root causes and fixes of the Project2DFX distance and X/Y map popping (`6ba7f57`)
- Fixed Project2DFX X/Y frustum culling, the hand-over switch and the diagnostic counters (`bf9d874`)
- Project2DFX: normal detail distance limit, stream-safe LOD preloading and the full 3D-to-2D view cone (`38734e2`)
- Raised the renderer list limits and added overflow guards and alpha list capacities (`71b7017`)

### SHA-256 Checksums
```text
7ff7d7ec22f160d773f4bfa70244388f3f518adc8ddb5c2876af3478f3b53ca4  SA-MP-Plus-Setup.exe
eca16f4aede61b55601d4119a98f597967426e880e020b0b7bda2ce84e43b15d  samp-launcher.exe
375a06b7aace7c7c53d0406f312e7483021f458deb6e2f5a3a2428e1eb0eaea0  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
0afd92f57d72e314211a79ca6eba2d472e2a434144cb46b2d722898603683937  samp-server-windows-x64.exe
92cf39e0fde7e3f6d5840b4cf28ae175a0f101247f7f154fc35d7b9df02732a1  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.32.0 — 2026-12-20 20:02 UTC+3

- **Date:** 2026-12-20 20:02 UTC+3
- **Protocol:** `v38` (`SAMP 0.3DL-R2`)
- **Source commit:** `78c5020`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- Refreshed the launcher with the Soft Ember theme and fixed the translucent server banner pipeline (`78c5020`)
- Hardened server banner config parsing and added the --banner option (`3d47af4`)

### SHA-256 Checksums
```text
98187bb67068cfa7c70ec06b0657673efa93640af282d5bdff065d27e62b7094  SA-MP-Plus-Setup.exe
cbfbef6e551df65e5a85ceb41a55a50aa358184367aad099f2d4466e3856d187  samp-launcher.exe
f7b44c568b7bb5954393195052b2915a84d24b904efb6290f277162363bed3eb  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
c9f5b3e72436a10dbd08fe45a775020c6686ff7dbdad6a5905196bb81b8d7fd6  samp-server-windows-x64.exe
92cf39e0fde7e3f6d5840b4cf28ae175a0f101247f7f154fc35d7b9df02732a1  samp-server-linux-x64
8c0dddb6f29c7fbf3759c8585922be853e8799a0882da63d0a6cf9dae0cc8ecb  server.cfg.example
```

---

## v0.32.0 — 2026-12-20 05:40 UTC+3

- **Date:** 2026-12-20 05:40 UTC+3
- **Protocol:** `v38` (`SAMP 0.3DL-R2`)
- **Source commit:** `5b7c71d`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- Project2DFX: ground light pools that turned into full-screen light are off, corona limit 8192 (`5b7c71d`)

### SHA-256 Checksums
```text
f717efecc305c7e71038f8c073defec5096caf3c3bbac51fa44de884e16a6a9e  SA-MP-Plus-Setup.exe
b535bc517cbce999256cf9b22281db5400ba3125dafead8e7222779d899b7723  samp-launcher.exe
b1250a83df65d6d4b73e7d1fe4e9c18597364f085fbf329badd4d1d78e596eea  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
4b5783af92906eec55a990351020de97a4778379294cd11e4ce32f89ed68c5ff  samp-server-windows-x64.exe
5da671186b67a410cea16c017e556a779f6d3159f397c9f022f9b5edb187fe32  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.32.0 — 2026-12-20 05:31 UTC+3

- **Date:** 2026-12-20 05:31 UTC+3
- **Protocol:** `v38` (`SAMP 0.3DL-R2`)
- **Source commit:** `9e5cea0`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- Project2DFX field log: a status line every 2 seconds, marker with F7 (`9e5cea0`)

### SHA-256 Checksums
```text
bffedcd44ad1472c754777d411d51db45e168cf750cea95bf19d4f06fd7e9279  SA-MP-Plus-Setup.exe
7b687b0602dd4968d186a6e84c16637edbc4542a32b4f30af45c014db2911d08  samp-launcher.exe
cf8ed1e7c54d8dc9887e0e256238f9cf14b70fa512c6a34e023127c5de73c877  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
b9a203e39e156c00650992115c4b5d8ecfa675f90ee8cfecc15b574e7b44cb4a  samp-server-windows-x64.exe
5da671186b67a410cea16c017e556a779f6d3159f397c9f022f9b5edb187fe32  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.32.0 — 2026-12-20 05:25 UTC+3

- **Date:** 2026-12-20 05:25 UTC+3
- **Protocol:** `v38` (`SAMP 0.3DL-R2`)
- **Source commit:** `0c41766`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- Project2DFX draw distance as upstream: the fog ramp no longer shifts and the scene no longer turns foggy (`0c41766`)

### SHA-256 Checksums
```text
9bea101bd87d371cf65f8171bb270ead62b0302a5ed7d9adb73ec7244c56a5ad  SA-MP-Plus-Setup.exe
4fff1bf50a7845f3bf59a7e258cafc396f2601662f3aa3b4d6cb965392777fa1  samp-launcher.exe
591283f337b9ce80423ab5663f503644332689906a4f0beba5d112f703994466  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
c2eabfb56aa3182855e0a024230bd10b71b86871b0aac509ec3b221e4367cb3a  samp-server-windows-x64.exe
5da671186b67a410cea16c017e556a779f6d3159f397c9f022f9b5edb187fe32  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.32.0 — 2026-12-20 04:54 UTC+3

- **Date:** 2026-12-20 04:54 UTC+3
- **Protocol:** `v38` (`SAMP 0.3DL-R2`)
- **Source commit:** `5010d1c`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- Project2DFX: removed the second point light on stock lamps and the distant star corona (`5010d1c`)

### SHA-256 Checksums
```text
1ac39cf15cd1fb9ea066c4d8d1a91982e9251f2cefa586ee63187d84bb1734d2  SA-MP-Plus-Setup.exe
97f12651a34595fd5ddac37e8d4c469d8a48d8f9ccf5346dbaaf86aa928e05a3  samp-launcher.exe
a50072cbe405ae2a0936be1bd5331fd500c7dddcf46621a0d60934e8813de3a5  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
36676877f0fa36c0abb66383ef7a315652c5c956410d478769bc40814dc808ba  samp-server-windows-x64.exe
5da671186b67a410cea16c017e556a779f6d3159f397c9f022f9b5edb187fe32  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.32.0 — 2026-12-20 04:28 UTC+3

- **Date:** 2026-12-20 04:28 UTC+3
- **Protocol:** `v38` (`SAMP 0.3DL-R2`)
- **Source commit:** `36b068e`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- Stopped the single-player shop script in interiors; DisableInteriorEnterExits works (`36b068e`)

### SHA-256 Checksums
```text
6150f6452c210d642e5966f467385a84bf36c3a0fc6dfb8f9c750b3c1c8fc1eb  SA-MP-Plus-Setup.exe
10893b46c4530131f2473a34e2efc38de9f78704ee9923b4c223d12892b0f668  samp-launcher.exe
a73167f2560afd1e09e74ea5fa26be0529ef354f7b0de46cea3f1fe0cb5c7628  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
a8b2e7e17736d2584bd9c7ba6d001a9bc40e216fd658d690f55a4827fd2714a8  samp-server-windows-x64.exe
5da671186b67a410cea16c017e556a779f6d3159f397c9f022f9b5edb187fe32  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.32.0 — 2026-12-20 03:58 UTC+3

- **Date:** 2026-12-20 03:58 UTC+3
- **Protocol:** `v37` (`SAMP 0.3DL-R2`)
- **Source commit:** `4694338`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- Objects attached to vehicles use GTA's own attachment; fixed a visible list overflow (`4694338`)

### SHA-256 Checksums
```text
07d65c2c09e31427c61f97ed8c3600f073fbd26fa46872f8018ec6da3a149db9  SA-MP-Plus-Setup.exe
1de78667d7c9a3146878213344788729aa51095835cf8462abb41220ff73a236  samp-launcher.exe
a5da15629a893904e950678da8d155e3008024de5e97802d0c20f052285c62be  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
9a76ebd5d30d322525b18d6156d231004e7230f0026b0f8f8d75a5baa227a91a  samp-server-windows-x64.exe
e568bfed62bcd03639abba103e5ec94696fd0a7c65a883bba004b9e397bbbd5c  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.32.0 — 2026-12-20 03:30 UTC+3

- **Date:** 2026-12-20 03:30 UTC+3
- **Protocol:** `v37` (`SAMP 0.3DL-R2`)
- **Source commit:** `b03ac9d`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- The vehicle snapshot no longer exceeds the frame limit (`b03ac9d`)

### SHA-256 Checksums
```text
ab551428d0ca9400cd6bc6c4d5174a80defd34e7ba43374afd8f2f557107ecc3  SA-MP-Plus-Setup.exe
4cb5ff649ff2a8465518bdaf65c5e535756491f1ff3879780a72008cecb7ae87  samp-launcher.exe
7537ca8910316610ff7520cd5cb6de47096476857e79b9abc96038bb34177fef  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
cea6abf1e91bcb2a01006bc41e0f0af78a7a5661c866ab52887dbedcd7acca7f  samp-server-windows-x64.exe
e568bfed62bcd03639abba103e5ec94696fd0a7c65a883bba004b9e397bbbd5c  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.32.0 — 2026-12-20 03:20 UTC+3

- **Date:** 2026-12-20 03:20 UTC+3
- **Protocol:** `v37` (`SAMP 0.3DL-R2`)
- **Source commit:** `c93f875`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- Fixed Project2DFX depth buffer, ground light, cone and corona drawing (`c93f875`)
- Fixed an autotest bug that reset walking and keys in normal play (`3792c32`)

### SHA-256 Checksums
```text
b7246049c518bff92a5327031fb78f210845fb963715d4011b0163036eb8fb01  SA-MP-Plus-Setup.exe
f06ea628825900d2bec994056cefa84126f1c12e2d6269ec2e31d6080c9c53d5  samp-launcher.exe
eca31fe744c2a42121c0520abe8238453fb3fe7036db1b54b3ec3303e4f011e5  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
5dc7dc32379126f681f33318e9e88932e89ff70229fa65b038bd25354f204c30  samp-server-windows-x64.exe
42eadd7db96750f68ceee05f7bdc2c590ad839eefb1a91a7ba7890525af86cbd  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.32.0 — 2026-12-20 03:06 UTC+3

- **Date:** 2026-12-20 03:06 UTC+3
- **Protocol:** `v37` (`SAMP 0.3DL-R2`)
- **Source commit:** `822a54a`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- SetVehicleNumberPlate works as in the original (`822a54a`)
- The animation index is limited to its own library (`5724c72`)

### SHA-256 Checksums
```text
ed0a437fb40384628147abd6549a0026f981e011d369c469c6f6ad829d5d66bf  SA-MP-Plus-Setup.exe
a65eea6f22b254594c5b4e1bc7a97e7929794bbecefdebab7cc1fb75ee9d8d4f  samp-launcher.exe
471bccd799534aa285653c5e98ec60631910ef8c251c5a55aed67a2447062c01  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
0c418cd009c39b5a5230568ea245eed3b6f891197982a257810b1e31ec975a08  samp-server-windows-x64.exe
42eadd7db96750f68ceee05f7bdc2c590ad839eefb1a91a7ba7890525af86cbd  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.32.0 — 2026-12-20 00:36 UTC+3

- **Date:** 2026-12-20 00:36 UTC+3
- **Protocol:** `v37` (`SAMP 0.3DL-R2`)
- **Source commit:** `5a6d9e8`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- GetPlayerAnimationIndex and GetAnimationName return real data (`5a6d9e8`)

### SHA-256 Checksums
```text
b45b98a4e2878ef225ad35a6463a12ac6b7bc23b908e6c98fe54477eae0ec63d  SA-MP-Plus-Setup.exe
2efbfc59b4f068632113862861b1351c526761233e330660766f8fa26eef89a8  samp-launcher.exe
3bcb153960f9fcbc5a2f4411136edbe4ebd45a781d3bdec3b8a52f37e02a421c  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
451b0a99f1ec781f28924219e6eec457c10485984ae405ce8538bbcbe1320a1e  samp-server-windows-x64.exe
94751aa67f79e50505d8a59aed40a4b432e885b14026ad23fc4e6ff46c780159  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.32.0 — 2026-12-20 00:19 UTC+3

- **Date:** 2026-12-20 00:19 UTC+3
- **Protocol:** `v37` (`SAMP 0.3DL-R2`)
- **Source commit:** `c32f655`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- Spectator mode, actor animations and actor virtual worlds (protocol 37) (`c32f655`)

### SHA-256 Checksums
```text
e6a2e9a1f7f7c6104d6ca907a29aecabb5e883eb733a506dd6d6cab846899a01  SA-MP-Plus-Setup.exe
1d5291cea97274fe5d4970e4c1b5110f9f3e74035b3e2e350862cbed1627d427  samp-launcher.exe
58559c017d7e4b900d06a0b0f8d66ef47b0d6d61e69d20c4615fe2e02f5d032c  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
36cbb453ee23ff413dfec34f45c4f74c55211a48d9617c90a104188a3c60e6c8  samp-server-windows-x64.exe
645f9220903b8ea7e6249f84e72b5de3d97074438387ce0e660693e865fbdbcd  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.32.0 — 2026-12-20 00:05 UTC+3

- **Date:** 2026-12-20 00:05 UTC+3
- **Protocol:** `v37` (`SAMP 0.3DL-R2`)
- **Source commit:** `e57a3f8`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- Creating and destroying vehicles at run time, virtual worlds, team damage and SetPlayerName (protocol 37) (`e57a3f8`)

### SHA-256 Checksums
```text
3119201cd9cf694eed6b45497d698a574bb4adea105937a8951ce4299648d6b6  SA-MP-Plus-Setup.exe
d3b41bee67d87b2b6f5e1bc16df72ba060468a8a7f10eb50a010ea9c1e876682  samp-launcher.exe
5c8ad9e1697669d176ac0e20acc7ccd5f379ca29bb13a625619ba18c839b0a11  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
6d4e4bf25cac39ae7b1efea4ccf066c8675b5cdaaafa997c5908de34e5b79511  samp-server-windows-x64.exe
3c75ca2edef517528f58886b4b2b1846324fe695ad2748b60147fb9f5f60a97b  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.32.0 — 2026-12-19 23:26 UTC+3

- **Date:** 2026-12-19 23:26 UTC+3
- **Protocol:** `v36` (`SAMP 0.3DL-R2`)
- **Source commit:** `caedbbb`
- **GitHub Release:** [v0.32.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.32.0)

### Patch Notes
- Version 0.32.0: textdraw model previews (font 5) and gamemode rules for weapon deaths (`caedbbb`)

### SHA-256 Checksums
```text
5d3f68777c5ff338ebbdd200310627a3772527c8e92ea4b34cd048ee6bfef8db  SA-MP-Plus-Setup.exe
57355701b8881d12305843dfac5c8b599817526aeb3c32ee950e1251f746b25c  samp-launcher.exe
99445ba52fd01dd0505df87878f117b59101c021b6c5275b2dca7ece44d6bbb8  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
d7b538e6853136912d9094376a963d49baca9c2a580203ea58b2d13285bcbf37  samp-server-windows-x64.exe
fcb733cc960b54ff1c6228d09b16b81f9464d3e6ad48b09952df6909f00c94f8  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.31.0 — 2026-12-19 22:42 UTC+3

- **Date:** 2026-12-19 22:42 UTC+3
- **Protocol:** `v36` (`SAMP 0.3DL-R2`)
- **Source commit:** `b408233`
- **GitHub Release:** [v0.31.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.31.0)

### Patch Notes
- Callback native effects, textdraw defaults, GetPlayerFPS (protocol 36) (`b408233`)

### SHA-256 Checksums
```text
0cad9d3049705869c3421f9203fc21c1c0979fa87be3a14e1f5f32fb0dc805e5  SA-MP-Plus-Setup.exe
e85970c70f468ac7d903f7ee681eb3bb12ebbf2cd46cf7f840ea6c3ba937166a  samp-launcher.exe
0f9acb7fca3b24aac9d269a5c591066e539ce3e49b33a408f1fed3d0d7135c2b  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
20dfe737918141e4202abef818561066a59a1de752f27d7f0403e6fa0b090062  samp-server-windows-x64.exe
1ea870d386a76b39a311b437b75cc1c556fb54f79f32b2a14663c3a3962008d5  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.31.0 — 2026-12-19 22:01 UTC+3

- **Date:** 2026-12-19 22:01 UTC+3
- **Protocol:** `v35` (`SAMP 0.3DL-R2`)
- **Source commit:** `3f9bf04`
- **GitHub Release:** [v0.31.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.31.0)

### Patch Notes
- The 100 health cap is gone, SpawnPlayer reaches every player, the kill feed works as in the original (`3f9bf04`)

### SHA-256 Checksums
```text
f670195eea5aac6142da173e81dacaec383315b975e7f9026032d4c9774c756e  SA-MP-Plus-Setup.exe
726934e335cc4ce93a75fdc92a1ff773aec79bd536ebc6fa8a6105484a22c56b  samp-launcher.exe
807ac5de7bc7fd56d1c85e7f9a64a3b9e71d0b663b694a1049956b1522814c14  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
4dc10656fa9b045bca674ab6c082b04759d42dfe37beb3c71035547f1b89b998  samp-server-windows-x64.exe
fc2b0bde71ceb15ce5fd1759ff81b777be0b2a87cd3abeeedd1ce1123eceebba  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.31.0 — 2026-12-19 19:52 UTC+3

- **Date:** 2026-12-19 19:52 UTC+3
- **Protocol:** `v35` (`SAMP 0.3DL-R2`)
- **Source commit:** `4c01e46`
- **GitHub Release:** [v0.31.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.31.0)

### Patch Notes
- Fixes for in-game input and clicks, being unable to walk, mouse wheel weapon switching and updater os error 50 (`4c01e46`)

### SHA-256 Checksums
```text
513fa358b303cc85aa89bf05cf97eeaac724712991ea71d801a930eaac6650a5  SA-MP-Plus-Setup.exe
eb9a60f5306687295b478a3e07f2bac8d8eaf849d5ac1799a9fd1bbdee005dd8  samp-launcher.exe
c3f8928f8cdb2382a971d08c4b38165fe6fd3cee92f71eee624fd50e5cce7ccd  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
9bea5a4e92635ef132e270f2460a6a81c9c9eb69fcb1d3a1e7f5db05e54eee9c  samp-server-windows-x64.exe
3fcbd818443d478086b9ac86958337db39c13e5a93b6b09de12f197fec94f2a5  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.31.0 — 2026-12-19 05:03 UTC+3

- **Date:** 2026-12-19 05:03 UTC+3
- **Protocol:** `v35` (`SAMP 0.3DL-R2`)
- **Source commit:** `941fcca`
- **GitHub Release:** [v0.31.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.31.0)

### Patch Notes
- Special action, drunk level, vehicle component and paint natives work on the client (protocol 35) (`941fcca`)

### SHA-256 Checksums
```text
50920eb076d13d2b64c31c6a1092159aefec8bdde1779fe80024e0a65e057634  SA-MP-Plus-Setup.exe
4b70153a07d3b1753fae5971680fecbcdc247e4ed2a28a1a8131c8de207a25e7  samp-launcher.exe
03e78a349744d9734b0a59adef9c1c5e6d70ae579b5e58c98fa1ef4e371339e0  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
ee46f3c126ca31301d1599f3f18c355b97c5fc86a0a1080fa9ffdf465258c154  samp-server-windows-x64.exe
3fcbd818443d478086b9ac86958337db39c13e5a93b6b09de12f197fec94f2a5  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.31.0 — 2026-12-19 04:36 UTC+3

- **Date:** 2026-12-19 04:36 UTC+3
- **Protocol:** `v34` (`SAMP 0.3DL-R2`)
- **Source commit:** `4595fd9`
- **GitHub Release:** [v0.31.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.31.0)

### Patch Notes
- Documented why CI was red; stable clippy rule before every push (`4595fd9`)

### SHA-256 Checksums
```text
e578ca3add4a80bee5bdf3c2e830707ca82ef18f33236dd08e82306cc63019da  SA-MP-Plus-Setup.exe
cb0bcff9b13c3c2fac68339d11e73fe649583528c2f9446a2aaedb9a95cb7c22  samp-launcher.exe
49d1291f68db8820482ae70ab0a710331a8fd660d0f751d3074c05290f530f8d  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
73da70f9a39478241a71bffac956f989957de8b56a3c6710d25ca1372ef5c2fa  samp-server-windows-x64.exe
2fd3b885e59189486db6bf671f17c675ceba27a2156d8eb92d150d3015856ac4  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.31.0 — 2026-12-19 04:23 UTC+3

- **Date:** 2026-12-19 04:23 UTC+3
- **Protocol:** `v34` (`SAMP 0.3DL-R2`)
- **Source commit:** `fdb1e5a`
- **GitHub Release:** [v0.31.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.31.0)

### Patch Notes
- Version 0.31.0 (protocol v34): pure Rust Project2DFX, server far-LOD map visibility and 17 Pawn natives (`fdb1e5a`)
- CI clippy fixes, launcher banner badges and death/ping improvements (`edd4e49`)

### SHA-256 Checksums
```text
8fbfb5383495318bd65896adcd1c495c71ffdf074da8f71ca3b722db90625a59  SA-MP-Plus-Setup.exe
873edef6b82e7c4e5aa6247b66f03eace66b4ca22081a48f7921528e3e872590  samp-launcher.exe
33649275c033c56cc4fbfb0f3661a06c7aba051981e2d8bf7c3705c7a59642fe  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
17e3ee33c2ddb7b2ddd6d3452b388c0d2444ddd84b3fdd8a6377245c3f215b77  samp-server-windows-x64.exe
2fd3b885e59189486db6bf671f17c675ceba27a2156d8eb92d150d3015856ac4  samp-server-linux-x64
6fc5584350ced91c3676053499484f45940041d6867cb4dacf70481bb82d22fa  server.cfg.example
```

---

## v0.30.0 — 2026-12-19 02:55 UTC+3

- **Date:** 2026-12-19 02:55 UTC+3
- **Protocol:** `v33` (`SAMP 0.3DL-R2`)
- **Source commit:** `9a628ad`
- **GitHub Release:** [v0.30.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.30.0)

### Patch Notes
- Version 0.30.0 (`9a628ad`)
- CRITICAL C-67: fixed a tab character in a path (`7d64807`)
- Extended the test tool; CRITICAL C-67 (`4db1afc`)
- Removed the single-player stadium icons from the radar (`6723388`)
- Objects arrive while connecting; class selection and spawn work on large maps (`fa592f5`)
- Textdraws are drawn with GTA's font and textures, as in original SA-MP (`3fb2ffa`)
- Chat, dialog and textdraw text is shown as in the original (`fef8eb3`)

### SHA-256 Checksums
```text
f6b2566a70c0ee1ca8dc7013b2352356ec9fe0d6d278c09afd27f47434042eeb  SA-MP-Plus-Setup.exe
5ddec1c3881732db10ef72ab7571b9c1a057bca4255bb6dee948a4c68074ed70  samp-launcher.exe
3e61e62d8e44de52a6f9f89a525260f69267b53b28185b51e524e436cf019254  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
e592815183ee2ef342b778f9eb298d87ad430b61014d12e0ee65945e1886afd3  samp-server-windows-x64.exe
4c451c09a4366837d65283897402b10d015e1aa7cf6a40162e0454afe9ae1f62  samp-server-linux-x64
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.29.0 — 2026-12-18 06:06 UTC+3

- **Date:** 2026-12-18 06:06 UTC+3
- **Protocol:** `v33` (`SAMP 0.3DL-R2`)
- **Source commit:** `128bd4a`
- **GitHub Release:** [v0.29.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.29.0)

### Patch Notes
- Zesty HP is playable: fixed the spawn crash, all 7014 streamer objects are sent (`128bd4a`)
- A player killed by a weapon no longer dies twice; objects no longer vanish in the death camera (`0587da6`)

### SHA-256 Checksums
```text
295f2c44a9b6da17bd48e685498386db5cbdba8bca59c12e865524d06442255f  SA-MP-Plus-Setup.exe
9d43517f688cc9967e988eabf3231e781f84e954329e1bc7d3dddc05ea86c998  samp-launcher.exe
dfe839e9d439b290e44a864ba8a25a637dc1dc40d32942f12e8002b6afa75f37  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
0b545fb96fdc73893530dc359394a331fe4b25a640edf990951dc1d1c2063e4d  samp-server-windows-x64.exe
1dde01e3e028b66d49916f1a7a75686a1b7411cc893d1ade357723ae970671f1  samp-server-linux-x64
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.29.0 — 2026-12-18 05:30 UTC+3

- **Date:** 2026-12-18 05:30 UTC+3
- **Protocol:** `v33` (`SAMP 0.3DL-R2`)
- **Source commit:** `edd8915`
- **GitHub Release:** [v0.29.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.29.0)

### Patch Notes
- Items that could not be measured before were verified with a background test; extended the test tool (`edd8915`)

### SHA-256 Checksums
```text
d66585aa7ab9535446058cfd668405efb1a5f28c9c9cdfda88f1ebd2c7472a4b  SA-MP-Plus-Setup.exe
ab294e2128a23776a204363a60e7a21cffaaa0cda0e2773ae713ad0a71422c75  samp-launcher.exe
9ee3040b1edade64be5e8d246f8ae3d3888418e62e64266c46818fdcf74375fc  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
130f0f9083b0c144875ae4de732125edbf9c022b36a4ecee2febc44bc30c617f  samp-server-windows-x64.exe
d4b3d05c5488a4e6230c9c766599909e24a5e054abaf026e6d0e070f69926310  samp-server-linux-x64
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.29.0 — 2026-12-18 04:47 UTC+3

- **Date:** 2026-12-18 04:47 UTC+3
- **Protocol:** `v33` (`SAMP 0.3DL-R2`)
- **Source commit:** `128c8ea`
- **GitHub Release:** [v0.29.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.29.0)

### Patch Notes
- Version 0.29.0 (`128c8ea`)
- script_rpc: simpler weather/time hold type (clippy type_complexity) (`516de5e`)
- Added RCON: server console and /rcon in game (`a01b32d`)
- Scoped sniper shots are visible to everyone: added to bullet sync (`733653f`)
- Other skins no longer walk like CJ after death; UsePlayerPedAnims works (`8c82fdd`)
- Refilling the magazine on weapon switch can be turned off from Pawn (`4ff2b52`)
- Dying while climbing at high FPS: the near grab speed is capped at 0.2 (`1a69905`)
- Weather and time no longer change after death: they are held every frame (`2b71437`)
- Death as in the original: death scene when the server kills a player, chat stays open (`4e83735`)
- CRITICAL C-63: found and fixed one cause of vehicles not being drawn (`d4313de`)
- Test bots and a GTA autotest that never touches the screen (`63ee7db`)
- Vehicle and player streaming as in the original: a vehicle that drove away shows again when it comes back (protocol 33) (`b53b9d8`)

### SHA-256 Checksums
```text
6b1189140e6bf0146995de72230ee94a5c26184e9103a11f4630f2c971c27ce6  SA-MP-Plus-Setup.exe
c20da4d03260badb151616dae8f8ccd82dcb996f8a199eea00c74241dbd88997  samp-launcher.exe
c0d76a55e313a43e02e6f851645189efdcc970a3c1dff028c4134ba8602bd721  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
686f2b710cf775c7d3d04676afab7255eec8f88d9230124f315a2606ad72c563  samp-server-windows-x64.exe
d4b3d05c5488a4e6230c9c766599909e24a5e054abaf026e6d0e070f69926310  samp-server-linux-x64
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.28.0 — 2026-12-18 01:58 UTC+3

- **Date:** 2026-12-18 01:58 UTC+3
- **Protocol:** `v32` (`SAMP 0.3DL-R2`)
- **Source commit:** `c4f8233`
- **GitHub Release:** [v0.28.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.28.0)

### Patch Notes
- Version 0.28.0: fighting, melee, rifle butt, weapon aiming and full animation sync (protocol v32) (`c4f8233`)

### SHA-256 Checksums
```text
9f976ddf254cd0f54ec823c279e8310fa25beaac4be2f6799ea45809ccfedac6  SA-MP-Plus-Setup.exe
ad5939931f24f95044cee25de5e7747a2b4cc114d9dc0f0e6f6a15af5f4ecad6  samp-launcher.exe
aeb09d7dc54ef2a076cef937f9291cf2ef39c3aea6a26b77d004a3d54732fe83  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
48b149ffec775916ec9517dff979bdaa4bf214403fe86f28d0699737dc27d781  samp-server-windows-x64.exe
11917e21bf93ccaac9d47bb056bdfda9cf855b7b29b6637fb5f911ed0d3edaa9  samp-server-linux-x64
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.27.0 — 2026-12-17 21:18 UTC+3

- **Date:** 2026-12-17 21:18 UTC+3
- **Protocol:** `v31` (`SAMP 0.3DL-R2`)
- **Source commit:** `87a75e7`
- **GitHub Release:** [v0.27.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.27.0)

### Patch Notes
- Version 0.27.0: fully asynchronous Tokio+ENet sync core and MTA parity (protocol v31) (`87a75e7`)

### SHA-256 Checksums
```text
d20c83706d03711e1b3fd58007312fc5b0b669cfb30da6b84524252507134120  SA-MP-Plus-Setup.exe
c86b1e7f15519b6392a975fec6efc655dbeb3d458126c22965a8024606797b5e  samp-launcher.exe
d228f8b4cfc8e45d9d439af39c2f3d99332714a2df94102fef24e192ec1d9296  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
1af695beb465114c6eef7add89bae150ca05c40d08e4afb7a12aed2ba33bd23d  samp-server-windows-x64.exe
8ed1f2ee0754d1391f175ac42a27b7e6a8939b2a217afb748c57fc823bf17910  samp-server-linux-x64
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.26.1 — 2026-12-17 13:25 UTC+3

- **Date:** 2026-12-17 13:25 UTC+3
- **Protocol:** `v29` (`SAMP 0.3DL-R2`)
- **Source commit:** `946c7c8`
- **GitHub Release:** [v0.26.1](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.26.1)

### Patch Notes
- Version 0.26.1 (`946c7c8`)

### SHA-256 Checksums
```text
f0d0f2182f2598a358e1a4d18edf82da63c914abf7358cecdcaa8eb52d65a86e  SA-MP-Plus-Setup.exe
3b42ff7019010f2bb2ab49647d5dd3ceb888dc5250bf09f60e945cf1e083c3f4  samp-launcher.exe
5a49a547505765ec10ff2a927684a9874d0600df5701d04f90c5b76abaa84f51  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
dfe5880bebf1680bdbf77590732964dbb7c14cb32e30b1c4e65d0e2028d9c15f  samp-server-windows-x64.exe
30cb6533d43c91dd2b0835bb8327abfd402812a10c9e6ef26b5bb8fb9df22bf0  samp-server-linux-x64
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.26.0 — 2026-12-17 13:15 UTC+3

- **Date:** 2026-12-17 13:15 UTC+3
- **Protocol:** `v29` (`SAMP 0.3DL-R2`)
- **Source commit:** `7215bb5`
- **GitHub Release:** [v0.26.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.26.0)

### Patch Notes
- Animation, ped/vehicle visibility, sector and remote explosion/fire/debris sync (protocol v29) (`7215bb5`)

### SHA-256 Checksums
```text
10d2070163f795d7ba452b9f38d146d10426ea2e1e5f76be2a3215dae93cb53c  SA-MP-Plus-Setup.exe
9987e736c19db4157b72247d625868f61e35721897ddf7fe1f4fda46ffc11aca  samp-launcher.exe
ca9ae0c6cd24ef85c989c062243181c6dfd3e35d5e12b4754a405f7e68da0ad4  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
6468cd74aee950b5b8bf78edc1de73501c719f4102b8799cf0288268e7015a5e  samp-server-windows-x64.exe
a35ef1497994392a3efdbfd3e67d171ff9e2f79e539d2fb5896895f1028a7619  samp-server-linux-x64
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.26.0 — 2026-12-17 06:12 UTC+3

- **Date:** 2026-12-17 06:12 UTC+3
- **Protocol:** `v28` (`SAMP 0.3DL-R2`)
- **Source commit:** `622bbf2`
- **GitHub Release:** [v0.26.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.26.0)

### Patch Notes
- Fixed the character breaking while entering a vehicle: enter/exit timing as in the original (`622bbf2`)

### SHA-256 Checksums
```text
8382ef8e8ab25dd1703158e5f2a382fb50b7cc49ebd69794cb39ea8e10b84629  SA-MP-Plus-Setup.exe
453a9b52e5e561ba9581bf02054a3bc7bf0c5e55a8c194d2ec50bf7160da60c2  samp-launcher.exe
b04435c727cb8804f7ce4f5d9aec0dfa23076f3a93811061eda91b7560ba7645  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
200d2b89049816919db728890ed3d9d88d4e9ff052da69ec7c6da7a3122dd1dc  samp-server-windows-x64.exe
f78e85f63408ce5be6850a7835c3c34ad823814bed3130621d6dc56137496cce  samp-server-linux-x64
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.26.0 — 2026-12-17 06:05 UTC+3

- **Date:** 2026-12-17 06:05 UTC+3
- **Protocol:** `v28` (`SAMP 0.3DL-R2`)
- **Source commit:** `9890b9d`
- **GitHub Release:** [v0.26.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.26.0)

### Patch Notes
- On-foot sync is back to the original: position correction per packet (`9890b9d`)

### SHA-256 Checksums
```text
dac3e494adc977b558c6b9cac10e0fce943af7ce9bcc4f40c83d6ad8402a65ce  SA-MP-Plus-Setup.exe
7c62889b8d63014ebcd8ed020c41897e7f178f271a6ada4b92b3d654e4a76826  samp-launcher.exe
b8fa6c8bb1c4deadb6286abe775b07f650c5ba04df4be1b0448a7def1e7ed4a1  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
16c1473a7cfb2a41ebed2102e4e38d3b532efd908d1b6da0fec2b6a38681febf  samp-server-windows-x64.exe
f78e85f63408ce5be6850a7835c3c34ad823814bed3130621d6dc56137496cce  samp-server-linux-x64
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.26.0 — 2026-12-17 05:51 UTC+3

- **Date:** 2026-12-17 05:51 UTC+3
- **Protocol:** `v28` (`SAMP 0.3DL-R2`)
- **Source commit:** `8cb0767`
- **GitHub Release:** [v0.26.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.26.0)

### Patch Notes
- CI: automatic SA-MP-Plus-Releases publishing on pushes to main (`8cb0767`)

### SHA-256 Checksums
```text
cf7e832f5d5bc2a73e38bded9f5e9a7c052fd2f04c013fdde5cc19082d826baa  SA-MP-Plus-Setup.exe
e7422f9191f916619dfd14caeb6548fb953a48ccb3149c07dfdb6783159168ff  samp-launcher.exe
e854e1ab8d278c58a1ae964697a286e6a13c691e8e43ec1804bc80df56fac89d  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
4b4713b66a0032b120391f7cc984c76bf244ccf9b8223cbc04c8c5ce4fe2eff4  samp-server-windows-x64.exe
f78e85f63408ce5be6850a7835c3c34ad823814bed3130621d6dc56137496cce  samp-server-linux-x64
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.26.0 — 2026-12-17 03:42 UTC+3

- **Date:** 2026-12-17 03:42 UTC+3
- **Protocol:** `v28` (`SAMP 0.3DL-R2`)
- **Source commit:** `455171c`
- **GitHub Release:** [v0.26.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.26.0)

### Patch Notes
- Protocol 28: one-shot animations (fighting moves, climbing, falling, getting up) play the same on every screen.
- A player who enters or leaves a car no longer stays invisible or ends up on the roof.
- This version cannot join protocol 27 servers; they need updating.

### SHA-256 Checksums
```text
19d5e0f229230b7d7132668a0e1e7bb93987150cc221497e260c6b6a4ecf9d90  SA-MP-Plus-Setup.exe
038ed7630ec9150b68b6cf2a1a4dea1ca9d2c5bb126f32c3fb42cb48ac44a2ba  samp-launcher.exe
bd19d4c6a2e0846eba842ab8df77d4be6ec7ab362f6c5d4eb653b9a262488952  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
09041b112961114e34e294c572ae3ad0540d3acd184393ca3f137711fa6f49e0  samp-server-windows-x64.exe
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.25.0 — 2026-12-17 05:03 UTC+3

- **Date:** 2026-12-17 05:03 UTC+3
- **Protocol:** `v27` (`SAMP 0.3DL-R2`)
- **Source commit:** `7187861`
- **GitHub Release:** [v0.25.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.25.0)

### Patch Notes
- Asynchronous Tokio-ENet core (samp-enet): the 2 ms polling loop is gone; added an event-driven, cancel-safe HostCore, a 5-tier QoS TX scheduler, a BinaryHeap timer wheel, generational PeerId, monotonic Reputation/Cookies and a lock-free local block cache.
- Asynchronous server network layer (samp-server): a single-threaded current_thread Tokio network runtime, an event-driven ENet/SMP2 actor, lightweight async TCP tasks instead of 2 OS threads per connection, a lock-free QuerySnapshot, a 64 MiB LRU off-world 0.3DL artwork reader with ranged reads, and a clean shutdown (run_until).
- Single-threaded client actor (samp-client / 32-bit sampplus.dll): 4 network threads merged into one 512 KiB async Tokio actor; a tombstone-free two-lane ClientInbox (2.5 ms / 1.5 ms frame budget), protection against false kicks on offline Alt+Tab, a streaming .part + incremental SHA-256 0.3DL cache on its own thread, and a /q and CGame::Shutdown exit capped at 300 ms.
- Protocol v27 (SAMP 0.3DL-R2): 4-channel ENet QoS (Control/Sync/Combat/Bulk Artwork), binary 0x0B ArtworkChunk (~4x smaller, 8192 B chunks / 32 KiB window) and lossless 0x0C PlayerMarkers, TCP ServerClose (C-47 kick/disconnect parity), a paged Welcome + PlayerRosterChunk for 100+ players and a periodic batched PlayerStatsBatch.
- Stability fixes: resolved C-34, C-35, C-44, C-47 and C-56 (dialog response order); fixed the CI protocol version parser.

### SHA-256 Checksums
```text
7f6b7ce6519fbc00dbc89e8378f4b25dbf19dd8cf33c83d1565fcbf4fa62ad86  SA-MP-Plus-Setup.exe
10899b7bd740c2c62138337b38a69608f2665c2f3c9b40573db387bb12b07cf2  samp-launcher.exe
b48b7a4d54cfca6cb452068ddb224a4164faf7bed7531ca6a86e001459f32c7e  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
fecb0c3e24c01a6c379af6030283cca2308396d51e2713e011a61e25099c46b1  samp-server-windows-x64.exe
fa2bcda5ef460e2d5bfee11629987bb60b8706f15397612baafa76c692647565  samp-server-linux-x64
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.24.1 — 2026-12-16 05:29 UTC+3

- **Date:** 2026-12-16 05:29 UTC+3
- **Protocol:** `v26` (`SAMP 0.3DL-R2`)
- **Source commit:** `19031d1`
- **GitHub Release:** [v0.24.1](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.24.1)

### Patch Notes
- Remote player walking and vehicle driving fix (CRITICAL C-51): gta/interp.rs moved to an MTA-style error-correcting sync model; each packet only measures the position error and applies it smoothly over one packet interval (50-150 ms). GTA's walk/run animations and ground contact stay intact, and other players' vehicles move without jitter or physics fights.
- On-foot ped height and smooth vehicle heading: the height of a remote ped walking on the ground is left to GTA collision (no sinking into the ground); the vehicle heading eases towards the packet and snaps on large errors (~60°+) or at teleport limits (on foot 2.5 m / 1 m, vehicle 8 m / 0.5 m, air/boat 5 m).
- Display delay removed: keys, heading and position are synced from a single packet (protocol v26 unchanged).

### SHA-256 Checksums
```text
a0c68104b0a1bbf85f416b87cbaa66d5c958600efe6077b9c9920d0554583f26  SA-MP-Plus-Setup.exe
26033ae1d34d5fdfdef39b7f66ced3fbf668ce3662a07a5bbc5777a2dda7a610  samp-launcher.exe
04187b2536bc72d7e2c94f9465349f2af59833e88798d67ace857547f8f94ba4  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
de264674f4177e409dbd2ef09eef560cdc98964422689cc38777f41e70d913ec  dxvk.conf
3824de144bd7e943342f23172644fa54d686bc098c8ff0b0bc3741cc8ddc3456  samp-server-windows-x64.exe
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.24.1 — 2026-12-16 05:23 UTC+3

- **Date:** 2026-12-16 05:23 UTC+3
- **Protocol:** `v16` (`SAMP 0.3DL-R2`)
- **Source commit:** `19031d1`
- **GitHub Release:** [v0.24.1](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.24.1)

### Patch Notes
- Version 0.24.1 (`19031d1`)
- Remote player walking and vehicle driving fixed: error-correcting sync (`508e12b`)
- Version 0.24.0 (`44db1a1`)
- Documented the sync model: SYNC_MODEL.md and CRITICAL C-57 to C-60 (`514d50a`)
- Script animations play for everyone: ApplyAnimation and ClearAnimations (`9391f09`)

### SHA-256 Checksums
```text
d76d16533517589047d2c9e015a7a239b5598213117304b9e52132a1bc86683e  SA-MP-Plus-Setup.exe
9da00956779e5ea1a0dfb3fd18ae1787d4350b0583974e47021ba4bcd5332871  samp-launcher.exe
528ccb9f73d09db8c2517f9a8b7b7b6baf5597265323b0cac1cc38949eec9204  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
95c8593e62a14d25c603e25105b1b08c3573f14699453150ad61876f5791e3bb  samp-server-windows-x64.exe
c8025711ffd0411696144359a0beef680412a1100ffccc4eb6c86c9eb90b6b89  samp-server-linux-x64
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.24.0 — 2026-12-16 02:14 UTC+3

- **Date:** 2026-12-16 02:14 UTC+3
- **Protocol:** `v26` (`SAMP 0.3DL-R2`)
- **Source commit:** `44db1a1`
- **GitHub Release:** [v0.24.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.24.0)

### Patch Notes
- Protocol 26: MTA-style sync. Hit reactions (falling, flinching) match on every screen.
- Bullet sync and OnPlayerWeaponShot; weapon draw sync.
- The server decides the driver seat, with Car Jacked; passenger drive-by; ApplyAnimation for everyone.
- This version cannot join older protocol 25 servers; they need updating.

### SHA-256 Checksums
```text
57dd90199db2df93d5168ee59dfd7cd1e82f9db15100a3d576eeb06c75373c3c  SA-MP-Plus-Setup.exe
942ba205d6e0a0980fc3b4f4c19f2e43dcd1c4a89830e3a1665fe8acab993b76  samp-launcher.exe
3d4f5ae5d2f68d8976e3ce2e0d61b468a2fe1cad445e3f559655163f7de16d70  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
d88028512fbf82ce4e002818346d0c990a4100229bed34cc6bbf491c3225de90  dxvk.conf
ae4e4736a984fa95b3981a8b5522e860579251f5b933e90742c7ee2d43fdaa60  samp-server-windows-x64.exe
0646145d941effaffc27ab778912c8b4123f02f659b3f58db95b855811fd8097  server.cfg.example
```

---

## v0.23.3 — 2026-12-16 03:24 UTC+3

- **Date:** 2026-12-16 03:24 UTC+3
- **Protocol:** `v25` (`SAMP 0.3DL-R2`)
- **Source commit:** `8f7995f`
- **GitHub Release:** [v0.23.3](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.23.3)

### Patch Notes
- WorldGuard (interior safety net): against the grey void and falling through the map after interior changes, it compares GTA's area (CGame::currArea) with the ped's area (+0x2F) every 250 ms and reloads the ped area and the scene after a 1 s mismatch; a ped that falls with no collision within 300 m below it (vehicles and parachutes excluded) gets the scene refreshed after 1 s and is put back at the last safe position after 3 s.
- TogglePlayerHudElement (server-side HUD hiding): new Pawn native TogglePlayerHudElement(playerid, HUD_ELEMENT:element, bool:toggle) (HUD_ELEMENT_RADAR, HUD_ELEMENT_MAP, HUD_ELEMENT_STATS, HUD_ELEMENT_ALL) with ScriptRpc::SetHudHidden support; servers can turn the player's radar, the ESC map page and the HUD stats on and off independently.

### SHA-256 Checksums
```text
d9dcb5a6ea5d2e3db1f3e730eef94bdd6dd2ef3ffe306c2d705d721e4672b542  SA-MP-Plus-Setup.exe
a7b3384eefd07a8fef38b76530d6c9be9d26478570298864bb69b99a049273bc  samp-launcher.exe
4bdcadf055683eff545d63de82ba793f31534633fcfba4b9b06033ff46e325ef  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
de264674f4177e409dbd2ef09eef560cdc98964422689cc38777f41e70d913ec  dxvk.conf
2909b5d3dc29c017e7249be663db72f6dd0afe89fb7f3dbff6f449187d56608e  samp-server-windows-x64.exe
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.23.2 — 2026-12-16 02:05 UTC+3

- **Date:** 2026-12-16 02:05 UTC+3
- **Protocol:** `v25` (`SAMP 0.3DL-R2`)
- **Source commit:** `e957975`
- **GitHub Release:** [v0.23.2](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.23.2)

### Patch Notes
- The in-game F2 HUD/screen editor uses the classic GTA:SA / SA-MP TextDraw style (translucent black UseBox background, thin grey frames, GTA sand-gold accents and shadowed text; the on-screen HUD boxes and the ESC shortcut button follow the same plain design).
- The F2 panel is wider (560 px) and every slider row is split into 3 columns that never overlap (Label | [-] [plain slider bar] [+] | separate value box); text no longer runs over the slider and its knob.
- The F2 HUD Layout tab gained a live position/size info strip, section headings, 6 quick position presets (Auto, Top-L, Top-R, Center, Bot-L, Bot-R), a step selector (Step: Normal 5% / Fine 1%) and a box visibility switch (Boxes: All / Selected).
- Fixed the right-aligned bar maths (109/176) of GTA:SA CHud::DrawHealthBar (0x00589270): the health bar selection frame and the red health bar now match exactly at the default and at moved or scaled positions; labels of items at the top edge of the screen now sit inside the top left of their own box.

### SHA-256 Checksums
```text
15232ae2d33034938c3940b06412473aee22e524b14b58e0d06144971395f7d0  SA-MP-Plus-Setup.exe
d02a5f6681b2d638bf17400f1d215c58ca598b7a096b962085294d6739c406f8  samp-launcher.exe
e603346924e4a09734044e4687b07f841761fb4d1a8d415a43f9403164235d20  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
de264674f4177e409dbd2ef09eef560cdc98964422689cc38777f41e70d913ec  dxvk.conf
67233e233d3c7387dbaaf6ec5b857343fccbbf02fe4715ef5b3d31062f18a093  samp-server-windows-x64.exe
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.23.1 — 2026-12-16 01:08 UTC+3

- **Date:** 2026-12-16 01:08 UTC+3
- **Protocol:** `v25` (`SAMP 0.3DL-R2`)
- **Source commit:** `d6596eb`
- **GitHub Release:** [v0.23.1](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.23.1)

### Patch Notes
- In-game F2 interactive HUD editor: all 11 HUD items (radar, health bar, armour bar, breath bar, weapon icon, ammo count, money, clock, wanted stars, chat window, kill list) can be clicked and dragged on screen and resized from 8 corner and edge handles.
- Detailed item inspector (F2 HUD Layout tab): a movable F2 panel that docks left or right; for the selected item: visibility, position X/Y, size (scale), width (X), length/height (Y), magnetic grid and edge snapping, ghost preview boxes and Reset item / Reset all controls.
- Automatic AFK protection and ESC shortcut: while the F2 editor is open the server is told the player is AFK/paused (damage protection on, the live HUD stays on screen); the SA-MP+ HUD Editor [F2] shortcut in GTA's ESC pause menu closes the menu and opens the HUD editor in one click.
- Verified GTA SA 1.0 US HUD hooks: 16 radar X/Y pointer redirects plus per-item hooks on CRadar::DrawBlips and CHud::DrawPlayerInfo/DrawWanted keep the map, frame, north icon and every radar blip aligned at any position and size.
- Launcher HUD editor (samp-launcher.exe): a separate HUD Editor window, opened from the Settings window and the Tools menu, with a 16:9 interactive preview canvas and the item inspector; fully two-way sync with the in-game F2 editor through sa-mp.cfg.

### SHA-256 Checksums
```text
3aab619e75b618c16367a675ef8c0f60af6f9f76296c01ad36d387363bcb51b9  SA-MP-Plus-Setup.exe
757745c17b9e49d07657e5d997dfa85a5751d6af41a026e03b5219d945e8c80c  samp-launcher.exe
96f25118e5b4ae6e365f2f8f000a9fa7e8e8f60f0600b4dfe141527176c555c5  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
de264674f4177e409dbd2ef09eef560cdc98964422689cc38777f41e70d913ec  dxvk.conf
4e9caa52cf9da955b729a8638327a215614e8666fee7955a39bceb275a3e4ceb  samp-server-windows-x64.exe
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.23.0 — 2026-12-15 23:28 UTC+3

- **Date:** 2026-12-15 23:28 UTC+3
- **Protocol:** `v25` (`SAMP 0.3DL-R2`)
- **Source commit:** `e84b782`
- **GitHub Release:** [v0.23.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.23.0)

### Patch Notes
- Client (sampplus.dll, protocol v25): remote player and vehicle movement is smoothed with interpolation between packets; added per-frame smoothing of the vehicle heading.
- Radar and interface: player and vehicle blips follow original SA-MP behaviour (SetPlayerColor, SetPlayerMarkerForPlayer, ShowPlayerMarkers, distant players show on the radar); dialogs use the original DXUT sizes and sampgui.png elements; class selection has the original sounds and camera transition; /hud defaults match single-player GTA.
- Gameplay and stability: fixed the delay and stale picture after returning from AFK, AFK players take no damage; weapon damage uses the original SA-MP values regardless of body part; vehicles with the engine off take no damage and the SetVehicleParamsEx engine state is applied; fuel tank explosions are off; fixed crashes from remote ped removal, an invisible remote driver and broken ground in the death camera (C-40, C-41, C-42), plus disconnect/reconnect and chat spam; the Windows key minimizes only on a single press.
- Launcher (samp-launcher.exe): reliability fixes for shutdown/splash memory safety (UAF), modal dialog re-entry, focus and caret handling, server list filter/sort/refresh state sync and the atomic rollback updater.
- Setup (SA-MP-Plus-Setup.exe): new setup program (samp-installer, C-46); clean install into and uninstall from a verified GTA San Andreas 1.0 US folder.
- Server and network (samp-server, samp-enet): NPC bots (ConnectNPC, a_npc natives, .rec playback and recording, line-of-sight checks, NPC_AimAtNearestPlayer, C-45), Network Guard (stateless cookies, messageslimit, IP reputation, BlockIpAddress, attack mode, C-44), OnPlayerInteriorChange and ENet stability fixes (N-02, N-04).

### SHA-256 Checksums
```text
d93d85776e191750f88975248750ca661f3c853287bf0b89763d85ff52516c8d  SA-MP-Plus-Setup.exe
b314aca88bceddb66841a674f781df883156d889a69bebeecf6e3a345bdf47f8  samp-launcher.exe
6460810ff08b1391e3b4ce55ca2a442276547d6a9616bebc442b570001a9cefb  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
de264674f4177e409dbd2ef09eef560cdc98964422689cc38777f41e70d913ec  dxvk.conf
4e41b9150d6f28355c18e3c4eb1d2080d483ed0e6b4522a6c81a27d30e99c108  samp-server-windows-x64.exe
4902fa7ceea40792c4c126a16a16b7e414866b67836faaa3bdd87f1f916c80df  server.cfg.example
```

---

## v0.22.2 — 2026-12-15 02:00 UTC+3

- **Date:** 2026-12-15 02:00 UTC+3
- **Protocol:** `v21` (`SAMP 0.3DL-R2`)
- **Source commit:** `27da700`
- **GitHub Release:** [v0.22.2](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.22.2)

### Patch Notes
- Fixed jerky left/right aim-strafing with a gun at high FPS: (1) removed the AIM_STRAFE_ACCEL_BITS inverse-dt redirect at CTaskSimpleUseGun::ControlGunMove (0x0061E0CC), which cancelled CTimer::ms_fTimeStep and made strafing jump 6x-8x at 180-240+ FPS; GTA's own time-independent dt * 0.07f (3.5 units/s) smoothness is kept; (2) instead of an unconditional NOP at 0x0061E5E4, a conditional wrapper hook sits on the single CTaskSimpleUseGun::SetMoveAnim call site (0x0062A590 -> 0x0061E3F0): at high FPS m_MoveCmd is kept during active aim movement, and it resets cleanly, without a stale direction, when crouching, firing with !bMoveFire, releasing aim, or with F2 High-FPS Engine Fixes off.

### SHA-256 Checksums
```text
409a902e41c57c1657e6367d2b584bafdf6199359858959642d7275cf46b8256  setup.exe
fa3992af7cf592b45432232ba6155a211661c63767e7f69ed96d462bad20a711  samp-launcher.exe
31d934af185fa0313d2ac6ffd03caa42897e621f5584fc5ba881dad2969b2e95  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
de264674f4177e409dbd2ef09eef560cdc98964422689cc38777f41e70d913ec  dxvk.conf
58761ad47f8237d410f4b23b833350085b7a6fbe2342fbca0fd9a1dfe3482acf  sampplus-main.scm
73d6ced76ee530750e24913538cd98d8b979d50fc3c28eb4091f7e415f808827  sampplus-script.img
bc83bae3f70f82108f13f72eca8d92e28a3d077760f3bf809324cc307c17009a  sampplus-stream.ini
9a271f2a916b0b6ee6cecb2426f0b3206ef074578be55d9bc94f6f3fe3ab86aa  sampplus-tracks-empty.dat
0969f9a3cc4a40f34291eb99c8b4a54139e3adfd856b29e865754bcb6bc0d0ca  sampgui.png
894b8e4cc73e39151ff07040b15e3966e2c30d5dc63808ff17d8703b024fb5e7  mouse.png
3cc4864320b2fb4791f129e4ef23705c963a72726059fdf8b1344531c8c13ff8  samp-server-windows-x64.exe
4ffac70614d18f8e71403a5562d30252819f0844a87c5a72be5fc74d63d4e88e  server.cfg.example
```

---

## v0.22.1 — 2026-12-15 01:36 UTC+3

- **Date:** 2026-12-15 01:36 UTC+3
- **Protocol:** `v21` (`SAMP 0.3DL-R2`)
- **Source commit:** `96fa97e`
- **GitHub Release:** [v0.22.1](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.22.1)

### Patch Notes
- Spawn crash (0x0046FF3E), invisible CJ (skin 0) and class selection position fixes: (1) in Wave 5A the patch that made CPopulation::AddPed (0x00612710) return NULL was replaced with higher-level shutdown patches on CPopulation::Update (0x00616650) and CPopulation::AddToPopulation (0x00614720), with PED_DENSITY/CAR_DENSITY set to 0.0; (2) the start point of the clean-room sampplus-main.scm (1301 B) moved to an open boulevard (1958.38, 1343.16, 15.37) and 070D BUILD_PLAYER_MODEL + 03DE/01EB were added; script_rpc now guarantees the first CClothes::RebuildPlayer for local skin 0; (3) the server's OnPlayerRequestClass SetPlayerPos teleport during class selection now applies at once through CStreaming::RequestCollision.

### SHA-256 Checksums
```text
db5743fc24f0e05eada93887afd37f8e0fa70f5e575a4584d99070d76ddc4c8b  setup.exe
672ff0458578b98b59e8b5bf2158c20d9d0b280ef593458dad24b021f5f7b0f9  samp-launcher.exe
97ed612c7deb34fefacc42be76ea149060243c95360916dcf1b1437fa72a1199  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
de264674f4177e409dbd2ef09eef560cdc98964422689cc38777f41e70d913ec  dxvk.conf
58761ad47f8237d410f4b23b833350085b7a6fbe2342fbca0fd9a1dfe3482acf  sampplus-main.scm
73d6ced76ee530750e24913538cd98d8b979d50fc3c28eb4091f7e415f808827  sampplus-script.img
bc83bae3f70f82108f13f72eca8d92e28a3d077760f3bf809324cc307c17009a  sampplus-stream.ini
9a271f2a916b0b6ee6cecb2426f0b3206ef074578be55d9bc94f6f3fe3ab86aa  sampplus-tracks-empty.dat
0969f9a3cc4a40f34291eb99c8b4a54139e3adfd856b29e865754bcb6bc0d0ca  sampgui.png
894b8e4cc73e39151ff07040b15e3966e2c30d5dc63808ff17d8703b024fb5e7  mouse.png
3cc4864320b2fb4791f129e4ef23705c963a72726059fdf8b1344531c8c13ff8  samp-server-windows-x64.exe
4ffac70614d18f8e71403a5562d30252819f0844a87c5a72be5fc74d63d4e88e  server.cfg.example
```

---

## v0.22.0 — 2026-12-15 01:05 UTC+3

- **Date:** 2026-12-15 01:05 UTC+3
- **Protocol:** `v21` (`SAMP 0.3DL-R2`)
- **Source commit:** `da88319`
- **GitHub Release:** [v0.22.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.22.0)

### Patch Notes
- Fully standalone SA-MP+ install: a complete, crash-free install with setup.exe alone on a clean GTA: San Andreas 1.0 US, without classic SA-MP installed.
- Non-destructive CRT file handling (the rest of this note was cut off when the release was first published).

### SHA-256 Checksums
```text
2c11dc3f45398c3874bc35b37e3d45349b57579659e990559f11b85b49a475df  setup.exe
5ec23f31a3c1ddc353a73cf9ae1987d1484cba70f0e9e7fbf8c6d29ca3e0a331  samp-launcher.exe
e7a1f0d238a75eea7db66da033f74c1249b346ab621d24d6be72cc9e1b104ba8  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
de264674f4177e409dbd2ef09eef560cdc98964422689cc38777f41e70d913ec  dxvk.conf
6c94066b255c2cae8eaf4d2901c83e78677d58b1d651ca7a84b6989a07d05224  sampplus-main.scm
73d6ced76ee530750e24913538cd98d8b979d50fc3c28eb4091f7e415f808827  sampplus-script.img
bc83bae3f70f82108f13f72eca8d92e28a3d077760f3bf809324cc307c17009a  sampplus-stream.ini
9a271f2a916b0b6ee6cecb2426f0b3206ef074578be55d9bc94f6f3fe3ab86aa  sampplus-tracks-empty.dat
0969f9a3cc4a40f34291eb99c8b4a54139e3adfd856b29e865754bcb6bc0d0ca  sampgui.png
894b8e4cc73e39151ff07040b15e3966e2c30d5dc63808ff17d8703b024fb5e7  mouse.png
3cc4864320b2fb4791f129e4ef23705c963a72726059fdf8b1344531c8c13ff8  samp-server-windows-x64.exe
4ffac70614d18f8e71403a5562d30252819f0844a87c5a72be5fc74d63d4e88e  server.cfg.example
```

---

## v0.21.1 — 2026-12-15 00:02 UTC+3

- **Date:** 2026-12-15 00:02 UTC+3
- **Protocol:** `v21` (`SAMP 0.3DL-R2`)
- **Source commit:** `78bd61b`
- **GitHub Release:** [v0.21.1](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.21.1)

### Patch Notes
- **Added a full setup wizard (setup.exe):** a single-file installer in pure Rust and Win32 with a dark interface (TR/EN) that needs no external packer.
  - Installs the embedded, zlib-compressed samp-launcher.exe, sampplus.dll, vorbisFile.dll and dxvk.conf into the GTA: San Andreas 1.0 US folder after checking each SHA-256.
  - Detects the GTA 1.0 US install by itself, keeps a safe vorbisOriginal.dll backup and updates launcher.json while keeping your favourites.
  - Creates Desktop and Start Menu shortcuts with native Win32 COM and an Add/Remove Programs entry (SA-MP-Plus-Uninstall.exe); uninstalling puts the original vorbisFile.dll back from vorbisOriginal.dll.
- GitHub Actions (release.yml and ci.yml) build setup.exe at the end of every build, check it with --self-test and publish it to Col-Vargas/SA-MP-Plus-Releases.

### SHA-256 Checksums
```text
5a7ebeb009910768df558c633ba80905a78aa9a35695892f12283e29b3359b3d  setup.exe
75ad7cca1eca40ead2ab21bbb45466b0128ddb3ded0c266d7e5f3a1a27269594  samp-launcher.exe
a656ce46241c1bcdb910809981f5d03aa41dcc0ae3001d6dca88fa7ec116db7f  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
de264674f4177e409dbd2ef09eef560cdc98964422689cc38777f41e70d913ec  dxvk.conf
3cc4864320b2fb4791f129e4ef23705c963a72726059fdf8b1344531c8c13ff8  samp-server-windows-x64.exe
4ffac70614d18f8e71403a5562d30252819f0844a87c5a72be5fc74d63d4e88e  server.cfg.example
```

---

## v0.21.0 — 2026-12-14 23:37 UTC+3

- **Date:** 2026-12-14 23:37 UTC+3
- **Protocol:** `v21` (`SAMP 0.3DL-R2`)
- **Source commit:** `950718a`
- **GitHub Release:** [v0.21.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.21.0)

### Patch Notes
- The public release repository (Col-Vargas/SA-MP-Plus-Releases) and an auto-update pipeline verified with SHA256SUMS.txt are live.
- Launcher auto-updater fixes: clear HTTP 404 reporting, version injection (SAMP_RELEASE_VERSION), protection against downgrading a newer local build and against empty plan loops, automatic vorbisOriginal.dll backup and vorbisFile.dll install on a clean GTA install, stage_overlay anti-clobber protection, and automatic sync when the GTA folder is chosen.
- In-game (sampplus.dll) background update watcher and a translucent update pop-up with a breathing (!) mark that never touches the player's controls or screen.
- Protocol v21 (SAMP 0.3DL-R2): includes fixes for chat history, frozen actor AI, single-press Win minimize, respawn camera lock, near-clip, sound and the fixed SA-MP dialog size.

### SHA-256 Checksums
```text
1dae1b0d2d9a33105e53989407f3b80fad402bd20385edd544c2fbae33d6f86b  samp-launcher.exe
7490dab6caa19a0040dfb26b3448856981a029efb7ce0dc3e36c666574addaa9  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
de264674f4177e409dbd2ef09eef560cdc98964422689cc38777f41e70d913ec  dxvk.conf
3cc4864320b2fb4791f129e4ef23705c963a72726059fdf8b1344531c8c13ff8  samp-server-windows-x64.exe
4ffac70614d18f8e71403a5562d30252819f0844a87c5a72be5fc74d63d4e88e  server.cfg.example
```

---
