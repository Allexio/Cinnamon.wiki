This is a page where I explain some ways players on the server can customise their experience as they see fit.

# New Keybindings

Default vanilla keybindings remain unchanged (except for shader reloading), however multiple mods add some extra keybindings that are worth knowing:
- `Y` reloads **shaders**
- `M` brings up the **[map](https://github.com/Allexio/Cinnamon/wiki/Player-Config#map--minimap)**
- `K` brings up the **skills** menu
- `V` changes the **voice chat** range (from 8 to 64 and back)
- `N` brings up the **voice chat** configuration screen
- `B` places a **waypoint** (can be used from the map menu and outside of it)
- `R` perform a **combat roll**
- `J` brings up the menu to **hide** parts (or all) of your **armour**
- `C` shows you the **chunks** you are currently **loading** (via a chunk loader)
- `Z` allows you to **zoom**

# Default configurations and mod menu

This modpack comes with a significant amount of pre-configured client-side mod to make the experience of players as seamless as possible.
All client-side mods can of course be configured by players, either:
- manually by copying your own config files for the respective mods (especially useful when updating the modpack if you want to keep your settings)
or
- by using the in-game mod manager as shown below:

![image](https://github.com/Allexio/Cinnamon/assets/59694328/45ddebad-41a4-41b0-9c2a-c32604a5fb41)


Once you find the mod you want to configure you can click on its icon to configure it (the icon should show some settings sliders when you mouse over it if the mod is configurable)


![image](https://github.com/Allexio/Cinnamon/assets/59694328/dd0f3cac-2e5d-4183-a1db-aee9b9fde1fd)


# Voice Chat
This is a voice chat enabled server, using the [Plasmo Voice](https://modrinth.com/plugin/plasmo-voice) mod (alongside its compatibility patch for Sound Physics Remastered).

The default option is voice activation. This can be changed by pressing the `N` key and setting it up as you want.

By default there are two "ranges" of loudness for when you speak (think of it as screaming or whispering)
- 8 blocks (for whispering to someone without others hearing)
- 64 blocks (for talking to people comfortably on the server without having to stick to them like glue)

You can switch between these two ranges by pressing `V` at any time.

# Shaders & Performance

This modpack comes with many performance improvement mods.
Additionally, it comes included with shaders, which are enabled by default.

The settings on those shaders should be low enough that most low-medium end machines should have no problem getting 40 FPS at 1080p minimum.
If your machine could barely run Minecraft in the first place and/or you see your frames dipping, you are of course welcome to either:
- Lower the shader graphics settings (you can use the shader's setting presets for this if you don't want to tinker around too much)
- Disable shaders entirely (which should give you a significant performance boost)

# Dark UI
The default UI is in dark mode, if you prefer the old vanilla colours, feel free to disable the `dark-mode` resource pack.

# Bushy trees
The `Stay True` resource pack comes with bushy trees by default, but I am not a fan of them, so I have added a separate resource pack to disable them: `nobushy`, feel free to disable it if you want.

# Map & Minimap
This server uses Xaero's map & minimap combo.

For balancing and immersion purposes:
- The minimap is disabled by default
- Entities other than players are hidden

Players:
- Can access the full map by pressing `M`
- Can re-enable the minimap in their mod options
- Can re-enable entities in their mod options

You can place waypoints either in the world or on the map by pressing `B`

# Better F3

I wanted better F3 to allow for a condensed reading of the main F3 metrics so I disabled quite a few lines to keep it clean.

You are of course free to re-enable some (or all) of them.

