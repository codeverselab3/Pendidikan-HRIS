# Pendidikan-HRIS

Sistem HRIS (Human Resource Information System) untuk lingkungan sekolah/pendidikan.

## Struktur Proyek

Repositori ini menggunakan struktur monorepo:

```
Pendidikan-HRIS/
├── backend/   # API server menggunakan NestJS (TypeScript)
└── mobile/    # Aplikasi mobile menggunakan Flutter (Dart)
```

## Backend (NestJS)

```bash
cd backend
npm install
npm run start:dev
```

Server berjalan di `http://localhost:3000` secara default.

Perintah lain yang tersedia:

```bash
npm run build       # Build ke folder dist
npm run start:prod  # Menjalankan hasil build
npm run test        # Unit test
npm run lint        # Lint dan perbaikan otomatis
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

- [x] Kerangka backend NestJS
- [x] Kerangka aplikasi Flutter
- [ ] Modul HRIS (autentikasi, data pegawai, absensi, cuti, penggajian, dan lain-lain)
- [ ] Integrasi database
- [ ] Integrasi API backend dengan aplikasi mobile
