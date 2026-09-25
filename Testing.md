# 🧪 Pengujian

Semua lapisan punya pengujian — jalankan sebelum deploy.

---

## 1. Analisis Statik & Unit Test

```bash
flutter analyze --no-fatal-infos   # target: No issues found
flutter test                       # route access test + firestore paths test
```

## 2. Firestore Rules Test (21 test)

```bash
npm run test:rules
```

- Butuh **Java** (emulator Firestore berbasis Java). Di macOS tanpa Java,
  pakai JBR Android Studio:
  `export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"`
- Mencakup: RBAC, self-escalation, panitia, juri (absen/standings), payout,
  blocker statistik ELO, approval komunitas.
- Sumber test: `test/firestore_rules_test.cjs` — silakan tambah scenario baru.

## 3. Build Backend

```bash
npm --prefix functions run build   # TypeScript compile
npm --prefix functions run lint
```

## 4. Checklist Uji Manual

[[Testing-checklist]] — uji semua halaman & alur per role
(publik → auth → pemain → turnamen gratis → alur komunitas → juri → super admin).

## 5. Smoke Test Live (opsional)

```bash
export FIREBASE_PROJECT_ID=xxx FIREBASE_WEB_API_KEY=xxx
node tooling/verify_demo_accounts.cjs   # cek akun demo
npm run smoke:xendit                    # sandbox Xendit (butuh konfigurasi)
```

## Praktik yang Dipertahankan CI-friendly

- `flutter analyze` **harus** 0 error/warning sebelum push
- Rules diubah → wajib jalankan `npm run test:rules`
- Perubahan query collectionGroup → perbarui `firestore.indexes.json`
