# 🔀 Panduan Multiple PlayerVaults — SPC-Autofish v1.1.0

[EN](Multiple-PV-Guide) | ID

---

Panduan ini menjelaskan fitur **Multiple PlayerVaults** di **SPC-Autofish v1.1.0**.  

Multiple PV memungkinkan bot untuk **otomatis merotasi antar multiple PlayerVaults** selama sesi fishing AFK yang panjang, secara signifikan memperpanjang kapasitas fishing tanpa intervensi manual.

---

## 🔍 Apa Itu Mode Multiple PV?

Di **Mode Single PV** (tradisional):
- Bot menyimpan item ke **satu PlayerVault** saja
- Kapasitas terbatas = 1 PV worth of items
- Membutuhkan perpindahan PV manual untuk sesi extended

Di **Mode Multiple PV** (BARU):
- Bot **merotasi antar multiple PlayerVaults** secara otomatis
- Kapasitas extended = N PVs × items per PV
- Sepenuhnya otomatis untuk sesi fishing marathon

---

## ✅ Kenapa Menggunakan Mode Multiple PV?

### Keuntungan

✅ **Kapasitas AFK Extended**
- 5 PVs = 5x lebih banyak waktu fishing sebelum intervensi manual
- Sempurna untuk sesi overnight atau multi-hari

✅ **Sepenuhnya Otomatis**
- Tidak perlu perpindahan PV manual
- Bot menangani semuanya secara otomatis

✅ **Storage Terorganisir**
- Item terdistribusi di multiple PVs
- Mudah untuk dikelola dan disort nanti

✅ **Konfigurasi Fleksibel**
- Gunakan 2-10 PVs (atau lebih jika server mengizinkan)
- Customize interval rotasi

---

## ⚙️ Konfigurasi

### Setup Dasar

Buka `config.py` dan konfigurasikan:

```python
# Aktifkan Mode Multiple PV
PV_MODE = "multiple"

# Daftar PlayerVaults yang akan digunakan
PV_LIST = [6, 7, 8, 9, 10]

# Ganti ke PV berikutnya setelah X stores
PV_SWITCH_AFTER = 5

# Pengaturan auto-store
AUTO_STORE = True
STORE_INTERVAL = 50
```

### Referensi Konfigurasi

| Setting | Deskripsi | Contoh |
|---------|-----------|--------|
| `PV_MODE` | Harus `"multiple"` untuk mengaktifkan rotasi PV | `"multiple"` |
| `PV_LIST` | Daftar nomor PV untuk dirotasi | `[6, 7, 8, 9, 10]` |
| `PV_SWITCH_AFTER` | Jumlah stores sebelum ganti ke PV berikutnya | `5` |
| `AUTO_STORE` | Harus `True` agar Multiple PV berfungsi | `True` |
| `STORE_INTERVAL` | Minigames antara setiap operasi store | `50` |

---

## 🔄 Cara Kerja Multiple PV

### Logika Rotasi

Bot mengikuti urutan ini:

1. **Mulai** di PV pertama di list (misal `/pv 6`)
2. **Store** item sebanyak `PV_SWITCH_AFTER` kali (misal 5 kali)
3. **Ganti** ke PV berikutnya di list (misal `/pv 7`)
4. **Ulangi** untuk semua PV di list
5. **Loop** kembali ke PV pertama saat mencapai akhir

### Contoh Timeline

**Konfigurasi:**
```python
PV_LIST = [6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 5
```

**Yang Terjadi:**

| Store # | PlayerVault | Status |
|---------|-------------|--------|
| 1-5 | `/pv 6` | Storing ke PV 6... |
| 6-10 | `/pv 7` | 🔀 Switching to /pv 7 |
| 11-15 | `/pv 8` | 🔀 Switching to /pv 8 |
| 16-20 | `/pv 9` | 🔀 Switching to /pv 9 |
| 21-25 | `/pv 10` | 🔀 Switching to /pv 10 |
| 26-30 | `/pv 6` | 🔄 Cycle complete! Kembali ke /pv 6 |

