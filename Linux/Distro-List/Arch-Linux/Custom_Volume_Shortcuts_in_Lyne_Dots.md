# Custom Volume Shortcuts in Lyne Dots

## Arch Linux · Hyprland · WirePlumber

On a desktop PC, there might not be dedicated multimedia keys for controlling system volume. Instead, we can assign ordinary keyboard shortcuts to increase, decrease, and mute the system volume.

### 1. Add the shortcuts through Lyne Settings

Open:

`Super + I` → **Hyprland** → **Keybinds**

1. Click `Add Shortcut`.
2. Give it a name.
3. Enter the command.
4. Assign a keyboard shortcut.
5. Save it.

For this setup, I used:

| Name        | Command                                      | Shortcut  |
| ----------- | -------------------------------------------- | --------- |
| Volume Up   | `wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%+`  | `Alt + J` |
| Volume Down | `wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-`  | `Alt + K` |
| Mute Sound  | `wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle` | `Alt + M` |

### 2. Enable continuous volume adjustment

The shortcuts work, but there's one small limitation: holding `Alt + J` or `Alt + K` doesn't continuously change the volume by default.

To fix this, open the following file in a text editor:

`~/.config/hypr/local/settings.lua`

You can use Vim, VS Code, or any editor you prefer.

At the bottom of the file, look for the custom shortcuts you just added.

Initially, they should look something like this:

```lua
-- Custom shortcuts
hl.bind("ALT + J", hl.dsp.exec_cmd("wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%+"),  { description = "Volume Up" })
hl.bind("ALT + K", hl.dsp.exec_cmd("wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-"),  { description = "Volume Down" })
hl.bind("ALT + M", hl.dsp.exec_cmd("wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle"), { description = "Mute Sound" })
```

Add `repeating = true` to the options of the volume shortcuts:

```lua
-- Custom shortcuts
hl.bind("ALT + J", hl.dsp.exec_cmd("wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%+"),   { repeating = true, description = "Volume Up" })
hl.bind("ALT + K", hl.dsp.exec_cmd("wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-"),   { repeating = true, description = "Volume Down" })
hl.bind("ALT + M", hl.dsp.exec_cmd("wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle"),  { description = "Mute Sound" })
```

Save the file and reload the Hyprland configuration if the changes aren't applied automatically.

Now, holding `Alt + J` or `Alt + K` continuously adjusts the volume. `Alt + M` toggles mute.

### 3. Enable the volume OSD

The shortcuts now work, but there's another small detail: the volume indicator doesn't automatically appear on the screen.

Lyne has a built-in OSD (On-Screen Display) that can show volume and brightness changes.

To enable it:

1. Open Lyne Settings using `Super + I`.
2. Navigate to **Shell → OSD**.
3. Find the **Behavior** section.
4. Look for the `Show on` setting.
5. Change it from `Shortcuts` to `Any change`.

There are two available options:

- **Shortcuts:** Show the OSD for recognized volume or brightness shortcuts.
- **Any change:** Show the OSD whenever volume or brightness changes, including changes made by applications and headset buttons.

Since our custom shortcuts use `wpctl`, selecting `Any change` allows Lyne to detect and display their volume changes too.

Now try `Alt + J`, `Alt + K`, and `Alt + M`.

The volume OSD should appear whenever the audio level or mute state changes.

### 4. Why modify `settings.lua`?

The Lyne Settings GUI lets us create ordinary shortcuts, but it doesn't expose every available Hyprland binding option.

The `repeating` flag tells Hyprland to execute the command repeatedly while the shortcut is held.

### 5. Where to keep custom configurations?

Lyne separates its repository-managed configuration from local customizations.

- `conf/` contains the main configuration and defaults maintained by Lyne.
- `local/` is intended for personal and machine-specific settings.

Keep personal modifications inside:

`~/.config/hypr/local/`

This helps preserve customizations when updating Lyne Dots.
