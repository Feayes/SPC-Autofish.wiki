# 🔀 Multiple PlayerVaults Guide — SPC-Autofish v1.1.0

EN | [ID](Multiple-PV-Guide-ID)

---

This guide explains the **Multiple PlayerVaults** feature in **SPC-Autofish v1.1.0**.  

Multiple PV allows the bot to **automatically rotate between multiple PlayerVaults** during long AFK fishing sessions, significantly extending your fishing capacity without manual intervention.

---

## 🔍 What Is Multiple PV Mode?

In **Single PV Mode** (traditional):
- Bot stores items to **one PlayerVault** only
- Limited capacity = 1 PV worth of items
- Requires manual PV switching for extended sessions

In **Multiple PV Mode** (NEW):
- Bot **rotates between multiple PlayerVaults** automatically
- Extended capacity = N PVs × items per PV
- Fully automated for marathon fishing sessions

---

## ✅ Why Use Multiple PV Mode?

### Benefits

✅ **Extended AFK Capacity**
- 5 PVs = 5x more fishing time before manual intervention
- Perfect for overnight or multi-day sessions

✅ **Fully Automated**
- No manual PV switching required
- Bot handles everything automatically

✅ **Organized Storage**
- Items distributed across multiple PVs
- Easy to manage and sort later

✅ **Flexible Configuration**
- Use 2-10 PVs (or more if server allows)
- Customize rotation interval

---

## ⚙️ Configuration

### Basic Setup

Open `config.py` and configure:

```python
# Enable Multiple PV Mode
PV_MODE = "multiple"

# List of PlayerVaults to use
PV_LIST = [6, 7, 8, 9, 10]

# Switch to next PV after X stores
PV_SWITCH_AFTER = 5

# Auto-store settings
AUTO_STORE = True
STORE_INTERVAL = 50
```

### Configuration Reference

| Setting | Description | Example |
|---------|-------------|---------|
| `PV_MODE` | Must be `"multiple"` to enable PV rotation | `"multiple"` |
| `PV_LIST` | List of PV numbers to rotate through | `[6, 7, 8, 9, 10]` |
| `PV_SWITCH_AFTER` | Number of stores before switching to next PV | `5` |
| `AUTO_STORE` | Must be `True` for Multiple PV to work | `True` |
| `STORE_INTERVAL` | Minigames between each store operation | `50` |

---

## 🔄 How Multiple PV Works

### Rotation Logic

The bot follows this sequence:

1. **Start** at first PV in list (e.g., `/pv 6`)
2. **Store** items `PV_SWITCH_AFTER` times (e.g., 5 times)
3. **Switch** to next PV in list (e.g., `/pv 7`)
4. **Repeat** for all PVs in list
5. **Loop** back to first PV when reaching end

### Example Timeline

**Configuration:**
```python
PV_LIST = [6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 5
```

**What Happens:**

| Store # | PlayerVault | Status |
|---------|-------------|--------|
| 1-5 | `/pv 6` | Storing to PV 6... |
| 6-10 | `/pv 7` | 🔀 Switching to /pv 7 |
| 11-15 | `/pv 8` | 🔀 Switching to /pv 8 |
| 16-20 | `/pv 9` | 🔀 Switching to /pv 9 |
| 21-25 | `/pv 10` | 🔀 Switching to /pv 10 |
| 26-30 | `/pv 6` | 🔄 Cycle complete! Back to /pv 6 |

---

## 💡 Calculating Capacity

### Formula

```
Total Stores = Number of PVs × PV_SWITCH_AFTER
```

### Examples

**Setup 1: Quick Rotation**
```python
PV_LIST = [6, 7, 8]
PV_SWITCH_AFTER = 3
```
- Capacity: **3 PVs × 3 stores = 9 stores before loop**
- Good for: Short sessions, quick testing

**Setup 2: Balanced**
```python
PV_LIST = [6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 5
```
- Capacity: **5 PVs × 5 stores = 25 stores before loop**
- Good for: Medium AFK sessions (2-6 hours)

**Setup 3: Maximum Capacity**
```python
PV_LIST = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 10
```
- Capacity: **10 PVs × 10 stores = 100 stores before loop**
- Good for: Overnight/marathon sessions

---

## 📊 Reading Console Output

### Status Messages

**During Store Operation:**
```
📦 Auto-store inventory to /pv 6 (#3/5)...
✅ Inventory stored! Resuming fishing...
```
- Shows current PV number
- Shows progress: 3rd store out of 5

**When Switching PV:**
```
🔀 Switching to /pv 7
```
- Indicates bot moved to next PV in list

**When Looping:**
```
🔄 Cycle complete! Back to /pv 6
```
- Indicates bot completed full rotation and restarted

### Session Summary

At the end of your session:
```
📊 SESSION SUMMARY
🎣 Minigames: 500
📦 Auto-stores: 25 (every 50 minigames)
🔀 PV switches: 4
📍 Current PV: /pv 10 (5/5)
```

