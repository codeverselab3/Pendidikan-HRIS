# Pendidikan-HRIS

Sistem HRIS (Human Resource Information System) untuk lingkungan sekolah/pendidikan.

## Struktur Proyek

Repositori ini menggunakan struktur monorepo:

```
Pendidikan-HRIS/
├── frontend/  # Aplikasi web menggunakan Next.js (TypeScript)
└── mobile/    # Aplikasi mobile menggunakan Flutter (Dart)
```

## Frontend (Next.js)

```bash
cd frontend
npm install
npm run dev
```

Aplikasi berjalan di `http://localhost:3000` secara default.

Perintah lain yang tersedia:

```bash
npm run build  # Build untuk produksi
npm start      # Menjalankan hasil build
npm run lint   # Memeriksa kode dengan ESLint
```

## Mobile (Flutter)

```bash
cd mobile
flutter pub get
flutter run
```

Perintah lain yang tersedia:

```bash
flutter analyze   # Analisis kode Dart
flutter test      # Menjalankan test
flutter build apk # Build aplikasi Android
```

## Status Pengembangan

- [x] Kerangka frontend Next.js
- [x] Kerangka aplikasi Flutter
- [ ] Modul HRIS (autentikasi, data pegawai, absensi, cuti, penggajian, dan lain-lain)
- [ ] Integrasi database
- [ ] Integrasi API dengan aplikasi mobile
