# 📦 Panduan Auto-Store — SPC-Autofish v1.1.0

[EN](Auto-Store-Guide) | ID

---

Panduan ini menjelaskan cara konfigurasi dan penggunaan fitur **Auto-Store** di **SPC-Autofish v1.1.0**.  

Auto-Store dirancang untuk **sesi fishing AFK yang panjang**.    
Fitur ini otomatis menyimpan item dari inventory ke PlayerVault (`/pv`)    
untuk mencegah inventory penuh.

---

## 🔍 Apa Itu Auto-Store?

Saat sesi fishing yang panjang, inventory pemain bisa penuh.    
Ketika hal ini terjadi:

- Item bisa hilang
- Otomasi fishing bisa berhenti
- Efisiensi AFK menurun

Fitur **Auto-Store** mengatasi ini dengan:
- Membuka PlayerVault secara otomatis
- Memindahkan item dari **3 baris** slot inventory ⭐ BARU
- Menggunakan **pola zig-zag** untuk transfer lebih cepat ⭐ BARU
- Mendukung **single atau multiple PlayerVaults** ⭐ BARU
- Mendeteksi inventory penuh secara otomatis ⭐ BARU
- Melanjutkan fishing tanpa interaksi user

---

## ✅ Persyaratan

Sebelum mengaktifkan Auto-Store, pastikan:

- Server kamu mendukung **PlayerVault** (`/pv`)
- Kamu punya izin untuk menggunakan `/pv`
- Resolusi layar & UI scale stabil
- Layout inventory tidak berubah saat bot berjalan

---

## ⚙️ Mengaktifkan Auto-Store

### Konfigurasi Dasar

Buka `config.py` dan atur nilai berikut:

```python
AUTO_STORE = True
STORE_INTERVAL = 50
```

### Mode Single PlayerVault

```python
PV_MODE = "single"
PV_NUMBER = 6
```

### Mode Multiple PlayerVaults ⭐ BARU

```python
PV_MODE = "multiple"
PV_LIST = [6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 5
```

### Deteksi Inventory Penuh ⭐ BARU

```python
AUTO_STORE_NO_MINIGAME = True
NO_MINIGAME_THRESHOLD = 3
```

### Referensi Konfigurasi

| Setting | Deskripsi |
|---------|-----------|
| `AUTO_STORE` | Mengaktifkan atau menonaktifkan fitur Auto-Store |
| `STORE_INTERVAL` | Jumlah minigames selesai sebelum Auto-Store dipicu |
| `PV_MODE` | `"single"` untuk 1 PV, `"multiple"` untuk rotasi PV ⭐ BARU |
| `PV_NUMBER` | Nomor PlayerVault untuk mode single (1-10) |
| `PV_LIST` | Daftar PV untuk dirotasi (misal `[6, 7, 8, 9, 10]`) ⭐ BARU |
| `PV_SWITCH_AFTER` | Ganti ke PV berikutnya setelah X store ⭐ BARU |
| `AUTO_STORE_NO_MINIGAME` | Aktifkan deteksi inventory penuh ⭐ BARU |
| `NO_MINIGAME_THRESHOLD` | Auto-store setelah X recast tanpa minigame ⭐ BARU |

---

## 🔄 Cara Kerja Auto-Store

Auto-Store **bukan berbasis waktu**.     
Fitur ini dipicu setelah sejumlah minigames selesai **ATAU** saat inventory terdeteksi penuh.

### Pemicu Normal (Interval Minigame)

Saat dipicu, bot akan:

1. Menunggu minigame saat ini selesai penuh
2. Pause sebentar untuk mencegah input ganda
3. Ketik `/pv {nomor}` (berdasarkan PV saat ini)
4. Buka inventory PlayerVault
5. Shift+click **3 baris** slot inventory menggunakan **pola zig-zag** ⭐ BARU
6. Tutup inventory
7. Lanjutkan fishing

### Pola Zig-Zag ⭐ BARU

