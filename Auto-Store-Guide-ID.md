# 📦 Panduan Auto-Store — SPC-Autofish

[EN](Auto-Store-Guide) | ID


---

Panduan ini menjelaskan cara mengkonfigurasi dan menggunakan fitur **Auto-Store** di **SPC-Autofish v1.1.0**.

Auto-Store dirancang untuk **sesi AFK fishing yang lama**.     
Fitur ini secara otomatis menyimpan item dari inventory Anda ke PlayerVault (`/pv`)    
untuk mencegah inventory penuh.

---

## 🔍 Apa itu Auto-Store?

Selama sesi fishing yang lama, inventory pemain bisa menjadi penuh.     
Ketika ini terjadi:

- Item mungkin hilang
- Automasi fishing mungkin berhenti
- Efisiensi AFK menurun

Fitur **Auto-Store** menyelesaikan masalah ini dengan:
- Membuka PlayerVault secara otomatis
- Memindahkan item dari slot inventory
- Melanjutkan fishing tanpa interaksi user

---

## ✅ Persyaratan

Sebelum mengaktifkan Auto-Store, pastikan:

- Server Anda mendukung **PlayerVault** (`/pv`)
- Anda memiliki permission untuk menggunakan `/pv`
- Resolusi layar & UI scale stabil
- Layout inventory tidak berubah saat bot berjalan

---

## ⚙️ Mengaktifkan Auto-Store

Buka `config.py` dan atur nilai berikut:

```python
AUTO_STORE = True
STORE_INTERVAL = 100
PV_NUMBER = 1
```

### Penjelasan

| Pengaturan | Deskripsi |
|---------|-------------|
| `AUTO_STORE` | Mengaktifkan atau menonaktifkan fitur Auto-Store |
| `STORE_INTERVAL` | Jumlah minigame yang diselesaikan sebelum Auto-Store aktif |
| `PV_NUMBER` | Nomor PlayerVault yang digunakan untuk menyimpan item (biasanya 1–5) |

---

## 🔄 Cara Kerja Auto-Store

Auto-Store **tidak berbasis waktu**.     
Fitur ini aktif setelah jumlah minigame tertentu diselesaikan.

Ketika aktif, bot akan:

1. Menunggu minigame saat ini selesai sepenuhnya
2. Pause sebentar untuk mencegah input ganda
3. Mengetik `/pv {PV_NUMBER}`
4. Membuka inventory PlayerVault
5. Shift+click slot inventory dari kiri ke kanan
6. Menutup inventory
7. Melanjutkan fishing

---

## 🖱️ Posisi Mouse Inventory (PENTING)

Auto-Store menggunakan **posisi mouse**, bukan deteksi item.

⚠️ **Auto-Store hanya mendukung SATU BARIS slot inventory.**

Secara spesifik:
- **Baris atas** dari inventory Pemain
- **BUKAN** slot armor
- **BUKAN** slot crafting
- **BUKAN** hotbar (baris bawah)

---

## 🎯 Slot Mana yang Harus Digunakan?

Anda harus memilih:

**Slot PERTAMA pada BARIS ATAS inventory Pemain (PALING KIRI).**

<img width="344" height="329" alt="SlotInv" src="https://github.com/user-attachments/assets/2bcc6cf8-d0b6-45a5-bcad-79b19498d817" />

Pada gambar di atas:
- **Contoh item:** Scaffolding
- **Target slot:** Scaffolding di paling kiri baris atas inventory

📌 **Slot ini digunakan sebagai titik referensi awal.**

---

## ▶️ Setup yang Direkomendasikan (Mouse-Position.exe)

Metode termudah dan teraman adalah menggunakan utilitas bawaan:

### `Mouse-Position.exe`

#### Langkah demi Langkah

1. Jalankan `Mouse-Position.exe`
2. Buka inventory Minecraft (**E**)
3. Hover mouse Anda di:
   - Baris atas
   - Slot pertama dari kiri
4. Pastikan cursor **berada di tengah** slot
5. Tekan **SPACE** di `Mouse-Position.exe`
6. Copy koordinat **(X, Y)** yang ditampilkan

**Contoh:**
```python
INVENTORY_START_SLOT = (814, 624)
```

---

## ➡️ Logika Slot Kiri-ke-Kanan

Setelah slot awal ditentukan:

```python
SLOT_SPACING = 36
TOTAL_SLOTS = 9
```

Bot akan otomatis mengklik:

- **Slot 1** → `(X, Y)`
- **Slot 2** → `(X + SLOT_SPACING, Y)`
- **Slot 3** → `(X + 2×SLOT_SPACING, Y)`
- ...

Inilah mengapa:
- Slot awal harus **paling kiri**
- Jarak slot harus **akurat**

---

## ⚠️ Jika Slot Tidak Cocok

Ini normal dan biasanya disebabkan oleh:

- Resolusi layar berbeda
- UI scale Minecraft berbeda
- Window di-resize atau dipindah
- Cursor tidak berada di tengah slot

### Solusi

1. Stop bot
2. Jalankan ulang `Mouse-Position.exe`
3. Capture posisi slot lagi
4. Test dengan:
   ```python
   TOTAL_SLOTS = 1
   ```
5. Jika benar, naikkan kembali ke `9`

---

## 🛑 Catatan Penting

- Auto-Store hanya mendukung **SATU BARIS**
- Jangan gunakan slot hotbar
- Jangan ubah resolusi saat bot berjalan
- Kalibrasi ulang jika ganti monitor atau UI scale

---

## 🧠 Ringkasan Cepat

| Item | Deskripsi |
|------|-------------|
| **Target slot** | Baris atas, slot paling kiri inventory Pemain |
| **Arah** | Kiri → Kanan |
| **Tool** | `Mouse-Position.exe` |
| **Dukungan slot** | 1 baris saja |
| **Jika tidak sejajar** | Kalibrasi ulang |

---

## 📌 Best Practice

✅ Mulai dengan `TOTAL_SLOTS = 1`  
✅ Naikkan secara bertahap setelah memastikan akurat  
✅ Hindari overlay atau mod HUD  
✅ Jaga UI scale tetap konsisten  
✅ Jangan resize window Minecraft

---

## ⚠️ Disclaimer

- Perilaku Auto-Store bergantung pada layout layar
- Kalibrasi diperlukan sekali per setup
- Gunakan automasi dengan bijak dan ikuti aturan server