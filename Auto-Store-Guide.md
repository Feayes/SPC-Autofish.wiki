# 📦 Auto-Store Guide — SPC-Autofish v1.1.0

EN | [ID](Auto-Store-Guide-ID)

---

This guide explains how to configure and use the **Auto-Store** feature in **SPC-Autofish v1.1.0**.  

Auto-Store is designed for **long AFK fishing sessions**.    
It automatically stores items from your inventory into PlayerVault (`/pv`)    
to prevent inventory overflow.

---

## 🔍 What Is Auto-Store?

During long fishing sessions, the player inventory can become full.    
When this happens:

- Items may be lost
- Fishing automation may stop
- AFK efficiency drops

The **Auto-Store** feature solves this by:
- Opening PlayerVault automatically
- Moving items from **3 rows** of inventory slots ⭐ NEW
- Using **zig-zag pattern** for faster transfer ⭐ NEW
- Supporting **single or multiple PlayerVaults** ⭐ NEW
- Detecting inventory full automatically ⭐ NEW
- Resuming fishing without user interaction

---

## ✅ Requirements

Before enabling Auto-Store, make sure:

- Your server supports **PlayerVault** (`/pv`)
- You have permission to use `/pv`
- Screen resolution & UI scale are stable
- Inventory layout does not change while the bot is running

---

## ⚙️ Enabling Auto-Store

### Basic Configuration

Open `config.py` and set the following values:

```python
AUTO_STORE = True
STORE_INTERVAL = 50
```

### Single PlayerVault Mode

```python
PV_MODE = "single"
PV_NUMBER = 6
```

### Multiple PlayerVaults Mode ⭐ NEW

```python
PV_MODE = "multiple"
PV_LIST = [6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 5
```

### Inventory Full Detection ⭐ NEW

```python
AUTO_STORE_NO_MINIGAME = True
NO_MINIGAME_THRESHOLD = 3
```

### Configuration Reference

| Setting | Description |
|---------|-------------|
| `AUTO_STORE` | Enables or disables the Auto-Store feature |
| `STORE_INTERVAL` | Number of completed minigames before Auto-Store triggers |
| `PV_MODE` | `"single"` for one PV, `"multiple"` for PV rotation ⭐ NEW |
| `PV_NUMBER` | PlayerVault number for single mode (1-10) |
| `PV_LIST` | List of PVs to rotate (e.g., `[6, 7, 8, 9, 10]`) ⭐ NEW |
| `PV_SWITCH_AFTER` | Switch to next PV after X stores ⭐ NEW |
| `AUTO_STORE_NO_MINIGAME` | Enable inventory full detection ⭐ NEW |
| `NO_MINIGAME_THRESHOLD` | Auto-store after X recasts without minigame ⭐ NEW |

---

## 🔄 How Auto-Store Works

Auto-Store is **not time-based**.     
It triggers after a specific number of completed minigames **OR** when inventory is detected as full.

### Normal Trigger (Minigame Interval)

When triggered, the bot will:

1. Wait for the current minigame to fully finish
2. Pause briefly to prevent double input
3. Type `/pv {number}` (based on current PV)
4. Open the PlayerVault inventory
5. Shift+click **3 rows** of inventory slots using **zig-zag pattern** ⭐ NEW
6. Close the inventory
7. Resume fishing

### Zig-Zag Pattern ⭐ NEW

The bot transfers items in an optimized pattern:
- **Row 1:** Left → Right (slots 1-9)
- **Row 2:** Right → Left (slots 9-1) ← Zig-zag!
- **Row 3:** Left → Right (slots 1-9)

This reduces mouse travel distance and transfer time by ~40%.

### Multiple PV Mode ⭐ NEW

When using multiple PlayerVaults:
- Bot rotates between PVs in `PV_LIST`
- After `PV_SWITCH_AFTER` stores, switches to next PV
- Auto-loops back to first PV when reaching end of list

**Example:**
```python
PV_LIST = [6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 5
```
- Store 1-5 → `/pv 6`
- Store 6-10 → `/pv 7`
- Store 11-15 → `/pv 8`
- Store 16-20 → `/pv 9`
- Store 21-25 → `/pv 10`
- Store 26+ → `/pv 6` (loop)

### Inventory Full Detection ⭐ NEW

When enabled, bot monitors recast attempts:
- If "⏰ No minigame for 20s - Auto re-cast!" appears `NO_MINIGAME_THRESHOLD` times
- Bot assumes inventory is full
- Triggers auto-store immediately
- Prevents endless recast loops

---

## 🖱️ Inventory Mouse Positioning (UPDATED)

Auto-Store uses **mouse positioning**, not item detection.

✅ **Auto-Store now supports THREE ROWS of inventory slots.** ⭐ NEW

Specifically:
- **Rows 1-3** of the Player inventory
- **NOT** armor slots
- **NOT** crafting slots
- **NOT** hotbar (bottom row)

---

## 🎯 Which Slot Should Be Used?

You must select:

**The FIRST slot on the TOP ROW of the Player inventory (LEFTMOST).**

<img width="344" height="329" alt="SlotInv" src="https://github.com/user-attachments/assets/2bcc6cf8-d0b6-45a5-bcad-79b19498d817" />

In the image above:
- **Example item:** Lime Wool
- **Target slot:** Lime Wool on the far left of the top inventory row

