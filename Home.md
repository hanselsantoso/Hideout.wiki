# 🥏 Turney — HIDEOUT Wiki

Selamat datang! Ini dokumentasi lengkap untuk menjalankan **Turney** — aplikasi
turnamen Beyblade X multiplatform (Flutter Web + Firebase serverless).

**Repo:** https://github.com/hanselsantoso/Hideout

---

## 📚 Daftar Isi

| Halaman | Isi |
|---|---|
| [[Home]] | Anda di sini — peta wiki |
| [[Getting-Started]] | Quickstart: clone, jalankan, hubungkan Firebase |
| [[Firebase-Setup]] | Setup project Firebase lengkap (Auth/Firestore/Storage) |
| [[Deployment]] | Deploy backend + hosting: rules, indexes, functions, secrets |
| [[Payment-Xendit]] | API key, webhook, QRIS, payout, sandbox → produksi |
| [[Security-Roles]] | Model role, panitia (staff), larangan rules, ELO server-side |
| [[Testing]] | Unit test, rules test, smoke test, checklist uji manual |
| [[Troubleshooting]] | Masalah umum & solusi |

---

## Ringkasan Cepat

1. `flutter pub get`
2. Hubungkan Firebase (lihat [[Firebase-Setup]])
3. `firebase deploy --only firestore:rules,firestore:indexes,functions`
4. `firebase functions:secrets:set XENDIT_SECRET_KEY XENDIT_WEBHOOK_TOKEN`
5. `flutter build web && firebase deploy --only hosting`

Semua API key (pembayaran & lainnya) **diisi sendiri** oleh pengguna masing-masing —
repo ini tidak menyimpan kunci siapa pun.

## Fitur Utama

- 🏆 Turnamen: wizard bertahap, bracket (RR → DE), arena, **entry GRATIS** atau berbayar
- 💳 Pembayaran QRIS Xendit (auto-check status) + payout ke ketua komunitas
- ⚖️ **ELO server-side** (idempotent, anti-manipulasi, ter-audit)
- 🧑‍⚖️ Panel juri: absen hari-H → verifikasi deck → input skor
- 🎫 Panitia: Registration Desk (MARK PAID ter-audit, CHECK-IN, WALK OUT)
- 🛡️ Super admin: approval komunitas, kelola role, payout queue