Bot mentransfer item dalam pola yang dioptimalkan:
- **Baris 1:** Kiri → Kanan (slot 1-9)
- **Baris 2:** Kanan → Kiri (slot 9-1) ← Zig-zag!
- **Baris 3:** Kiri → Kanan (slot 1-9)

Ini mengurangi jarak perjalanan mouse dan waktu transfer ~40%.

### Mode Multiple PV ⭐ BARU

Saat menggunakan multiple PlayerVaults:
- Bot merotasi antar PV di `PV_LIST`
- Setelah `PV_SWITCH_AFTER` store, ganti ke PV berikutnya
- Auto-loop kembali ke PV pertama saat mencapai akhir list

**Contoh:**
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

### Deteksi Inventory Penuh ⭐ BARU

Saat diaktifkan, bot memonitor percobaan recast:
- Jika "⏰ Tidak ada minigame selama 20s - Auto re-cast!" muncul `NO_MINIGAME_THRESHOLD` kali
- Bot menganggap inventory penuh
- Memicu auto-store segera
- Mencegah loop recast tanpa henti

---

## 🖱️ Posisi Mouse Inventory (DIPERBARUI)

Auto-Store menggunakan **posisi mouse**, bukan deteksi item.

✅ **Auto-Store sekarang mendukung TIGA BARIS slot inventory.** ⭐ BARU

Spesifiknya:
- **Baris 1-3** dari inventory Pemain
- **BUKAN** slot armor
- **BUKAN** slot crafting
- **BUKAN** hotbar (baris paling bawah)

---

## 🎯 Slot Mana yang Harus Digunakan?

Kamu harus pilih:

**Slot PERTAMA di BARIS PALING ATAS inventory Pemain (PALING KIRI).**

<img width="344" height="329" alt="SlotInv" src="https://github.com/user-attachments/assets/2bcc6cf8-d0b6-45a5-bcad-79b19498d817" />

Pada gambar di atas:
- **Contoh item:** Lime Wool
- **Target slot:** Lime Wool di paling kiri baris paling atas inventory

📌 **Slot ini digunakan sebagai titik referensi awal.**

⭐ **BARU:** Bot akan otomatis memproses 3 baris di bawah titik awal ini.

---

## ▶️ Setup yang Direkomendasikan (Mouse-Position.exe)

Metode termudah dan teraman adalah menggunakan utilitas bawaan:

### `Mouse-Position.exe`

#### Langkah-Langkah

1. Jalankan `Mouse-Position.exe`
2. Buka inventory Minecraft (**E**)
3. Hover mouse kamu di:
   - Baris paling atas (baris inventory pertama, BUKAN hotbar)
   - Slot pertama dari kiri
4. Pastikan cursor **di tengah** slot
5. Tekan **SPACE** di `Mouse-Position.exe`
6. Copy koordinat **(X, Y)** yang ditampilkan

**Contoh:**
```python
INVENTORY_START_SLOT = (814, 624)
```

⭐ **BARU:** Kamu hanya perlu kalibrasi **slot pertama**. Bot otomatis menghitung 26 slot sisanya (3 baris × 9 slot).

---

## ➡️ Logika Transfer Slot ⭐ DIPERBARUI

Setelah slot awal ditentukan:

```python
SLOT_SPACING = 36
TOTAL_SLOTS = 9
```

Bot akan otomatis klik **3 baris dengan pola zig-zag**:

**Baris 1 (Kiri → Kanan):**
- Slot 1 → `(X, Y)`
- Slot 2 → `(X + 36, Y)`
- Slot 3 → `(X + 72, Y)`
- ... Slot 9 → `(X + 288, Y)`

**Baris 2 (Kanan → Kiri - Zig-zag!):**
- Slot 9 → `(X + 288, Y + 36)`
- Slot 8 → `(X + 252, Y + 36)`
- ... Slot 1 → `(X, Y + 36)`

**Baris 3 (Kiri → Kanan):**
- Slot 1 → `(X, Y + 72)`
- Slot 2 → `(X + 36, Y + 72)`
- ... Slot 9 → `(X + 288, Y + 72)`

Total: **27 slot ditransfer** (3 baris × 9 slot)

---

