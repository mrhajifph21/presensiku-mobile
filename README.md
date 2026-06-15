# 📱 PresensIKu — Mobile App
> Proyek Akhir Magang CCIT | Flutter

Aplikasi mobile untuk karyawan melakukan **presensi digital** dengan verifikasi **live selfie** dan **GPS/Geofencing**.  
Dibangun dengan **Flutter** menggunakan arsitektur **BLoC + Clean Architecture**.

---

## 🗂️ Struktur Folder

```
presensiku-mobile/
├── lib/
│   ├── core/
│   │   ├── constants/         # URL API, warna, string
│   │   ├── theme/             # AppTheme, warna, typography
│   │   ├── utils/             # Helper: date, format, validasi
│   │   └── network/           # Dio client, interceptor, error handler
│   ├── data/
│   │   ├── models/            # UserModel, AbsensiModel (JSON serializable)
│   │   ├── repositories/      # Implementasi repository
│   │   └── datasources/       # Remote datasource (API calls)
│   ├── domain/
│   │   ├── entities/          # Pure entity class
│   │   └── usecases/          # LoginUseCase, AbsensiUseCase
│   └── presentation/
│       ├── screens/
│       │   ├── auth/          # LoginScreen
│       │   ├── absensi/       # HomeScreen, AbsenMasukScreen, AbsenKeluarScreen
│       │   └── profile/       # ProfileScreen, RiwayatScreen
│       ├── widgets/           # Reusable widget (CameraWidget, MapWidget)
│       └── bloc/              # AuthBloc, AbsensiBloc
├── assets/
│   ├── images/
│   └── icons/
└── test/
```

---

## ⚙️ Tech Stack

| Layer         | Tools                                  |
|---------------|----------------------------------------|
| Framework     | Flutter 3.x (Dart)                    |
| State Mgmt    | flutter_bloc / BLoC pattern           |
| HTTP Client   | Dio + Interceptor                     |
| Kamera        | camera (live selfie, no gallery)      |
| GPS           | geolocator + permission_handler       |
| Peta          | flutter_map / google_maps_flutter     |
| Local Storage | flutter_secure_storage (token)        |

---

## 🚀 Cara Setup

```bash
git clone https://github.com/<username>/presensiku-mobile.git
cd presensiku-mobile

flutter pub get

# Ganti BASE_URL di lib/core/constants/api_constants.dart
flutter run
```

---

## 📱 Fitur Utama

- ✅ Login dengan akun karyawan
- 📸 Absen masuk/keluar via **live selfie** (kamera langsung, no upload foto lama)
- 📍 Validasi **GPS + Geofencing** (harus di radius kantor)
- 📋 Riwayat presensi personal
- 🔒 Token auth tersimpan aman di secure storage

---

## 👤 Developer
**Muhammad Rhaji FPH** — Magang CCIT FTUI @ Padma Soode  
