# 🖼️ Logo Pertamina

## ⚠️ PENTING

File `pertamina_logo.png` **WAJIB** ada di folder yang sama dengan `struk_generator.html`

## 📥 Cara Mendapatkan Logo

### Opsi 1: Download dari Internet
1. Cari "Pertamina logo PNG" di Google Images
2. Download logo dengan background transparan
3. Rename file menjadi `pertamina_logo.png`
4. Simpan di folder yang sama dengan `struk_generator.html`

### Opsi 2: Dari Struk Asli
1. Scan atau foto struk Pertamina asli
2. Crop bagian logo saja
3. Hapus background (gunakan remove.bg atau Photoshop)
4. Save sebagai PNG
5. Rename menjadi `pertamina_logo.png`

### Opsi 3: Buat Sendiri (SVG)
Jika tidak punya logo, buat file `pertamina_logo.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 100">
  <!-- Top parallelogram -->
  <path d="M 50 10 L 85 10 L 75 35 L 40 35 Z" fill="#000"/>
  <!-- Bottom left parallelogram -->
  <path d="M 30 40 L 65 40 L 55 65 L 20 65 Z" fill="#000"/>
  <!-- Bottom right parallelogram -->
  <path d="M 60 40 L 95 40 L 85 65 L 50 65 Z" fill="#000"/>
  <!-- PERTAMINA text -->
  <text x="115" y="55" font-family="Arial, sans-serif" font-size="38" font-weight="900" fill="#000">PERTAMINA</text>
</svg>
```

Lalu ubah di HTML:
```html
<img src="pertamina_logo.svg" alt="PERTAMINA" class="pertamina-logo">
```

## 📐 Spesifikasi Logo

- **Format**: PNG atau SVG (PNG recommended)
- **Background**: Transparan
- **Ukuran**: Min 500px width (untuk kualitas bagus)
- **Aspect Ratio**: Landscape (lebih lebar dari tinggi)
- **File Size**: Max 500KB

## 🔧 Jika Nama File Berbeda

Edit di `struk_generator.html` baris ~290:

```html
<!-- Ganti 'pertamina_logo.png' dengan nama file Anda -->
<img src="pertamina_logo.png" alt="PERTAMINA" class="pertamina-logo">
```

Contoh jika file bernama `logo.jpg`:
```html
<img src="logo.jpg" alt="PERTAMINA" class="pertamina-logo">
```

## 🎨 Ukuran Logo di Struk

Default: 55% dari lebar struk

Untuk mengubah, edit CSS di `struk_generator.html`:

```css
.pertamina-logo {
    width: 55%; /* Ubah persentase ini */
    height: auto;
    margin: 0 auto 6px;
    display: block;
}
```

## ✅ Checklist

- [ ] Logo file sudah ada
- [ ] Format PNG atau SVG
- [ ] Background transparan
- [ ] Nama file: `pertamina_logo.png`
- [ ] Lokasi: Folder yang sama dengan HTML
- [ ] Test di browser (logo muncul)

---

**Catatan**: Logo Pertamina adalah trademark PT Pertamina (Persero). Gunakan hanya untuk keperluan yang sah.
