# 📦 Auto-Store Guide — SPC-Autofish

  
🇬🇧 English   
🇮🇩 [Bahasa Indonesia](Auto-Store-Guide-ID)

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
- Moving items from inventory slots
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

Open `config.py` and set the following values:

```python
AUTO_STORE = True
STORE_INTERVAL = 100
PV_NUMBER = 1
```

### Explanation

| Setting | Description |
|---------|-------------|
| `AUTO_STORE` | Enables or disables the Auto-Store feature |
| `STORE_INTERVAL` | Number of completed minigames before Auto-Store triggers |
| `PV_NUMBER` | PlayerVault number used to store items (usually 1–5) |

---

## 🔄 How Auto-Store Works

Auto-Store is **not time-based**.     
It triggers after a specific number of completed minigames.

When triggered, the bot will:

1. Wait for the current minigame to fully finish
2. Pause briefly to prevent double input
3. Type `/pv {PV_NUMBER}`
4. Open the PlayerVault inventory
5. Shift+click inventory slots from left to right
6. Close the inventory
7. Resume fishing

---

## 🖱️ Inventory Mouse Positioning (IMPORTANT)

Auto-Store uses **mouse positioning**, not item detection.

⚠️ **Auto-Store only supports ONE ROW of inventory slots.**

Specifically:
- The **top row** of the Player inventory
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

---

## ▶️ Recommended Setup (Mouse-Position.exe)

The easiest and safest method is using the built-in utility:

### `Mouse-Position.exe`

#### Step-by-Step

1. Run `Mouse-Position.exe`
2. Open Minecraft inventory (**E**)
3. Hover your mouse over:
   - Top row
   - First slot from the left
4. Make sure the cursor is **centered** on the slot
5. Press **SPACE** in `Mouse-Position.exe`
6. Copy the displayed **(X, Y)** coordinates

**Example:**
```python
INVENTORY_START_SLOT = (814, 624)
```

---

## ➡️ Left-to-Right Slot Logic

Once the starting slot is defined:

```python
SLOT_SPACING = 36
TOTAL_SLOTS = 9
```

The bot will automatically click:

- **Slot 1** → `(X, Y)`
- **Slot 2** → `(X + SLOT_SPACING, Y)`
- **Slot 3** → `(X + 2×SLOT_SPACING, Y)`
- ...

This is why:
- The starting slot must be the **leftmost**
- Slot spacing must be **accurate**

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
   TOTAL_SLOTS = 1
   ```
5. If correct, increase back to `9`

---

## 🛑 Important Notes

- Auto-Store supports **ONLY ONE ROW**
- Do not use hotbar slots
- Do not change resolution while bot is running
- Recalibrate if you switch monitors or UI scale

---

## 🧠 Quick Summary

| Item | Description |
|------|-------------|
| **Target slot** | Top row, leftmost Player inventory slot |
| **Direction** | Left → Right |
| **Tool** | `Mouse-Position.exe` |
| **Slot support** | 1 row only |
| **If misaligned** | Recalibrate |

---

## 📌 Best Practices

✅ Start with `TOTAL_SLOTS = 1`  
✅ Increase gradually after confirming accuracy  
✅ Avoid overlays or HUD mods  
✅ Keep UI scale consistent  
✅ Do not resize Minecraft window

---

## ⚠️ Disclaimer

- Auto-Store behavior depends on screen layout
- Calibration is required once per setup
- Use automation responsibly and follow server rules