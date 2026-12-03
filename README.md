# Stateless Widget — Flutter

Proyek contoh sederhana untuk mempelajari konsep **StatelessWidget** pada Flutter. Proyek ini dibuat sebagai tugas mata kuliah **Pemrograman Aplikasi Mobile (PAM)**.

## Tentang Proyek

Aplikasi ini menampilkan satu halaman yang berisi teks di tengah layar, yaitu:

> **Hello Gilang! - Stateless Widget**
<img width="250" height="323" alt="Screenshot 2026-12-03 145602" src="https://github.com/user-attachments/assets/bd93881e-bc4d-4666-9d83-3996f4627592" />


Seluruh tampilan dibangun menggunakan widget statis (tanpa state), sehingga isi layar tidak berubah selama aplikasi berjalan. Tujuannya adalah memahami bagaimana `StatelessWidget` bekerja: widget yang hanya bergantung pada data yang diberikan saat dibuat (`constructor`) dan tidak memiliki state yang bisa berubah.

## Konsep yang Dipelajari

- **`StatelessWidget`** — widget yang bersifat immutable; sekali dibuat, konfigurasinya tidak berubah.
- **Method `build()`** — tempat mendeskripsikan UI berdasarkan `BuildContext`.
- **Widget tree** — susunan `MaterialApp` → `Scaffold` → `Center` → `Text`.
- **Reusable widget** — class `Heading` dibuat agar teks berjudul bisa dipakai ulang di banyak tempat.
- **`const` constructor** — memungkinkan Flutter mengoptimalkan pembuatan widget (contoh: `const Heading(...)`).

## Struktur Proyek

```
stateless_widget/
├── lib/
│   └── main.dart          # Entry point aplikasi & definisi widget
├── test/
│   └── widget_test.dart   # Widget test
├── pubspec.yaml           # Konfigurasi dependensi proyek
└── README.md
```

## Penjelasan Kode (`lib/main.dart`)

### 1. `main()`

```dart
void main() => runApp(MyApp());
```

Titik masuk aplikasi. `runApp()` memasang widget root (`MyApp`) ke layar.

### 2. `MyApp`

```dart
class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(primarySwatch: Colors.blue),
      home: const Scaffold(
        body: Center(
          child: Text("Hello Gilang! - Stateless Widget"),
        ),
      ),
    );
  }
}
```

- Merupakan `StatelessWidget` karena tidak menyimpan data yang berubah.
- `MaterialApp` menyediakan tema Material dan konfigurasi navigasi dasar.
- `Scaffold` memberi kerangka halaman (body, app bar, dan sebagainya).
- `Center` menempatkan `Text` tepat di tengah layar.

### 3. `Heading`

```dart
class Heading extends StatelessWidget {
  final String text;
  const Heading({Key? key, required this.text}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Text(
      text,
      style: const TextStyle(fontSize: 24.0, fontWeight: FontWeight.bold),
    );
  }
}
```

`Heading` adalah contoh **custom widget** yang dapat dipakai ulang. Teks diterima lewat parameter `text`, lalu ditampilkan dengan ukuran 24 dan tebal. Karena datanya hanya berasal dari constructor, widget ini tetap stateless.

## Cara Menjalankan

### Prasyarat

- [Flutter SDK](https://docs.flutter.dev/get-started/install) versi **3.x** (Dart `^3.14.0`)
- Emulator Android/iOS, perangkat fisik, atau Chrome untuk Flutter Web

### Langkah-langkah

```bash
# 1. Ambil dependensi
flutter pub get

# 2. Jalankan aplikasi
flutter run
```

Untuk menjalankan di platform tertentu:

```bash
flutter run -d chrome     # Web
flutter run -d windows    # Desktop Windows
flutter run -d <device>   # Perangkat/emulator lain
```

### Menjalankan Test & Analisis

```bash
flutter test
flutter analyze
```

> **Catatan:** `test/widget_test.dart` masih berisi template bawaan Flutter (test counter `+`), sedangkan UI saat ini hanya menampilkan teks. Test tersebut perlu disesuaikan agar menguji widget yang benar-benar ada, misalnya:
>
> ```dart
> expect(find.text('Hello Gilang! - Stateless Widget'), findsOneWidget);
> ```

## Referensi

- [Pengenalan Widget Flutter](https://docs.flutter.dev/ui/widgets)
- [StatelessWidget API](https://api.flutter.dev/flutter/widgets/StatelessWidget-class.html)
- [Flutter Learning Resources](https://docs.flutter.dev/reference/learning-resources)
