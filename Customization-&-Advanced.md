# Customization & Advanced

Edit `roguebattery.sh` with nano/vi:

Near the top, change these:

```bash
CHECK_INTERVAL=180       # Change to 60 for faster checks
LOW_THRESHOLD=25
CRITICAL_THRESHOLD=15
HIGH_TEMP=42
CRITICAL_TEMP=46
```

* Want darker colors? Change color codes (G, Y, C, etc.).
* Add your own emojis or messages in show_status() or alerts.
* Advanced: Add ASCII battery bar (future update planned).

