# 🎣 AutoFish v1.1.0 - Panduan Pengguna

[EN](How-To-Use) | ID

---

## 🎮 Mod yang Direkomendasikan (Opsional tapi Sangat Dianjurkan)

### 📦 Recast Mod
**Link:** [Recast Mod - Modrinth](https://modrinth.com/mod/recast)

Mod ini **SANGAT DIREKOMENDASIKAN** untuk efektivitas maksimal:

✅ Mencegah fishing rod otomatis reel karena lag server/TPS lag  
✅ Auto re-cast instant jika rod reel karena lag  
✅ Support Fabric/Forge

> ⚠️ **TANPA MOD INI:** Rod sering reel saat lag → efektivitas autofishing menurun!  
> ✅ **DENGAN MOD INI:** Rod langsung re-cast otomatis → bot tetap jalan!

**Bot + Recast mod = 100% efektivitas untuk AFK fishing 🎣**

---

## 📋 Cara Menggunakan

1. Buka Minecraft
2. Join server/world
3. Siapkan fishing rod
4. Double-click: `AutoFish-v1.1.0.exe`
5. Tekan **SPACE** untuk pause/resume
6. Tekan **Q** untuk stop

---

## ⚙️ Pengaturan (Edit `config.py`)

### Pengaturan Deteksi
```python
THRESHOLD_L = 0.70          # Sensitivitas deteksi L
THRESHOLD_R = 0.72          # Sensitivitas deteksi R
CLICK_COOLDOWN = 0.10       # Jeda antar klik
AUTO_RECAST = True          # Auto klik kanan saat tidak ada minigame
RECAST_TIMEOUT = 20         # Timeout re-cast dalam detik
SHOW_DEBUG = True           # Tampilkan window visual
VERBOSE = True              # Tampilkan log detail
```

---

## 📦 Fitur Auto Store

### Konfigurasi Dasar
```python
AUTO_STORE = True           # Auto simpan inventory ke /pv
STORE_INTERVAL = 50         # Simpan setiap 50 minigames
```

### Mode Single PlayerVault
```python
PV_MODE = "single"          # Gunakan single PlayerVault
PV_NUMBER = 6               # Nomor PlayerVault
```

### Mode Multiple PlayerVaults ⭐ BARU
```python
PV_MODE = "multiple"        # Aktifkan rotasi PV
PV_LIST = [6, 7, 8, 9, 10] # Daftar PV yang akan digunakan
PV_SWITCH_AFTER = 5         # Ganti ke PV berikutnya setelah 5 store
```

### Deteksi Inventory Penuh ⭐ BARU
```python
AUTO_STORE_NO_MINIGAME = True   # Aktifkan deteksi inventory penuh
NO_MINIGAME_THRESHOLD = 3       # Auto-store setelah 3x recast tanpa minigame
```

### Konfigurasi Slot Inventory
```python
INVENTORY_START_SLOT = (814, 624)   # Koordinat slot pertama (X, Y)
SLOT_SPACING = 36                   # Jarak antar slot
TOTAL_SLOTS = 9                     # Slot per baris
```

### 💡 Cara Kerja AUTO_STORE

**Operasi Dasar:**
1. Setiap N minigames selesai, bot pause sebentar
2. Ketik `/pv {nomor}` untuk buka PlayerVault
3. Otomatis shift+click **3 baris** inventory (27 slot) ⭐ BARU
4. Menggunakan **pola zig-zag** untuk transfer lebih cepat ⭐ BARU
5. Tutup GUI dan lanjut mancing

**Pola Zig-Zag:**
- Baris 1: Kiri → Kanan (slot 1-9)
- Baris 2: Kanan → Kiri (slot 9-1)
- Baris 3: Kiri → Kanan (slot 1-9)

**Mode Multiple PV:**
- Bot rotasi antar PlayerVaults secara otomatis
- Contoh: Store 1-5 → `/pv 6`, Store 6-10 → `/pv 7`, dst.
- Auto-loop kembali ke PV pertama saat mencapai akhir list

**Deteksi Inventory Penuh:**
- Bot deteksi saat inventory penuh dengan menghitung recast
- Jika "⏰ Tidak ada minigame selama 20s" muncul 3x → auto-store
- Mencegah loop recast tanpa henti

### 💡 Setup Koordinat Slot Inventory (Direkomendasikan)

1. Jalankan **Mouse-Position.exe**
2. Hover ke slot inventory pertama
3. Tekan **SPACE** untuk capture
4. Copy koordinat ke `INVENTORY_START_SLOT`

**Untuk detail lebih lanjut, lihat:** [Auto Store Guide](Auto-Store-Guide-ID) | [Multiple PV Guide](Multiple-PV-Guide-ID)

---

## 🖥️ Setup Area Monitor

### Menggunakan Preset
Silakan gunakan **PRESET** yang tersedia di `config.py` sesuai resolusi monitor kamu (1920x1080, 1366x768, dll).

### Kalibrasi Manual
Jika preset tidak cocok:

1. Screenshot saat minigame muncul
2. Buka di Paint
3. Hover mouse ke pojok kiri atas minigame → catat koordinat (X,Y)
4. Ukur lebar dan tinggi
5. Update `MONITOR` di `config.py`

---

## ⚠️ Troubleshooting

### L atau R tidak terdeteksi
**Fix:** Turunkan threshold (coba `0.65`)

### Terlalu banyak deteksi palsu
**Fix:** Naikkan threshold (coba `0.75`)

### Klik terlalu cepat/lambat
**Fix:** Sesuaikan `CLICK_COOLDOWN` (default `0.10s` direkomendasikan)

### Minigame tidak terdeteksi sama sekali
**Fix:**
- Cek area `MONITOR`, pastikan mencakup minigame
- Jalankan bot dengan `SHOW_DEBUG = True`
- Perhatikan kotak hijau/merah muncul di huruf

### Auto re-cast mengganggu
**Fix:** Set `AUTO_RECAST = False` di `config.py`

### Auto-store tidak berfungsi
**Fix:**
1. Cek `AUTO_STORE = True` di `config.py`
2. Pastikan sudah menyelesaikan minimal `STORE_INTERVAL` minigames
3. Verifikasi koordinat `INVENTORY_START_SLOT` sudah benar

### Auto-store klik lokasi yang salah
**Fix:** Kalibrasi ulang `INVENTORY_START_SLOT` dengan:
1. Buka inventory → hover ke slot pertama
2. Catat koordinat mouse
3. Atau gunakan **`Mouse-Position.exe`** untuk dapat koordinat real-time

### PlayerVault tidak ganti ⭐ BARU
**Fix:**
1. Verifikasi `PV_MODE = "multiple"` (bukan "single")
2. Cek nilai `PV_SWITCH_AFTER` reasonable (2-10)
3. Pastikan punya akses ke semua PV di `PV_LIST`

### Inventory penuh tidak terdeteksi ⭐ BARU
**Fix:**
1. Aktifkan `AUTO_STORE_NO_MINIGAME = True`
2. Turunkan `NO_MINIGAME_THRESHOLD` (coba 2 bukan 3)
3. Cek console log untuk indikator recast

---

## 📊 Membaca Output

```
👈 # 10 L (100,50) score=0.85 | L=5 R=5 | delay=0.25s
│   │  │  └ Posisi    └ Score  └ Total  └ Delay
│   │  └ Tipe huruf
│   └ Nomor klik
└ Ikon klik kiri/kanan
```

### Pesan Status

**✅ Minigame selesai - Pause 2 detik untuk prevent double click**
- Normal - bot menunggu sebelum minigame berikutnya

**⏰ Tidak ada minigame selama 20s - Auto re-cast!**
- Normal - bot auto klik kanan untuk re-cast

**📦 Auto-store inventory ke /pv 6 (#3/5)...** ⭐ BARU
```
Row 1, Col 1 (814, 624)
Row 1, Col 2 (850, 624)
...
Row 3, Col 9 (1102, 696)
✅ Inventory tersimpan! Kembali mancing...
```
- AUTO_STORE - bot simpan hasil mancing ke PlayerVault
- Menampilkan nomor PV dan progress (store ke-3 dari 5)

**🔀 Switching to /pv 7** ⭐ BARU
- Mode Multiple PV - bot rotasi ke PlayerVault berikutnya

**🔄 Cycle complete! Kembali ke /pv 6** ⭐ BARU
- Mode Multiple PV - bot loop kembali ke PV pertama

**📦 Inventory penuh terdeteksi (3x recast) - Auto-store!** ⭐ BARU
- Deteksi inventory penuh - bot deteksi inventory penuh dan menyimpan

---

## 📁 File-File

| File | Deskripsi |
|------|-----------|
| `AutoFish-v1.1.0.exe` | Program utama |
| `Mouse-Position.exe` | Tool untuk dapat koordinat mouse real-time |
| `config.py` | Pengaturan (EDIT INI!) |
| `QUICK_REFERENCE.md` | Panduan setup cepat ⭐ BARU |
| `PANDUAN_MULTIPLE_PV.md` | Tutorial Multiple PV (Bahasa) ⭐ BARU |

---

## 💡 Tips

✅ Jangan minimize Minecraft saat bot jalan  
✅ Pastikan area minigame tidak tertutup window lain  
✅ Gunakan fullscreen atau windowed mode (bukan borderless)  
✅ Brightness game minimal 50% untuk deteksi optimal  
✅ Disable shader/texture pack yang bikin huruf blur  
✅ Install Recast mod untuk pengalaman AFK fishing terbaik!  
✅ Gunakan **`Mouse-Position.exe`** untuk setup koordinat mudah  
✅ Mulai dengan `STORE_INTERVAL = 1` untuk test koordinat ⭐ BARU  
✅ Gunakan mode Multiple PV untuk AFK session panjang ⭐ BARU

---

## ⚡ Kontrol

| Tombol | Fungsi |
|--------|--------|
| **Q** | Quit (stop bot) |
| **Ctrl+C** | Force stop |

---

## 📈 Ringkasan Session

Setelah stop, bot akan menampilkan:
- Total durasi
- Klik (L dan R)
- Jumlah deteksi
- Minigames selesai
- Auto-stores (jika `AUTO_STORE` aktif)
- **PV switches** (jika mode Multiple PV) ⭐ BARU
- **Current PV dan progress** ⭐ BARU
- Success rate
- FPS rata-rata

Contoh output:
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
- Python 3.13 (tapi .exe tidak perlu Python!)

---

## 📚 Panduan Tambahan

- **[Auto Store Guide](Auto-Store-Guide-ID)** - Setup auto-store detail
- **[Multiple PV Guide](Multiple-PV-Guide-ID)** ⭐ BARU - Tutorial Multiple PlayerVaults
- **[Calibration Notes](Calibration-Notes)** - Tips kalibrasi advanced

---

**Versi 1.1.0 | Feb 2026**