---

## 💡 Menghitung Kapasitas

### Formula

```
Total Stores = Jumlah PVs × PV_SWITCH_AFTER
```

### Contoh

**Setup 1: Rotasi Cepat**
```python
PV_LIST = [6, 7, 8]
PV_SWITCH_AFTER = 3
```
- Kapasitas: **3 PVs × 3 stores = 9 stores sebelum loop**
- Bagus untuk: Sesi pendek, testing cepat

**Setup 2: Seimbang**
```python
PV_LIST = [6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 5
```
- Kapasitas: **5 PVs × 5 stores = 25 stores sebelum loop**
- Bagus untuk: Sesi AFK menengah (2-6 jam)

**Setup 3: Kapasitas Maksimum**
```python
PV_LIST = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 10
```
- Kapasitas: **10 PVs × 10 stores = 100 stores sebelum loop**
- Bagus untuk: Sesi overnight/marathon

---

## 📊 Membaca Output Console

### Pesan Status

**Saat Operasi Store:**
```
📦 Auto-store inventory ke /pv 6 (#3/5)...
✅ Inventory tersimpan! Kembali mancing...
```
- Menampilkan nomor PV saat ini
- Menampilkan progress: store ke-3 dari 5

**Saat Ganti PV:**
```
🔀 Switching to /pv 7
```
- Menandakan bot pindah ke PV berikutnya di list

**Saat Loop:**
```
🔄 Cycle complete! Kembali ke /pv 6
```
- Menandakan bot menyelesaikan rotasi penuh dan restart

### Ringkasan Session

Di akhir session:
```
📊 SESSION SUMMARY
🎣 Minigames: 500
📦 Auto-stores: 25 (every 50 minigames)
🔀 PV switches: 4
📍 Current PV: /pv 10 (5/5)
```

- **PV switches:** Berapa kali bot rotasi ke PV berikutnya
- **Current PV:** PV mana yang sedang digunakan bot
- **Progress:** `(5/5)` artinya 5 stores selesai, akan ganti di store berikutnya

---

## 🎯 Use Cases & Rekomendasi

### AFK Pendek (1-2 jam)
**Rekomendasi:** Gunakan **Mode Single**
```python
PV_MODE = "single"
PV_NUMBER = 6
```
- Setup lebih simple
- Kapasitas cukup

### AFK Menengah (2-6 jam)
**Rekomendasi:** Gunakan **Mode Multiple** dengan 3-5 PVs
```python
PV_MODE = "multiple"
PV_LIST = [6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 5
```
- Balance yang baik antara kapasitas dan kesederhanaan
- 25 stores sebelum loop

### AFK Panjang (6-12 jam)
**Rekomendasi:** Gunakan **Mode Multiple** dengan 5-10 PVs
```python
PV_MODE = "multiple"
PV_LIST = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 8
```
- Kapasitas extended
- 80 stores sebelum loop

### AFK Overnight (12+ jam)
**Rekomendasi:** Gunakan **Mode Multiple** dengan maksimum PVs
```python
PV_MODE = "multiple"
PV_LIST = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 10
```
- Kapasitas maksimum
- 100 stores sebelum loop

---

## ⚠️ Catatan Penting

### Persyaratan

- ✅ Kamu harus punya **akses ke semua PVs** di `PV_LIST`
- ✅ Server harus support command PlayerVault
- ✅ `AUTO_STORE` harus diaktifkan

### Keterbatasan

- ❌ Bot **tidak mendeteksi** kapan PV penuh
- ❌ Bot akan loop dan **overwrite** item jika semua PVs penuh
- ❌ Bot tidak bisa skip PV yang penuh (direncanakan untuk update masa depan)

### Best Practices

