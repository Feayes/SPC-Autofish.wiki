# 🎣 AutoFish v1.1.0 - User Guide

🇮🇩 [Indonesia Version](How-To-Use-ID)

---

## 🎮 Recommended Mod (Optional but Strongly Recommended)

### 📦 Recast Mod
**Link:** [Recast Mod - Modrinth](https://modrinth.com/mod/recast)

This mod is **HIGHLY RECOMMENDED** for maximum effectiveness:

✅ Prevents fishing rod from auto-reeling due to server lag/TPS lag  
✅ Instant auto re-cast if rod reels in because of lag  
✅ Supports Fabric/Forge

> ⚠️ **WITHOUT THIS MOD:** Rod often reels in during lag → autofishing effectiveness decreases!  
> ✅ **WITH THIS MOD:** Rod instantly re-casts automatically → bot keeps running!

**Bot + Recast mod = 100% effectiveness for AFK fishing 🎣**

---

## 📋 How to Use

1. Launch Minecraft
2. Join server/world
3. Prepare fishing rod
4. Double-click: `AutoFish-v1.1.0.exe`
5. Press **SPACE** to pause/resume
6. Press **Q** to stop

---

## ⚙️ Settings (Edit `config.py`)

### Detection Settings
```python
THRESHOLD_L = 0.70          # L detection sensitivity
THRESHOLD_R = 0.72          # R detection sensitivity
CLICK_COOLDOWN = 0.23       # Delay between clicks (DON'T CHANGE!)
AUTO_RECAST = True          # Auto right-click every 60 seconds
RECAST_TIMEOUT = 40         # Re-cast timeout in seconds
SHOW_DEBUG = True           # Show visual window
VERBOSE = True              # Show detailed logs
```

---

## 📦 Auto Store Feature

### Configuration
```python
AUTO_STORE = True           # Auto save inventory to /pv
STORE_INTERVAL = 100        # Save every 100 minigames
PV_NUMBER = 1               # PlayerVault number
INVENTORY_START_SLOT =      # (X, Y) first inventory slot
SLOT_SPACING = 36           # Spacing between slots
TOTAL_SLOTS = 9             # Total slots to shift+click
```

### 💡 How AUTO_STORE Works

1. Every 100 completed minigames, bot pauses briefly
2. Types `/pv {PV_NUMBER}` to open PlayerVault
3. Automatically shift+clicks 9 inventory slots
4. Closes GUI and continues fishing

### 💡 Setup Inventory Slot Coordinates (Recommended)

1. Run **Mouse-Position.exe**
2. Hover over first inventory slot
3. Press **SPACE** to capture
4. Copy coordinates to `INVENTORY_START_SLOT`

---

## 🖥️ Setup Monitor Area

### Using Presets
Please use the **PRESETS** available in `config.py` according to your monitor resolution (1920x1080, 1366x768, etc.).

### Manual Calibration
If presets don't match:

1. Screenshot when minigame appears
2. Open in Paint
3. Hover mouse over top-left corner of minigame → note coordinates (X,Y)
4. Measure width and height
5. Update `MONITOR` in `config.py`

---

## ⚠️ Troubleshooting

### L or R not detected
**Fix:** Lower threshold (try `0.65`)

### Too many false detections
**Fix:** Increase threshold (try `0.75`)

### Clicks too fast/slow
**Fix:** **DON'T change `CLICK_COOLDOWN`!** It's already optimal at `0.23s`

### Minigame not detected at all
**Fix:**
- Check `MONITOR` area, ensure it covers the minigame
- Run bot with `SHOW_DEBUG = True`
- Watch for green/red boxes appearing on letters

### Auto re-cast is annoying
**Fix:** Set `AUTO_RECAST = False` in `config.py`

### Auto-store not working
**Fix:**
1. Check `AUTO_STORE = True` in `config.py`
2. Ensure you've completed at least `STORE_INTERVAL` minigames
3. Verify `INVENTORY_START_SLOT` coordinates are correct

### Auto-store clicks wrong location
**Fix:** Recalibrate `INVENTORY_START_SLOT` by:
1. Open inventory → hover over first slot
2. Note mouse coordinates
3. Or use **`Mouse-Position.exe`** to get real-time coordinates

---

## 📊 Reading Output

```
👈 # 10 L (100,50) score=0.85 | L=5 R=5 | delay=0.23s
│   │  │  └ Position   └ Score  └ Total  └ Delay
│   │  └ Letter type
│   └ Click number
└ Left/Right click icon
```

### Status Messages

**✅ Minigame completed - Pause 2 seconds to prevent double click**
- Normal - bot waits before next minigame

**⏰ No minigame for 40s - Auto re-cast!**
- Normal - bot auto right-clicks to re-cast

**📦 Auto-storing inventory to /pv 1...**
```
Slot 1/9 (814, 624)
Slot 2/9 (850, 624)
...
✅ Inventory stored! Resuming fishing...
```
- AUTO_STORE - bot saves fishing results to PlayerVault

---

## 📁 Files

| File | Description |
|------|-------------|
| `AutoFish-v1.1.0.exe` | Main program |
| `Mouse-Position.exe` | Tool to get real-time mouse coordinates |
| `config.py` | Settings (EDIT THIS!) |

---

## 💡 Tips

✅ Don't minimize Minecraft while bot is running  
✅ Ensure minigame area is not covered by other windows  
✅ Use fullscreen or windowed mode (not borderless)  
✅ Game brightness at least 50% for optimal detection  
✅ Disable shaders/texture packs that make letters blurry  
✅ Install Recast mod for best AFK fishing experience!  
✅ Use **`Mouse-Position.exe`** for easy coordinate setup

---

## ⚡ Controls

| Key | Function |
|-----|----------|
| **SPACE** | Pause/Resume |
| **Q** | Quit (stop bot) |
| **Ctrl+C** | Force stop |

---

## 📈 Session Summary

After stopping, bot will display:
- Total duration
- Clicks (L and R)
- Detection count
- Minigames completed
- Auto-stores (if `AUTO_STORE` active)
- Success rate
- FPS average

---

## 🎮 Tested On

- Windows 10/11
- Minecraft 1.20+
- Python 3.13 (but .exe doesn't need Python!)

---

**Version 1.1.0 | Feb 2026**