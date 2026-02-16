# 🎣 AutoFish v1.1.0 - User Guide

EN | [ID](How-To-Use-ID)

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
CLICK_COOLDOWN = 0.10       # Delay between clicks
AUTO_RECAST = True          # Auto right-click when no minigame
RECAST_TIMEOUT = 20         # Re-cast timeout in seconds
SHOW_DEBUG = True           # Show visual window
VERBOSE = True              # Show detailed logs
```

---

## 📦 Auto Store Feature

### Basic Configuration
```python
AUTO_STORE = True           # Auto save inventory to /pv
STORE_INTERVAL = 50         # Save every 50 minigames
```

### Single PlayerVault Mode
```python
PV_MODE = "single"          # Use single PlayerVault
PV_NUMBER = 6               # PlayerVault number
```

### Multiple PlayerVaults Mode ⭐ NEW
```python
PV_MODE = "multiple"        # Enable PV rotation
PV_LIST = [6, 7, 8, 9, 10] # List of PVs to use
PV_SWITCH_AFTER = 5         # Switch to next PV after 5 stores
```

### Inventory Full Detection ⭐ NEW
```python
AUTO_STORE_NO_MINIGAME = True   # Enable inventory full detection
NO_MINIGAME_THRESHOLD = 3       # Auto-store after 3 recasts without minigame
```

### Inventory Slot Configuration
```python
INVENTORY_START_SLOT = (814, 624)   # First slot coordinates (X, Y)
SLOT_SPACING = 36                   # Spacing between slots
TOTAL_SLOTS = 9                     # Slots per row
```

### 💡 How AUTO_STORE Works

**Basic Operation:**
1. Every N completed minigames, bot pauses briefly
2. Types `/pv {number}` to open PlayerVault
3. Automatically shift+clicks **3 rows** of inventory (27 slots) ⭐ NEW
4. Uses **zig-zag pattern** for faster transfer ⭐ NEW
5. Closes GUI and continues fishing

**Zig-Zag Pattern:**
- Row 1: Left → Right (slots 1-9)
- Row 2: Right → Left (slots 9-1)
- Row 3: Left → Right (slots 1-9)

**Multiple PV Mode:**
- Bot rotates between PlayerVaults automatically
- Example: Store 1-5 → `/pv 6`, Store 6-10 → `/pv 7`, etc.
- Auto-loops back to first PV when reaching end of list

**Inventory Full Detection:**
- Bot detects when inventory is full by counting recasts
- If "⏰ No minigame for 20s" appears 3 times → auto-store
- Prevents endless recast loops

### 💡 Setup Inventory Slot Coordinates (Recommended)

1. Run **Mouse-Position.exe**
2. Hover over first inventory slot
3. Press **SPACE** to capture
4. Copy coordinates to `INVENTORY_START_SLOT`

**For more details, see:** [[Auto Store Guide](https://claude.ai/chat/Auto-Store-Guide)](Auto-Store-Guide) | [[Multiple PV Guide](https://claude.ai/chat/Multiple-PV-Guide)](Multiple-PV-Guide)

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
**Fix:** Adjust `CLICK_COOLDOWN` (default `0.10s` is recommended)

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

### PlayerVault not switching ⭐ NEW
**Fix:**
1. Verify `PV_MODE = "multiple"` (not "single")
2. Check `PV_SWITCH_AFTER` value is reasonable (2-10)
3. Ensure you have access to all PVs in `PV_LIST`

### Inventory full not detected ⭐ NEW
**Fix:**
1. Enable `AUTO_STORE_NO_MINIGAME = True`
2. Lower `NO_MINIGAME_THRESHOLD` (try 2 instead of 3)
3. Check console logs for recast indicators

---

## 📊 Reading Output

```
👈 # 10 L (100,50) score=0.85 | L=5 R=5 | delay=0.25s
│   │  │  └ Position   └ Score  └ Total  └ Delay
│   │  └ Letter type
│   └ Click number
└ Left/Right click icon
```

### Status Messages

**✅ Minigame completed - Pause 2 seconds to prevent double click**
- Normal - bot waits before next minigame

**⏰ No minigame for 20s - Auto re-cast!**
- Normal - bot auto right-clicks to re-cast

**📦 Auto-store inventory to /pv 6 (#3/5)...** ⭐ NEW
```
Row 1, Col 1 (814, 624)
Row 1, Col 2 (850, 624)
...
Row 3, Col 9 (1102, 696)
✅ Inventory stored! Resuming fishing...
```
- AUTO_STORE - bot saves fishing results to PlayerVault
- Shows PV number and progress (3rd store out of 5)

**🔀 Switching to /pv 7** ⭐ NEW
- Multiple PV mode - bot rotated to next PlayerVault

**🔄 Cycle complete! Back to /pv 6** ⭐ NEW
- Multiple PV mode - bot looped back to first PV

**📦 Inventory full detected (3x recast) - Auto-store!** ⭐ NEW
- Inventory full detection - bot detected full inventory and storing

---

## 📁 Files

| File | Description |
|------|-------------|
| `AutoFish-v1.1.0.exe` | Main program |
| `Mouse-Position.exe` | Tool to get real-time mouse coordinates |
| `config.py` | Settings (EDIT THIS!) |
| `QUICK_REFERENCE.md` | Quick setup guide ⭐ NEW |
| `PANDUAN_MULTIPLE_PV.md` | Multiple PV tutorial (Bahasa) ⭐ NEW |

---

## 💡 Tips

✅ Don't minimize Minecraft while bot is running  
✅ Ensure minigame area is not covered by other windows  
✅ Use fullscreen or windowed mode (not borderless)  
✅ Game brightness at least 50% for optimal detection  
✅ Disable shaders/texture packs that make letters blurry  
✅ Install Recast mod for best AFK fishing experience!  
✅ Use **`Mouse-Position.exe`** for easy coordinate setup  
✅ Start with `STORE_INTERVAL = 1` to test coordinates ⭐ NEW  
✅ Use Multiple PV mode for long AFK sessions ⭐ NEW

---

## ⚡ Controls

| Key | Function |
|-----|----------|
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
- **PV switches** (if Multiple PV mode) ⭐ NEW
- **Current PV and progress** ⭐ NEW
- Success rate
- FPS average

Example output:
```
📊 SESSION SUMMARY
⏱️  Duration: 1234.5s (20.6 min)
🎣 Minigames: 50
📦 Auto-stores: 10 (every 50 minigames)
🔀 PV switches: 2
📍 Current PV: /pv 8 (3/5)
✅ Success Rate: 93.8%
```

---

## 🎮 Tested On

- Windows 10/11
- Minecraft 1.20+
- Python 3.13 (but .exe doesn't need Python!)

---

## 📚 Additional Guides

- **[[Auto Store Guide](https://claude.ai/chat/Auto-Store-Guide)](Auto-Store-Guide)** - Detailed auto-store setup
- **[[Multiple PV Guide](https://claude.ai/chat/Multiple-PV-Guide)](Multiple-PV-Guide)** ⭐ NEW - Multiple PlayerVaults tutorial
- **[[Calibration Notes](https://claude.ai/chat/Calibration-Notes)](Calibration-Notes)** - Advanced calibration tips

---

**Version 1.1.0 | Feb 2026**