# Borang WhatsApp (Dynamic Config)

Projek ini ialah borang satu halaman yang boleh diubah pada masa depan tanpa ubah logik JavaScript utama.

Aliran semasa:

1. Pengguna isi borang.
2. Pengguna tekan hantar.
3. Pengguna lihat mesej berjaya.
4. Pengguna dialihkan ke jemputan kumpulan WhatsApp.

## Fail utama

1. `index.html` - UI dan enjin borang dinamik.
2. `form-config.json` - konfigurasi medan dan teks paparan.
3. `PANDUAN-KONFIG.md` - panduan tambah/buang medan.
4. `PANDUAN-BACKEND.md` - panduan sambung ke Google Sheets (optional).

## Ubah borang tanpa sentuh kod JS

1. Buka `form-config.json`.
2. Tukar `meta.whatsappGroupLink` kepada pautan sebenar.
3. Tambah atau buang item dalam `fields`.

## Mod submit

Dalam `form-config.json`:

1. `submitMode: "mock"` untuk demo tanpa backend.
2. `submitMode: "apps-script"` untuk simpan ke Google Sheets dahulu.
3. Isi `appsScriptUrl` bila backend sudah siap.

## Jalankan lokal

Anda boleh terus buka `index.html` dalam browser.

## Publish ke GitHub Pages

1. Cipta repository GitHub baru.
2. Upload semua fail dalam folder ini.
3. Buka Settings > Pages.
4. Pilih Deploy from branch.
5. Pilih branch utama dan folder root.
6. Simpan dan buka URL GitHub Pages anda.
