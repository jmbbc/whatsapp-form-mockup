# Panduan Backend Google Sheets (Apps Script)

Gunakan langkah ini bila anda mahu aktifkan simpanan data sebenar ke Google Sheets sebelum redirect ke WhatsApp.

## 1) Sediakan Google Sheet

1. Cipta satu Google Sheet baru.
2. Nama sheet (tab) disyorkan: `Pendaftaran`.

## 2) Buka Apps Script

1. Dalam Google Sheet, klik Extensions > Apps Script.
2. Padam kod default.
3. Tampal kod ini dalam fail `Code.gs`:

```javascript
const SHEET_NAME = "Pendaftaran";
const RESERVED_KEYS = {
  action: true,
  company: true
};

function doGet(e) {
  const action = String((e && e.parameter && e.parameter.action) || "").toLowerCase();
  if (action === "health") {
    return json_({ ok: true, service: "apps-script", now: new Date().toISOString() });
  }
  return json_({ ok: false, error: "Gunakan POST untuk hantar data." });
}

function doPost(e) {
  const lock = LockService.getScriptLock();
  lock.waitLock(5000);

  try {
    const p = (e && e.parameter) ? e.parameter : {};
    const action = String(p.action || "create").toLowerCase();
    if (action !== "create") {
      return json_({ ok: false, error: "Action tidak sah." });
    }

    // Honeypot field: bot biasanya isi medan ini.
    const company = clean_(p.company, 100);
    if (company) {
      return json_({ ok: true });
    }

    const submitted = {};
    for (const key in p) {
      if (!Object.prototype.hasOwnProperty.call(p, key) || RESERVED_KEYS[key]) {
        continue;
      }
      submitted[key] = clean_(p[key], 500);
    }

    const keys = Object.keys(submitted);
    if (!keys.length) {
      return json_({ ok: false, error: "Tiada data borang diterima." });
    }

    // Validasi ringkas untuk waNumber jika medan itu wujud.
    if (submitted.waNumber) {
      const waDigits = submitted.waNumber.replace(/[^\d+]/g, "");
      if (waDigits.length < 8) {
        return json_({ ok: false, error: "Nombor WhatsApp tidak sah." });
      }

      // Had ringkas: 1 penghantaran / 30 saat per nombor.
      const cache = CacheService.getScriptCache();
      const rateKey = "rate:" + waDigits;
      if (cache.get(rateKey)) {
        return json_({ ok: false, error: "Tunggu 30 saat sebelum cuba lagi." });
      }
      cache.put(rateKey, "1", 30);
    }

    const sheet = getSheet_();
    const headers = ensureHeaders_(sheet, keys);
    const row = buildRow_(headers, submitted);
    sheet.appendRow(row);

    return json_({ ok: true });
  } catch (error) {
    return json_({ ok: false, error: String(error) });
  } finally {
    lock.releaseLock();
  }
}

function getSheet_() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  let sheet = ss.getSheetByName(SHEET_NAME);
  if (!sheet) {
    sheet = ss.insertSheet(SHEET_NAME);
    sheet.appendRow(["createdAt"]);
  }
  return sheet;
}

function ensureHeaders_(sheet, keys) {
  const columnCount = Math.max(sheet.getLastColumn(), 1);
  let headers = sheet.getRange(1, 1, 1, columnCount).getValues()[0];
  headers = headers.map(function (h) { return String(h || "").trim(); });

  if (!headers[0]) {
    headers[0] = "createdAt";
  }

  let hasChange = false;
  for (let i = 0; i < keys.length; i += 1) {
    const key = keys[i];
    if (headers.indexOf(key) === -1) {
      headers.push(key);
      hasChange = true;
    }
  }

  if (hasChange) {
    sheet.getRange(1, 1, 1, headers.length).setValues([headers]);
  }

  return headers;
}

function buildRow_(headers, submitted) {
  const row = new Array(headers.length).fill("");
  row[0] = new Date().toISOString();

  for (let i = 1; i < headers.length; i += 1) {
    const key = headers[i];
    row[i] = Object.prototype.hasOwnProperty.call(submitted, key) ? submitted[key] : "";
  }

  return row;
}

function clean_(value, maxLen) {
  const cleaned = String(value || "").trim().replace(/\s+/g, " ");
  return cleaned.slice(0, maxLen || 200);
}

function json_(payload) {
  return ContentService
    .createTextOutput(JSON.stringify(payload))
    .setMimeType(ContentService.MimeType.JSON);
}
```

## 3) Deploy Apps Script

1. Klik Deploy > New deployment.
2. Type: Web app.
3. Execute as: Me.
4. Who has access: Anyone.
5. Klik Deploy.
6. Salin URL Web App yang berakhir dengan `/exec`.

## 4) Sambung dengan frontend dinamik

1. Buka fail `form-config.json`.
2. Set `meta.submitMode` kepada `apps-script`.
3. Isi `meta.appsScriptUrl` dengan URL `/exec` tadi.
4. Pastikan `meta.whatsappGroupLink` sudah diisi dengan link group sebenar.

## 5) Ujian

1. Buka borang.
2. Hantar satu data ujian.
3. Semak data masuk dalam Google Sheet.
4. Lepas berjaya simpan, pengguna akan redirect ke WhatsApp.

## Troubleshoot ringkas

- Jika data tidak masuk: semak deployment Apps Script dan akses "Anyone".
- Jika mesej ralat sambungan: semak `meta.appsScriptUrl` dalam `form-config.json`.
- Jika lajur baru tidak muncul: pastikan `key` medan dalam `fields` tidak kosong atau bertindih.