📌 **This slot is used as the starting reference point.**

⭐ **NEW:** Bot will automatically process 3 rows below this starting point.

---

## ▶️ Recommended Setup (Mouse-Position.exe)

The easiest and safest method is using the built-in utility:

### `Mouse-Position.exe`

#### Step-by-Step

1. Run `Mouse-Position.exe`
2. Open Minecraft inventory (**E**)
3. Hover your mouse over:
   - Top row (first inventory row, NOT hotbar)
   - First slot from the left
4. Make sure the cursor is **centered** on the slot
5. Press **SPACE** in `Mouse-Position.exe`
6. Copy the displayed **(X, Y)** coordinates

**Example:**
```python
INVENTORY_START_SLOT = (814, 624)
```

⭐ **NEW:** You only need to calibrate the **first slot**. The bot automatically calculates the remaining 26 slots (3 rows × 9 slots).

---

## ➡️ Slot Transfer Logic ⭐ UPDATED

Once the starting slot is defined:

```python
SLOT_SPACING = 36
TOTAL_SLOTS = 9
```

The bot will automatically click **3 rows with zig-zag pattern**:

**Row 1 (Left → Right):**
- Slot 1 → `(X, Y)`
- Slot 2 → `(X + 36, Y)`
- Slot 3 → `(X + 72, Y)`
- ... Slot 9 → `(X + 288, Y)`

**Row 2 (Right → Left - Zig-zag!):**
- Slot 9 → `(X + 288, Y + 36)`
- Slot 8 → `(X + 252, Y + 36)`
- ... Slot 1 → `(X, Y + 36)`

**Row 3 (Left → Right):**
- Slot 1 → `(X, Y + 72)`
- Slot 2 → `(X + 36, Y + 72)`
- ... Slot 9 → `(X + 288, Y + 72)`

Total: **27 slots transferred** (3 rows × 9 slots)

---

## ⚠️ If Slots Do Not Match

This is normal and usually caused by:

- Different screen resolutions
- Different Minecraft UI scale
- Window resizing or moving
- Cursor not centered on slot

### Fix

1. Stop the bot
2. Re-run `Mouse-Position.exe`
3. Capture the slot position again
4. Test with:
   ```python
   STORE_INTERVAL = 1  # Test mode
   ```
5. Watch bot perform 1 store operation
6. If correct, increase back to `50` or `100`

---

## 🛑 Important Notes

- Auto-Store supports **3 ROWS** (27 slots total) ⭐ NEW
- Do not use hotbar slots
- Do not change resolution while bot is running
- Recalibrate if you switch monitors or UI scale
- Multiple PV mode requires access to all PVs in list ⭐ NEW

---

## 💡 Use Cases

### Short AFK (1-2 hours)
```python
PV_MODE = "single"
PV_NUMBER = 6
STORE_INTERVAL = 50
```

### Medium AFK (2-6 hours)
```python
PV_MODE = "multiple"
PV_LIST = [6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 5
STORE_INTERVAL = 50
```

### Long AFK (Overnight)
```python
PV_MODE = "multiple"
PV_LIST = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 10
STORE_INTERVAL = 100
```

---

## 🧠 Quick Summary

| Item | Description |
|------|-------------|
| **Target slot** | Top row, leftmost Player inventory slot |
| **Direction** | Zig-zag pattern (Row 1: L→R, Row 2: R→L, Row 3: L→R) ⭐ NEW |
| **Rows supported** | 3 rows (27 slots total) ⭐ NEW |
| **Tool** | `Mouse-Position.exe` |
| **PV modes** | Single or Multiple ⭐ NEW |
| **If misaligned** | Recalibrate with test mode |

---

## 📌 Best Practices

✅ Start with `STORE_INTERVAL = 1` for testing  
✅ Verify all 3 rows are clicked correctly  
✅ Ensure access to all PVs in `PV_LIST` (for multiple mode)  
✅ Avoid overlays or HUD mods  
✅ Keep UI scale consistent  
✅ Do not resize Minecraft window  
✅ Use inventory full detection for extra safety ⭐ NEW

---

## 🔧 Troubleshooting

### Bot clicks wrong slots
**Fix:** Recalibrate `INVENTORY_START_SLOT` and verify `SLOT_SPACING = 36`

### Only 1 row transferred
**Fix:** This is a bug. Bot should transfer 3 rows automatically. Check bot version is v1.1.0.

### PV not switching
**Fix:** 
- Verify `PV_MODE = "multiple"`
- Check `PV_SWITCH_AFTER` value
- Ensure access to all PVs in list

### Inventory full not detected
**Fix:**
- Enable `AUTO_STORE_NO_MINIGAME = True`
- Lower `NO_MINIGAME_THRESHOLD` to 2

---

## ⚠️ Disclaimer

- Auto-Store behavior depends on screen layout
- Calibration is required once per setup
- Use automation responsibly and follow server rules
- Multiple PV mode requires server permissions

---

## 📚 Related Guides

- **[Multiple PV Guide](Multiple-PV-Guide)** - Detailed Multiple PlayerVaults tutorial ⭐ NEW
- **[How To Use](How-To-Use)** - General bot usage guide
- **[Calibration Notes](Calibration-Notes)** - Advanced calibration tips

---

**Updated for v1.1.0 | February 2026**