- Mulai dengan **lebih sedikit PVs** dan test dulu
- Gunakan `STORE_INTERVAL = 1` untuk testing
- Pastikan semua PVs **kosong atau ada space**
- Monitor beberapa rotasi pertama untuk verifikasi perilaku yang benar

---

## 🔧 Troubleshooting

### PV tidak ganti

**Gejala:**
- Bot terus menggunakan PV yang sama
- Tidak ada pesan "🔀 Switching to..."

**Solusi:**
1. Verifikasi `PV_MODE = "multiple"` (bukan "single")
2. Cek nilai `PV_SWITCH_AFTER` reasonable (2-10)
3. Pastikan `AUTO_STORE = True`
4. Cek console untuk pesan error

### PV yang salah digunakan

**Gejala:**
- Bot menggunakan PV yang tidak ada di list
- Ganti ke nomor PV yang tidak terduga

**Solusi:**
1. Verifikasi syntax `PV_LIST` benar: `[6, 7, 8]`
2. Pastikan tidak ada typo di nomor PV
3. Restart bot setelah perubahan config

### "Access denied" atau error PV

**Gejala:**
- Pesan error di console
- Bot berhenti saat perpindahan PV

**Solusi:**
1. Verifikasi kamu punya akses ke semua PVs di list
2. Test setiap PV secara manual: `/pv 6`, `/pv 7`, dll.
3. Hapus PVs yang tidak bisa diakses dari list

### Bot loop terlalu cepat

**Gejala:**
- Mencapai akhir daftar PV terlalu cepat
- Overwrite item di PVs

**Solusi:**
1. Naikkan nilai `PV_SWITCH_AFTER` (coba 8-10)
2. Tambahkan lebih banyak PVs ke `PV_LIST`
3. Naikkan `STORE_INTERVAL` untuk mengurangi total stores

---

## 📌 Quick Start

### Step 1: Edit config.py
```python
PV_MODE = "multiple"
PV_LIST = [6, 7, 8, 9, 10]
PV_SWITCH_AFTER = 5
```

### Step 2: Test Konfigurasi
```python
STORE_INTERVAL = 1  # Mode test
```

### Step 3: Jalankan Bot
- Perhatikan beberapa stores pertama
- Verifikasi PV ganti dengan benar
- Cek pesan console

### Step 4: Mode Production
```python
STORE_INTERVAL = 50  # Kembali normal
```

---

## 🧠 Ringkasan Cepat

| Aspek | Detail |
|-------|--------|
| **Tujuan** | Auto-rotasi antar multiple PVs |
| **Kapasitas** | PVs × Switches = Total stores |
| **Min PVs** | 2 (tapi mode single lebih baik) |
| **Max PVs** | Batas server (biasanya 10-20) |
| **Terbaik untuk** | Sesi AFK panjang (6+ jam) |
| **Perilaku loop** | Auto-loop ke PV pertama |

---

## ❓ FAQ

**Q: Bisa pakai nomor PV yang tidak berurutan?**  
A: Bisa! `PV_LIST = [1, 5, 9, 15]` valid.

**Q: Apa yang terjadi jika semua PVs penuh?**  
A: Bot loop kembali ke PV pertama dan mulai overwrite.

**Q: Bisa ubah PV_LIST saat bot berjalan?**  
A: Tidak. Stop bot, edit config, restart bot.

**Q: Apakah bot mendeteksi PV yang penuh?**  
A: Belum saat ini. Direncanakan untuk update masa depan.

**Q: Bisa mix single dan multiple mode?**  
A: Tidak. Pilih satu mode di config.

**Q: Berapa banyak PVs yang harus digunakan?**  
A: Tergantung panjang session. Lihat section "Use Cases" di atas.

---

## 📚 Panduan Terkait

- **[Auto Store Guide](Auto-Store-Guide-ID)** - Setup auto-store umum
- **[How To Use](How-To-Use-ID)** - Panduan penggunaan bot
- **[Calibration Notes](Calibration-Notes)** - Setup koordinat

---

**Versi 1.1.0 | Februari 2026**