## ⚠️ Jika Slot Tidak Cocok

Ini normal dan biasanya disebabkan oleh:

- Resolusi layar berbeda
- UI scale Minecraft berbeda
- Window di-resize atau dipindah
- Cursor tidak di tengah slot

### Perbaikan

1. Stop bot
2. Jalankan ulang `Mouse-Position.exe`
3. Capture posisi slot lagi
4. Test dengan:
   ```python
   STORE_INTERVAL = 1  # Mode test
   ```
5. Perhatikan bot melakukan 1 operasi store
6. Jika benar, naikkan kembali ke `50` atau `100`

---

## 🛑 Catatan Penting

- Auto-Store mendukung **3 BARIS** (27 slot total) ⭐ BARU
- Jangan gunakan slot hotbar
- Jangan ubah resolusi saat bot berjalan
- Kalibrasi ulang jika ganti monitor atau UI scale
- Mode multiple PV membutuhkan akses ke semua PV di list ⭐ BARU

---

## 💡 Contoh Penggunaan

### AFK Pendek (1-2 jam)
```python
PV_MODE = "single"
PV_NUMBER = 6
STORE_INTERVAL = 50
```

### AFK Menengah (2-6 jam)
```python
PV_MODE = "multiple"
PV_LIST = [6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 5
STORE_INTERVAL = 50
```

### AFK Panjang (Overnight)
```python
PV_MODE = "multiple"
PV_LIST = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 10
STORE_INTERVAL = 100
```

---

## 🧠 Ringkasan Cepat

| Item | Deskripsi |
|------|-----------|
| **Target slot** | Baris atas, slot paling kiri inventory Pemain |
| **Arah** | Pola zig-zag (Baris 1: K→K, Baris 2: K→K, Baris 3: K→K) ⭐ BARU |
| **Baris didukung** | 3 baris (27 slot total) ⭐ BARU |
| **Tool** | `Mouse-Position.exe` |
| **Mode PV** | Single atau Multiple ⭐ BARU |
| **Jika tidak sejajar** | Kalibrasi ulang dengan mode test |

---

## 📌 Best Practices

✅ Mulai dengan `STORE_INTERVAL = 1` untuk testing  
✅ Verifikasi semua 3 baris diklik dengan benar  
✅ Pastikan akses ke semua PV di `PV_LIST` (untuk mode multiple)  
✅ Hindari overlay atau mod HUD  
✅ Jaga UI scale tetap konsisten  
✅ Jangan resize window Minecraft  
✅ Gunakan deteksi inventory penuh untuk keamanan ekstra ⭐ BARU

---

## 🔧 Troubleshooting

### Bot klik slot yang salah
**Fix:** Kalibrasi ulang `INVENTORY_START_SLOT` dan verifikasi `SLOT_SPACING = 36`

### Hanya 1 baris yang ditransfer
**Fix:** Ini bug. Bot seharusnya transfer 3 baris otomatis. Cek versi bot adalah v1.1.0.

### PV tidak ganti
**Fix:** 
- Verifikasi `PV_MODE = "multiple"`
- Cek nilai `PV_SWITCH_AFTER`
- Pastikan akses ke semua PV di list

### Inventory penuh tidak terdeteksi
**Fix:**
- Aktifkan `AUTO_STORE_NO_MINIGAME = True`
- Turunkan `NO_MINIGAME_THRESHOLD` ke 2

---

## ⚠️ Disclaimer

- Perilaku Auto-Store tergantung layout layar
- Kalibrasi diperlukan sekali per setup
- Gunakan otomasi dengan bertanggung jawab dan ikuti aturan server
- Mode multiple PV membutuhkan izin server

---

## 📚 Panduan Terkait

- **[Multiple PV Guide](Multiple-PV-Guide-ID)** - Tutorial Multiple PlayerVaults detail ⭐ BARU
- **[How To Use](How-To-Use-ID)** - Panduan penggunaan bot umum
- **[Calibration Notes](Calibration-Notes)** - Tips kalibrasi advanced

---

**Diperbarui untuk v1.1.0 | Februari 2026**