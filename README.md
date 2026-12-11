# PushNotifyApp (React Native Push Notification)

Aplikasi contoh berbasis React Native yang mendemonstrasikan penggunaan **Local Notification**, **Scheduled Notification**, dan **Remote/FCM Push Notification** menggunakan pustaka [`react-native-push-notification`](https://github.com/zo0r/react-native-push-notification).

## Teknologi Utama

- **React**: `17.0.2`
- **React Native**: `0.68.2`
- **react-native-push-notification**: `^8.1.1`

## Fitur

Berdasarkan implementasi di `App.js`, `NotifService.js`, dan `NotificationHandler.js`, aplikasi ini menyediakan fitur berikut:

- **Registrasi Token FCM**: Menampilkan token registrasi perangkat pada kolom input dan indikator status `FCM Configured !` saat registrasi berhasil.
- **Local Notification**: Mengirim notifikasi lokal secara langsung, baik dengan suara default maupun suara kustom (`sample.mp3`).
- **Scheduled Notification**: Menjadwalkan notifikasi lokal untuk muncul dalam 30 detik (dengan atau tanpa suara kustom).
- **Manajemen Notifikasi**:
  - Membatalkan notifikasi terakhir (`cancelNotif`).
  - Membatalkan seluruh notifikasi terjadwal (`cancelAll`).
  - Mencatat daftar notifikasi terjadwal (`getScheduledLocalNotifications`) dan notifikasi terkirim (`getDeliveredNotifications`) ke console.
  - Mengambil notifikasi awal saat aplikasi dibuka dari notifikasi (`popInitialNotification`).
- **Notification Channels (Android)**:
  - Membuat channel default (`default-channel-id` dan `sound-channel-id`) saat inisialisasi.
  - Membuat atau memperbarui custom channel (`custom-channel-id`).
- **Izin Notifikasi**: Mengecek (`checkPermission`), meminta (`requestPermissions`), dan melepas izin (`abandonPermissions`).
- **Aksi Notifikasi**: Menangani tombol aksi (`Yes` / `No`) melalui `NotificationHandler.js`.

## Struktur Proyek

```text
ReactNative-PushNotification/
├── android/
│   └── app/src/main/AndroidManifest.xml   # Konfigurasi izin, receiver, dan service notifikasi Android
├── ios/                                   # Proyek native iOS
├── __tests__/                             # Pengujian Jest
├── App.js                                 # Antarmuka utama dan tombol pengujian notifikasi
├── NotifService.js                        # Layanan untuk membuat channel, mengirim, dan mengelola notifikasi
├── NotificationHandler.js                 # Konfigurasi PushNotification & handler event notifikasi
├── app.json                               # Nama dan konfigurasi aplikasi
└── package.json                           # Dependensi dan skrip proyek
```

## Prasyarat

Pastikan lingkungan pengembangan React Native sudah terpasang sesuai sistem operasi Anda:

- Node.js & npm / Yarn
- Watchman (macOS)
- JDK & Android Studio / Android SDK (untuk Android)
- Xcode & CocoaPods (khusus macOS untuk iOS)

## Instalasi

1. **Clone repositori** (jika belum):
   ```bash
   git clone <url-repositori>
   cd ReactNative-PushNotification
   ```

2. **Install dependensi JavaScript**:
   ```bash
   yarn install
   # atau
   npm install
   ```

3. **Khusus iOS (macOS)**, install CocoaPods:
   ```bash
   cd ios && pod install && cd ..
   ```

## Menjalankan Aplikasi

Jalankan Metro bundler terlebih dahulu:

```bash
yarn start
```

Lalu buka terminal baru untuk menjalankan aplikasi di platform target:

- **Android**:
  ```bash
  yarn android
  ```

- **iOS**:
  ```bash
  yarn ios
  ```

## Skrip Tambahan

- **Menjalankan linter**:
  ```bash
  yarn lint
  ```
- **Menjalankan unit test**:
  ```bash
  yarn test
  ```

## Catatan Konfigurasi Android & Firebase

- File `android/app/src/main/AndroidManifest.xml` sudah dikonfigurasi dengan izin `VIBRATE` dan `RECEIVE_BOOT_COMPLETED`, serta receiver (`RNPushNotificationActions`, `RNPushNotificationPublisher`, `RNPushNotificationBootEventReceiver`) dan service `RNPushNotificationListenerService` untuk `com.google.firebase.MESSAGING_EVENT`.
- Untuk menguji **Remote Push Notification (FCM)** secara penuh, pastikan proyek Firebase sudah terhubung dengan meletakkan file `google-services.json` milik Anda pada direktori `android/app/`.
- Untuk notifikasi dengan suara kustom (`sample.mp3`), pastikan berkas audio tersedia di direktori resource raw Android (`android/app/src/main/res/raw/sample.mp3`).
