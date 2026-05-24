# Generator Struk Pertamina

Generator struk pembelian BBM Pertamina yang dapat dimodifikasi sesuai kebutuhan. Dioptimalkan untuk printer thermal PAX A920 Pro dan VX990.

## 📋 Fitur

- ✅ Layout identik dengan struk Pertamina asli
- ✅ Font Courier New monospace (sesuai printer thermal)
- ✅ Logo Pertamina (60% lebar struk)
- ✅ Field yang dapat dimodifikasi:
  - Shift (1, 2, 3)
  - No. Transaksi
  - Tanggal & Waktu (dengan detik)
  - Pulau/Pompa
  - Jenis BBM (Pertalite, Pertamax, Pertamax Turbo, Dexlite, Pertamina Dex)
  - Harga/Liter
  - Total Harga
  - Operator
  - ID SPBU
  - Nama SPBU
  - Alamat SPBU

## 🔢 Perhitungan Otomatis

- **Volume** = Total Harga ÷ Harga/Liter (3 desimal)
- **Cash** = Total Harga (otomatis mengikuti)

## 🖨️ Spesifikasi Printer

- **Target Device**: PAX A920 Pro, VX990 (EDC Machine)
- **Lebar Kertas**: 57-58mm (thermal paper)
- **Font**: Courier New (monospace)
- **Ukuran Font**: 11px (body), 14px (ID), 10px (footer)

## 🎯 Fitur Baru

- ✅ **Save to PDF** - Export struk ke PDF dengan ukuran 58mm
- ✅ **Optimized untuk EDC** - Layout disesuaikan untuk printer thermal 57-58mm
- ✅ **Auto Filename** - PDF tersimpan dengan nama: `Struk_[NoTrans]_[Tanggal].pdf`

## 📁 File yang Diperlukan

1. `struk_generator.html` - File utama generator
2. `pertamina_logo.png` - Logo Pertamina (**WAJIB** - lihat LOGO_PLACEHOLDER.md)
3. `index.html` - Redirect file (untuk GitHub Pages)
4. `README.md` - Dokumentasi ini
5. `README_DEPLOYMENT.md` - Panduan deployment
6. `CARA_SAVE_PDF.md` - Panduan save to PDF

## 🌐 GitHub Pages Deployment

Lihat file `README_DEPLOYMENT.md` untuk panduan lengkap deploy ke GitHub Pages.

**Quick Start:**
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/USERNAME/REPO_NAME.git
git push -u origin main
```

Lalu enable GitHub Pages di Settings → Pages → Source: main branch

## 🚀 Cara Menggunakan

1. **Simpan logo Pertamina**
   - Simpan gambar logo sebagai `pertamina_logo.png` di folder yang sama dengan `struk_generator.html`
   - Atau edit nama file di baris: `<img src="pertamina_logo.png"` sesuai nama file logo Anda

2. **Buka file HTML**
   - Double-click `struk_generator.html` atau buka di browser

3. **Isi form**
   - Semua field sudah terisi dengan contoh data
   - Ubah sesuai kebutuhan transaksi

4. **Generate struk**
   - Struk akan otomatis ter-update saat Anda mengetik (real-time)
   - Atau klik tombol "Generate Struk"

5. **Print atau Save**
   - Klik tombol "Print Struk" untuk mencetak langsung
   - Klik tombol "Save to PDF" untuk export ke PDF
   - Atau gunakan Ctrl+P / Cmd+P

## 💾 Save to PDF

Tombol "Save to PDF" akan membuka dialog print browser:

1. Klik **"Save to PDF"**
2. Browser akan membuka print dialog
3. Pilih destination: **"Save as PDF"**
4. Atur settings:
   - Paper size: Custom (58mm x auto)
   - Margins: None
   - Background graphics: ON
5. Klik **"Save"**
6. File PDF akan ter-download

**Panduan lengkap**: Lihat file `CARA_SAVE_PDF.md`

**Format filename**: `Struk_[NoTrans]_[Tanggal].pdf`  
**Contoh**: `Struk_2845973_20260511.pdf`

## 📝 Contoh Data Default

```
ID SPBU: 24353148
Nama: SPBU PT. ANUGERAH LESTARI
Alamat: JL. TERUSAN RYACUDU
Shift: 1
No. Trans: 2845973
Tanggal: 11/05/2026
Waktu: 07:37:22
Pulau/Pompa: 15
Produk: PERTAMAX
Harga/Liter: Rp. 12.600
Total Harga: Rp. 35.000
Volume: 2.780 L
Operator: ALDI
```

## 🎨 Tampilan

- **Form Input**: Panel kiri dengan background gradient ungu
- **Preview Struk**: Panel kanan menampilkan struk real-time
- **Responsive**: Otomatis menyesuaikan layar

## 🖨️ Tips Print

- Untuk hasil terbaik, gunakan printer thermal EDC (PAX A920 Pro / VX990)
- Pastikan ukuran kertas 57-58mm
- Gunakan mode "Fit to page" saat print dari browser
- Untuk EDC, transfer PDF ke device dan print menggunakan aplikasi bawaan
- Atau gunakan fitur "Save to PDF" lalu transfer ke EDC untuk print

## 📱 Kompatibilitas

- ✅ Chrome / Edge (Recommended untuk Save to PDF)
- ✅ Firefox
- ✅ Safari
- ✅ Mobile browsers (Android & iOS)
- ✅ **Tidak perlu koneksi internet** (semua file lokal)
- ✅ **Bisa di-deploy ke GitHub Pages**

## 🔧 Kustomisasi

### Mengubah Logo
Edit baris ini di HTML:
```html
<img src="pertamina_logo.png" alt="PERTAMINA" class="pertamina-logo">
```

### Mengubah Ukuran Logo
Edit CSS:
```css
.pertamina-logo {
    width: 60%; /* Ubah persentase sesuai kebutuhan */
}
```

### Mengubah Font Size
Edit CSS:
```css
.receipt {
    font-size: 14px; /* Ubah ukuran font */
}
```

## 📄 Lisensi

File ini dibuat untuk keperluan internal dan edukasi.

## 🆘 Troubleshooting

**Logo tidak muncul?**
- Pastikan file logo ada di folder yang sama
- Periksa nama file logo sesuai dengan yang di HTML
- Coba gunakan path lengkap: `<img src="./pertamina_logo.png"`

**Struk tidak ter-update?**
- Refresh browser (F5)
- Periksa console browser untuk error (F12)

**Print tidak sesuai?**
- Gunakan mode landscape/portrait yang sesuai
- Atur margin ke minimum
- Gunakan "Print background graphics"
- Atau gunakan fitur "Save to PDF" sebagai alternatif

**PDF tidak ter-download?**
- Pastikan browser allow print dialog
- Coba browser lain (Chrome recommended)
- Check browser settings allow "Save as PDF"
- Lihat panduan lengkap di `CARA_SAVE_PDF.md`

**Deploy ke GitHub Pages gagal?**
- Pastikan repository public (atau GitHub Pro untuk private)
- Check file `pertamina_logo.png` sudah di-push
- Tunggu 1-2 menit setelah enable Pages
- Lihat panduan lengkap di `README_DEPLOYMENT.md`

---

**Versi**: 2.0  
**Terakhir diupdate**: 2026  
**Status**: ✅ Locked - Layout sudah sama persis dengan struk asli  
**Update**: ✅ Optimized untuk EDC 57-58mm + Save to PDF feature
