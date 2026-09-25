# 🔧 Troubleshooting

Masalah umum & solusi cepat.

---

## Aplikasi terbuka tapi data tidak muncul

**Gejala:** halaman publik terbuka, semua data kosong / "SESSION ERROR".
**Penyebab:** build tanpa `--dart-define` Firebase (config kosong).
**Solusi:** lihat [[Getting-Started]] — pasang semua dart-define atau jalankan `flutterfire configure`.

## Firestore: "The query requires an index"

**Gejala:** banner error di My Tournaments / My Matches / jadwal juri.
**Solusi:** deploy index yang sudah disediakan:

```bash
firebase deploy --only firestore:indexes
```

Index butuh beberapa menit ter-build di Google Cloud (biasanya < 5 menit).

## Rules: "PERMISSION_DENIED"

- Cek role akun di **super admin → Users & Roles** atau Firestore console
- Rules lokal vs live bisa beda — deploy: `firebase deploy --only firestore:rules`
- Jalankan `npm run test:rules` untuk memastikan scenario

## Functions tidak terpanggil / callable error `not-found`

- Functions belum di-deploy: `firebase deploy --only functions`
- Nama fungsi case-sensitive — cek `functions/src/index.ts` export

## Webhook Xendit tidak masuk

1. Cek 3 URL webhook terdaftar di dashboard Xendit (lihat [[Payment-Xendit]])
2. Callback token Xendit = `XENDIT_WEBHOOK_TOKEN` secret (harus sama)
3. Log: `firebase functions:log` atau console → Functions → Logs

## Emulator rules test: "Java not found"

Emulator Firestore butuh Java. macOS: pakai JBR Android Studio sebagai
`JAVA_HOME` (lihat [[Testing]]).

## QRIS dibuat tapi status tidak berubah

1. Tunggu auto-check (10 detik) atau tekan **CHECK PAYMENT STATUS**
2. Sandbox Xendit: bayar via wallet sandbox yang didukung (lihat dashboard Xendit)
3. Jika expired → buat ulang QRIS (server menolak kode lama)

## Hosting 404 setelah deploy

- Domain custom: tunggu DNS/SSL provisioning (hingga 24 jam)
- Kamu pernah `hosting:disable` → deploy ulang untuk mengaktifkan:
  `firebase deploy --only hosting`

## Java/node versi

- Node.js **20** (sesuai `functions/package.json` engines)
- Flutter stable terbaru; `flutter pub get` sebelum build
