# 🎣 AutoFish v1.1.0 - Panduan Penggunaan

## 🎮 Recommended Mod (Best Experience)

### 📦 Recast Mod
**Link:** [Recast Mod - Modrinth](https://modrinth.com/mod/recast)

Mod ini **SANGAT direkomendasikan** untuk efektivitas maksimal:

✅ Mencegah fishing rod ke-reel sendiri karena server lag/TPS lag  
✅ Auto re-cast instant jika rod ke-reel gara-gara lag  
✅ Support Fabric/Forge

> ⚠️ **TANPA MOD INI:** Rod sering ke-reel sendiri saat lag → efektivitas autofishing berkurang!  
> ✅ **DENGAN MOD INI:** Rod langsung re-cast otomatis → bot jalan terus!

**Bot + Recast mod = Efektivitas 100% untuk AFK fishing 🎣**

---

## 📋 Cara Pakai

1. Jalankan Minecraft
2. Masuk ke server/world
3. Siapkan fishing rod
4. Double-click: `AutoFish-v1.1.0.exe`
5. Tekan **SPACE** untuk pause/resume
6. Tekan **Q** untuk stop

---

## ⚙️ Settings (Edit `config.py`)

### Detection Settings
```python
THRESHOLD_L = 0.70          # Sensitivitas detect L
THRESHOLD_R = 0.72          # Sensitivitas detect R
CLICK_COOLDOWN = 0.23       # Delay antar klik (JANGAN UBAH!)
AUTO_RECAST = True          # Auto klik kanan tiap 60 detik
RECAST_TIMEOUT = 40         # Timeout re-cast dalam detik
SHOW_DEBUG = True           # Tampilkan window visual
VERBOSE = True              # Tampilkan log detail
```

---

## 📦 Auto Store Feature

### Configuration
```python
AUTO_STORE = True           # Auto simpan inventory ke /pv
STORE_INTERVAL = 100        # Simpan setiap 100 minigame
PV_NUMBER = 1               # Nomor PlayerVault
INVENTORY_START_SLOT        # Koordinat slot pertama inventory
SLOT_SPACING = 36           # Jarak antar slot
TOTAL_SLOTS = 9             # Total slot yang akan di-shift+click
```

### 💡 Cara Kerja AUTO_STORE

1. Setiap 100 minigame selesai, bot pause sebentar
2. Ketik `/pv {PV_NUMBER}` untuk buka PlayerVault
3. Shift+Click otomatis pada 9 slot inventory
4. Tutup GUI dan lanjut fishing

### 💡 Setup Koordinat Slot Inventory

1. Hover mouse ke slot pertama inventory → catat posisi
2. Update `INVENTORY_START_SLOT` di `config.py`
3. Atau gunakan **`Mouse-Position.exe`** untuk bantuan mendapatkan koordinat mouse

---

## 🖥️ Setup Monitor Area

### Menggunakan Preset
Silahkan gunakan **PRESET** yang sudah tersedia di `config.py` sesuai resolusi monitor Anda (1920x1080, 1366x768, dll).

### Kalibrasi Manual
Jika preset tidak sesuai:

1. Screenshot saat minigame muncul
2. Buka di Paint
3. Hover mouse ke pojok kiri atas minigame → lihat koordinat (X,Y)
4. Ukur width dan height
5. Update `MONITOR` di `config.py`

---

## ⚠️ Troubleshooting

### L atau R tidak terdeteksi
**Fix:** Turunkan threshold (coba `0.65`)

### Terlalu banyak false detection
**Fix:** Naikkan threshold (coba `0.75`)

### Click terlalu cepat/lambat
**Fix:** **JANGAN ubah `CLICK_COOLDOWN`!** Ini sudah optimal di `0.23s`

### Minigame tidak terdeteksi sama sekali
**Fix:**
- Cek `MONITOR` area, pastikan cover minigame
- Jalankan bot dengan `SHOW_DEBUG = True`
- Lihat green/red boxes muncul di huruf

### Auto re-cast mengganggu
**Fix:** Set `AUTO_RECAST = False` di `config.py`

### Auto-store tidak jalan
**Fix:**
1. Cek `AUTO_STORE = True` di `config.py`
2. Pastikan sudah main minimal `STORE_INTERVAL` minigame
3. Cek koordinat `INVENTORY_START_SLOT` sudah benar

### Auto-store klik di tempat yang salah
**Fix:** Kalibrasi ulang `INVENTORY_START_SLOT` dengan:
1. Buka inventory → hover ke slot pertama
2. Catat koordinat mouse
3. Atau gunakan **`Mouse-Position.exe`** untuk mendapatkan koordinat real-time

---

## 📊 Membaca Output

```
👈 # 10 L (100,50) score=0.85 | L=5 R=5 | delay=0.23s
│   │  │  └ Posisi     └ Score  └ Total  └ Delay
│   │  └ Letter type
│   └ Click number
└ Left/Right click icon
```

### Status Messages

**✅ Minigame selesai - Pause 2 detik untuk prevent double click**
- Normal - bot tunggu sebelum minigame baru

**⏰ Tidak ada minigame selama 40s - Auto re-cast!**
- Normal - bot auto klik kanan re-cast

**📦 Auto-store inventory ke /pv 1...**
```
Slot 1/9 (814, 624)
Slot 2/9 (850, 624)
...
✅ Inventory tersimpan! Kembali mancing...
```
- AUTO_STORE - bot simpan hasil fishing ke PlayerVault

---

## 📁 Files

| File | Deskripsi |
|------|-----------|
| `AutoFish-v1.1.0.exe` | Program utama |
| `Mouse-Position.exe` | Tool untuk mendapatkan koordinat mouse real-time |
| `config.py` | Settings (EDIT INI!) |
| `How-To-Use.txt` | Panduan singkat |
| `README.md` | Dokumentasi lengkap |
| `CHANGELOG.md` | Riwayat update |

---

## 💡 Tips

✅ Jangan minimize Minecraft saat bot jalan  
✅ Pastikan area minigame tidak tertutup window lain  
✅ Gunakan fullscreen atau windowed mode (bukan borderless)  
✅ Brightness game minimal 50% untuk detection optimal  
✅ Disable shader/texture pack yang bikin huruf blur  
✅ Install Recast mod untuk best AFK fishing experience!  
✅ Gunakan **`Mouse-Position.exe`** untuk setup koordinat dengan mudah

---

## ⚡ Kontrol

| Key | Function |
|-----|----------|
| **SPACE** | Pause/Resume |
| **Q** | Quit (stop bot) |
| **Ctrl+C** | Force stop |

---

## 📈 Session Summary

Setelah stop, bot akan menampilkan:
- Total duration
- Clicks (L dan R)
- Detection count
- Minigames completed
- Auto-stores (jika `AUTO_STORE` aktif)
- Success rate
- FPS average

---

## 🎮 Tested On

- Windows 10/11
- Minecraft 1.20+
- Python 3.13 (tapi .exe tidak perlu Python!)

---

## ⚠️ Important

- Bot ini untuk **PERSONAL USE** only
- Gunakan dengan bijak
- Beberapa server mungkin tidak mengizinkan automation

---

**Version 1.1.0 | Feb 2026**