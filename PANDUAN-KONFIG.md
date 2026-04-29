# Panduan Ubah Borang (Tanpa Ubah JS)

Semua tetapan borang berada dalam fail `form-config.json`.

## 1) Struktur asas

```json
{
  "meta": { ... },
  "fields": [ ... ]
}
```

## 2) Bahagian `meta`

- `title`: Tajuk borang.
- `subtitle`: Penerangan ringkas di bawah tajuk.
- `submitButtonText`: Teks butang hantar.
- `successMessage`: Mesej selepas submit berjaya.
- `manualLinkLabel`: Label pautan fallback ke WhatsApp.
- `note`: Nota kecil di bawah borang.
- `whatsappGroupLink`: URL jemputan kumpulan WhatsApp.
- `redirectDelayMs`: Tempoh (ms) sebelum redirect.
- `submitMode`: `mock` atau `apps-script`.
- `appsScriptUrl`: URL backend Apps Script (`/exec`) jika guna mode `apps-script`.

## 3) Bahagian `fields`

Setiap medan dalam array `fields` boleh ada property ini:

- `key`: Nama unik medan (wajib).
- `label`: Label paparan (wajib).
- `type`: `text`, `tel`, `email`, `number`, `date`, `textarea`, `select`.
- `placeholder`: Contoh input.
- `required`: `true` atau `false`.
- `order`: Susunan medan.
- `active`: `false` untuk sembunyikan medan tanpa delete.
- `autocomplete`: Contoh `name`, `tel`, `email`.
- `inputmode`: Contoh `tel`, `numeric`.
- `maxLength`: Had aksara.
- `pattern`: Regex validasi (optional).
- `errorMessage`: Mesej error custom.
- `validationType`: Guna `whatsapp` untuk semakan nombor WhatsApp.
- `options`: Untuk `select` (string atau objek `{ "label": "...", "value": "..." }`).

## 4) Contoh tambah medan baru

Contoh tambah medan email:

```json
{
  "key": "email",
  "label": "Emel",
  "type": "email",
  "placeholder": "nama@email.com",
  "required": false,
  "order": 4,
  "autocomplete": "email"
}
```

## 5) Contoh buang medan

Jika mahu sembunyikan sahaja (tanpa padam):

```json
{
  "key": "houseUnit",
  "active": false
}
```

Atau padam terus objek medan dari array `fields`.

## 6) Bila mahu aktifkan backend

1. Set `submitMode` kepada `apps-script`.
2. Isi `appsScriptUrl` dengan URL `/exec`.
3. Ikut langkah dalam `PANDUAN-BACKEND.md`.

## 7) Tip operasi

- Ubah satu perkara pada satu masa, kemudian test.
- Kekalkan nilai `key` yang konsisten untuk elak data bercampur.
- Jika borang kosong, semak sama ada semua field `active` diset `false`.
