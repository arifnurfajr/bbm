# Deployment Guide - Generator Struk Pertamina

## 📦 Persiapan File

Pastikan file-file berikut ada di repository:

1. ✅ `struk_generator.html` - File utama generator
2. ✅ `index.html` - Redirect ke struk_generator.html
3. ✅ `pertamina_logo.png` - Logo Pertamina (WAJIB)
4. ✅ `README.md` - Dokumentasi
5. ✅ `.gitignore` - Ignore file yang tidak perlu

## 🚀 Deploy ke GitHub Pages

### Step 1: Push ke GitHub

```bash
# Initialize git (jika belum)
git init

# Add remote repository
git remote add origin https://github.com/USERNAME/REPO_NAME.git

# Add files
git add .

# Commit
git commit -m "Initial commit: Generator Struk Pertamina"

# Push to main branch
git push -u origin main
```

### Step 2: Enable GitHub Pages

1. Buka repository di GitHub
2. Klik **Settings** (tab paling kanan)
3. Scroll ke bagian **Pages** (menu kiri)
4. Di **Source**, pilih:
   - Branch: `main`
   - Folder: `/ (root)`
5. Klik **Save**
6. Tunggu beberapa menit
7. URL akan muncul: `https://USERNAME.github.io/REPO_NAME/`

### Step 3: Akses Website

Buka: `https://USERNAME.github.io/REPO_NAME/`

## 📝 Catatan Penting

### Logo Pertamina

**WAJIB** upload file logo dengan nama `pertamina_logo.png` ke repository!

Jika nama file berbeda, edit di `struk_generator.html`:
```html
<img src="NAMA_FILE_LOGO.png" alt="PERTAMINA" class="pertamina-logo">
```

### Save to PDF

Tombol "Save to PDF" akan membuka dialog print browser:
1. Klik "Save to PDF"
2. Browser akan membuka print dialog
3. Pilih destination: **Save as PDF**
4. Klik **Save**
5. File PDF akan ter-download

**Ukuran PDF**: 58mm x auto (sesuai tinggi konten)

### Custom Domain (Opsional)

Jika ingin menggunakan domain sendiri:
1. Buat file `CNAME` di root repository
2. Isi dengan domain Anda: `struk.example.com`
3. Setting DNS di domain provider:
   - Type: `CNAME`
   - Name: `struk` (atau subdomain lain)
   - Value: `USERNAME.github.io`

## 🔧 Update Website

Setiap kali ada perubahan:

```bash
git add .
git commit -m "Update: deskripsi perubahan"
git push
```

GitHub Pages akan otomatis update dalam 1-2 menit.

## 🌐 Contoh URL

- Main: `https://username.github.io/struk-pertamina/`
- Direct: `https://username.github.io/struk-pertamina/struk_generator.html`

## ⚠️ Troubleshooting

**Logo tidak muncul?**
- Pastikan file `pertamina_logo.png` ada di repository
- Check nama file case-sensitive (huruf besar/kecil)
- Clear browser cache (Ctrl+Shift+R)

**Website tidak update?**
- Tunggu 1-2 menit setelah push
- Clear browser cache
- Check GitHub Actions (tab Actions di repo)

**Save to PDF tidak jalan?**
- Pastikan browser support print to PDF (Chrome, Edge, Firefox)
- Check browser settings allow print
- Coba browser lain

## 📱 Mobile Access

Website bisa diakses dari mobile:
- Buka URL di mobile browser
- Isi form
- Klik "Save to PDF"
- PDF akan ter-download ke device

## 🔒 Private Repository

Jika repository private, GitHub Pages hanya tersedia untuk:
- GitHub Pro
- GitHub Team
- GitHub Enterprise

Untuk free account, repository harus **public**.

## 📊 Analytics (Opsional)

Tambahkan Google Analytics:
1. Buat property di Google Analytics
2. Copy tracking code
3. Paste di `struk_generator.html` sebelum `</head>`

---

**Support**: Jika ada masalah, buka issue di GitHub repository.