- **PV switches:** How many times bot rotated to next PV
- **Current PV:** Which PV bot is currently using
- **Progress:** `(5/5)` means 5 stores done, will switch on next store

---

## 🎯 Use Cases & Recommendations

### Short AFK (1-2 hours)
**Recommendation:** Use **Single Mode**
```python
PV_MODE = "single"
PV_NUMBER = 6
```
- Simpler setup
- Sufficient capacity

### Medium AFK (2-6 hours)
**Recommendation:** Use **Multiple Mode** with 3-5 PVs
```python
PV_MODE = "multiple"
PV_LIST = [6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 5
```
- Good balance of capacity and simplicity
- 25 stores before loop

### Long AFK (6-12 hours)
**Recommendation:** Use **Multiple Mode** with 5-10 PVs
```python
PV_MODE = "multiple"
PV_LIST = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 8
```
- Extended capacity
- 80 stores before loop

### Overnight AFK (12+ hours)
**Recommendation:** Use **Multiple Mode** with maximum PVs
```python
PV_MODE = "multiple"
PV_LIST = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 10
```
- Maximum capacity
- 100 stores before loop

---

## ⚠️ Important Notes

### Requirements

- ✅ You must have **access to all PVs** in `PV_LIST`
- ✅ Server must support PlayerVault commands
- ✅ `AUTO_STORE` must be enabled

### Limitations

- ❌ Bot does **not detect** when a PV is full
- ❌ Bot will loop and **overwrite** items if all PVs fill up
- ❌ Bot cannot skip full PVs (planned for future update)

### Best Practices

- Start with **fewer PVs** and test first
- Use `STORE_INTERVAL = 1` for testing
- Ensure all PVs are **empty or have space**
- Monitor first few rotations to verify correct behavior

---

## 🔧 Troubleshooting

### PV not switching

**Symptoms:**
- Bot keeps using same PV
- No "🔀 Switching to..." message

**Solutions:**
1. Verify `PV_MODE = "multiple"` (not "single")
2. Check `PV_SWITCH_AFTER` value is reasonable (2-10)
3. Ensure `AUTO_STORE = True`
4. Check console for error messages

### Wrong PV being used

**Symptoms:**
- Bot uses PV not in list
- Switches to unexpected PV number

**Solutions:**
1. Verify `PV_LIST` syntax is correct: `[6, 7, 8]`
2. Ensure no typos in PV numbers
3. Restart bot after config changes

### "Access denied" or PV errors

**Symptoms:**
- Error messages in console
- Bot stops during PV switch

**Solutions:**
1. Verify you have access to all PVs in list
2. Test each PV manually: `/pv 6`, `/pv 7`, etc.
3. Remove inaccessible PVs from list

### Bot loops too quickly

**Symptoms:**
- Reaching end of PV list too fast
- Overwriting items in PVs

**Solutions:**
1. Increase `PV_SWITCH_AFTER` value (try 8-10)
2. Add more PVs to `PV_LIST`
3. Increase `STORE_INTERVAL` to reduce total stores

---

## 📌 Quick Start

### Step 1: Edit config.py
```python
PV_MODE = "multiple"
PV_LIST = [6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 5
```

### Step 2: Test Configuration
```python
STORE_INTERVAL = 1  # Test mode
```

### Step 3: Run Bot
- Watch for first few stores
- Verify PV switches correctly
- Check console messages

### Step 4: Production Mode
```python
STORE_INTERVAL = 50  # Back to normal
```

---

## 🧠 Quick Summary

| Aspect | Details |
|--------|---------|
| **Purpose** | Auto-rotate between multiple PVs |
| **Capacity** | PVs × Switches = Total stores |
| **Min PVs** | 2 (but single mode is better) |
| **Max PVs** | Server limit (usually 10-20) |
| **Best for** | Long AFK sessions (6+ hours) |
| **Loop behavior** | Auto-loops to first PV |

---

## ❓ FAQ

**Q: Can I use non-consecutive PV numbers?**  
A: Yes! `PV_LIST = [1, 5, 9, 15]` is valid.

**Q: What happens when all PVs are full?**  
A: Bot loops back to first PV and starts overwriting.

**Q: Can I change PV_LIST while bot is running?**  
A: No. Stop bot, edit config, restart bot.

**Q: Does bot detect full PVs?**  
A: Not currently. Planned for future update.

**Q: Can I mix single and multiple mode?**  
A: No. Choose one mode in config.

**Q: How many PVs should I use?**  
A: Depends on session length. See "Use Cases" section above.

---

## 📚 Related Guides

- **[Auto Store Guide](Auto-Store-Guide)** - General auto-store setup
- **[How To Use](How-To-Use)** - Bot usage guide
- **[Calibration Notes](Calibration-Notes)** - Coordinate setup

---

**Version 1.1.0 | February 2026**