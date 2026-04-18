# Fix Scroll Lock LED on Wayland (Hyprland)

> A fix for keyboards that use the **Scroll Lock key to toggle backlight/LED**, which does not work by default on Wayland compositors like Hyprland.

## The Problem

If you have an external USB keyboard whose backlight is toggled by the Scroll Lock key, you will notice:

- Pressing Scroll Lock turns the LED on for a split second, then it immediately turns off
- Writing directly to `/sys/class/leds/input*::scrolllock/brightness` blinks the LED but any subsequent keypress resets it

This happens on **all wlroots-based Wayland compositors** (Hyprland, Sway, etc.) by default.

## Root Cause

On Wayland, LED states are managed entirely by **XKB (X Keyboard Extension)**. Every time any key is pressed, the compositor re-syncs all LED states from XKB's internal modifier tracking:

-  **CapsLock** works → mapped to the `Lock` XKB modifier
-  **NumLock** works → mapped to the `Mod2` XKB modifier
-  **Scroll Lock** does NOT work → **not mapped to any XKB modifier by default on Wayland**

So on every keypress, Hyprland queries XKB, sees ScrollLock modifier = OFF, and resets the LED back to off — overriding anything you wrote to `/sys/class/leds/`.

Workarounds like writing to `/sys/class/leds/` directly, inotify watchdogs, or Python evdev scripts all fail for this exact reason.

## The Fix

Map Scroll Lock to the `Mod3` XKB modifier via a custom XKB option. Once XKB properly tracks its state, Hyprland will sync the LED correctly and it will stay on.

### Step 1 — Create the XKB symbols file

```bash
mkdir -p ~/.config/xkb/symbols
```

Create `~/.config/xkb/symbols/scroll` with the following content:

```
default partial modifier_keys
xkb_symbols "map_to_mod3" {
    modifier_map Mod3 { Scroll_Lock };
};
```

### Step 2 — Create the XKB rules file

```bash
mkdir -p ~/.config/xkb/rules
```

Create `~/.config/xkb/rules/evdev` with the following content:

```
! option = symbols
  scrollbacklight:toggle = +scroll(map_to_mod3)

! include %S/evdev
```

### Step 3 — Tell Hyprland to use this option

In your Hyprland config, find the `input {}` block (usually in `hyprland.conf` or `general.conf`) and add `kb_options`:

```
input {
    kb_layout = us
    kb_options = scrollbacklight:toggle
    # ... rest of your input config
}
```

If you already have other `kb_options` (e.g. `caps:swapescape`), add it with a comma:

```
kb_options = caps:swapescape,scrollbacklight:toggle
```

### Step 4 — Reload Hyprland

```bash
hyprctl reload
```

Press Scroll Lock — the LED should now **stay on** even when you press other keys. Press it again to toggle it off.

---

## Tested On

| Compositor | Keyboard | Result |
|---|---|---|
| Hyprland | External USB keyboard |  Working |

If this works for your setup, feel free to open a PR and add your configuration to the table above!

## Does this work on other Wayland compositors?

The XKB files (`~/.config/xkb/`) work for any Wayland compositor. Only Step 3 differs:

- **Sway** → add `xkb_options scrollbacklight:toggle` inside your `input` block in `sway/config`
- **GNOME** → use `gsettings set org.gnome.desktop.input-sources xkb-options "['scrollbacklight:toggle']"`

## References

- [Hyprland Issue #3375 — Support scroll lock indicator light](https://github.com/hyprwm/Hyprland/issues/3375)
- [Hyprland Issue #7344 — Backlight blinks but resets on keypress](https://github.com/hyprwm/Hyprland/issues/7344)
- [GitHub Gist by cathartyc — Fix keyboard with scroll-lock backlight toggle on Wayland](https://gist.github.com/cathartyc/31c93ccf0f34ded7a924781de2dd29d6)
- [scrolllock-wlroots-workaround by bigrand](https://github.com/bigrand/scrolllock-wlroots-workaround)

## License

MIT