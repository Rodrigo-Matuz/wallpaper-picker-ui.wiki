Here you will find some scripts to use with the app, you can use them as they are, use as reference or make your own, you can also post your scripts here. Do make sure to report in case you find any problems with them!

## Script 1
- Automatically detects all connected monitors.
- Gracefully replaces existing `mpvpaper` instances per monitor.
- Saves the last wallpaper used per monitor.
- Cycles through monitors on each run:
  - First run → monitor 1
  - Second run → monitor 2
  - And so on.
- Generates a restore.sh script that:
  - Reapplies all saved wallpapers

<details>
  <summary>Click to show script</summary>

```bash

#!/bin/sh

# ========= Config =========

# Base directory (user-independent)
BASE_DIR="${XDG_STATE_HOME:-$HOME/.local/state}/mpvpaper-wallpapers"
MONITOR_FILE="$BASE_DIR/.monitor"
LAST_WALLPAPER_FILE="$BASE_DIR/.last_wallpaper"

# Detect monitors automatically (Wayland / Hyprland / wlroots)
MONITORS=$(hyprctl monitors -j 2>/dev/null | jq -r '.[].name')

# Fallback if detection fails
[ -z "$MONITORS" ] && MONITORS="DP-1 DP-2"

# ========= Checks =========

if [ -z "$1" ]; then
  echo "Usage: $0 <wallpaper-file>"
  exit 1
fi

WALLPAPER_PATH="$1"

if [ ! -f "$WALLPAPER_PATH" ]; then
  echo "File not found: $WALLPAPER_PATH"
  exit 1
fi

mkdir -p "$BASE_DIR"

# ========= Monitor cycling =========

LAST_MONITOR=""
[ -f "$MONITOR_FILE" ] && LAST_MONITOR=$(cat "$MONITOR_FILE")

NEXT_MONITOR=""
for M in $MONITORS; do
  if [ "$M" != "$LAST_MONITOR" ]; then
    NEXT_MONITOR="$M"
    break
  fi
done

# If all monitors were iterated, restart from first
[ -z "$NEXT_MONITOR" ] && NEXT_MONITOR=$(echo "$MONITORS" | awk '{print $1}')

echo "$NEXT_MONITOR" > "$MONITOR_FILE"
echo "$WALLPAPER_PATH" > "$LAST_WALLPAPER_FILE-$NEXT_MONITOR"

# ========= Background restore script =========

RESTORE_SCRIPT="$BASE_DIR/restore.sh"

cat << 'EOF' > "$RESTORE_SCRIPT"
#!/bin/sh

BASE_DIR="${XDG_STATE_HOME:-$HOME/.local/state}/mpvpaper-wallpapers"

pkill mpvpaper 2>/dev/null

for FILE in "$BASE_DIR"/.last_wallpaper-*; do
  [ -f "$FILE" ] || continue

  MONITOR="$(basename "$FILE" | sed 's/^\.last_wallpaper-//')"
  WALLPAPER="$(cat "$FILE")"

  mpvpaper -o "loop no-audio --title=mpvpaper-$MONITOR" \
    "$MONITOR" "$WALLPAPER" &
done
EOF

chmod +x "$RESTORE_SCRIPT"

# ========= Apply wallpaper =========

pkill -f "mpvpaper-$NEXT_MONITOR" 2>/dev/null
mpvpaper -o "loop no-audio" "$NEXT_MONITOR" "$WALLPAPER_PATH" --title "mpvpaper-$NEXT_MONITOR" &

echo "Wallpaper set on $NEXT_MONITOR"
echo "Restore script: $RESTORE_SCRIPT"
```
</details>

---

## Script 2
- Kills all running mpvpaper instances
- Applies the same wallpaper to all detected monitors at once
- Keeps the restore system compatible with the previous script
- Auto-detects monitors
- Stores one wallpaper per monitor for restore on login

<details>
  <summary>Click to show script</summary>

```bash
#!/bin/sh

# ========= Config =========

BASE_DIR="${XDG_STATE_HOME:-$HOME/.local/state}/mpvpaper-wallpapers"
LAST_WALLPAPER_FILE="$BASE_DIR/.last_wallpaper"

# Detect monitors (Hyprland / wlroots)
MONITORS=$(hyprctl monitors -j 2>/dev/null | jq -r '.[].name')

# Fallback if detection fails
[ -z "$MONITORS" ] && MONITORS="DP-1 DP-2"

# ========= Checks =========

if [ -z "$1" ]; then
  echo "Usage: $0 <wallpaper-file>"
  exit 1
fi

WALLPAPER_PATH="$1"

if [ ! -f "$WALLPAPER_PATH" ]; then
  echo "File not found: $WALLPAPER_PATH"
  exit 1
fi

mkdir -p "$BASE_DIR"

# ========= Kill all mpvpaper =========

pkill mpvpaper 2>/dev/null

# ========= Apply wallpaper to all monitors =========

for MONITOR in $MONITORS; do
  echo "$WALLPAPER_PATH" > "$LAST_WALLPAPER_FILE-$MONITOR"

  mpvpaper -o "loop no-audio" "$MONITOR" "$WALLPAPER_PATH" \
    --title "mpvpaper-$MONITOR" &
done

# ========= Restore script =========

RESTORE_SCRIPT="$BASE_DIR/restore.sh"

cat << 'EOF' > "$RESTORE_SCRIPT"
#!/bin/sh

BASE_DIR="${XDG_STATE_HOME:-$HOME/.local/state}/mpvpaper-wallpapers"

pkill mpvpaper 2>/dev/null

for FILE in "$BASE_DIR"/.last_wallpaper-*; do
  [ -f "$FILE" ] || continue

  MONITOR="$(basename "$FILE" | sed 's/^\.last_wallpaper-//')"
  WALLPAPER="$(cat "$FILE")"

  mpvpaper -o "loop no-audio --title=mpvpaper-$MONITOR" \
    "$MONITOR" "$WALLPAPER" &
done
EOF

chmod +x "$RESTORE_SCRIPT"

echo "Wallpaper applied to all monitors"
echo "Restore script updated: $RESTORE_SCRIPT"
```

</details>