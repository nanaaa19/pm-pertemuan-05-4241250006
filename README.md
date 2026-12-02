# Tugas Rutin 5: Menu UMKM Kuliner

**Nama:** Ananda Syafika

**NIM:** 4241250006
**Indikator:** 5.1

Aplikasi Flutter sederhana untuk menampilkan informasi Kedai Jajanan Kampus, daftar menu beserta harga dan kategorinya, serta tombol untuk menandai menu sebagai favorit.

## Widget tree

```text
MaterialApp (theme, darkTheme, ThemeMode.system)
└── HalamanMenu
    └── Scaffold
        ├── AppBar
        └── ListView
            ├── HeaderUmkm
            │   ├── Image.asset (atau ikon pengganti)
            │   └── Text (nama usaha)
            ├── KartuKontak
            │   └── ListTile (WhatsApp, lokasi, Instagram)
            └── KartuMenu (4 menu)
                └── Row
                    ├── Column
                    │   ├── Text (nama menu)
                    │   ├── Text (harga)
                    │   └── Chip (kategori)
                    └── TombolFavorit
                        └── IconButton
```

## Tiga bagian pohon widget

1. **Aplikasi dan tema** — `MenuApp` membangun `MaterialApp` dengan tema terang dan gelap berbasis `ColorScheme.fromSeed`. `ThemeMode.system` mengikuti pengaturan tema perangkat.
2. **Halaman dan daftar** — `HalamanMenu` menyusun `Scaffold`, `AppBar`, dan `ListView`. Di dalam daftar terdapat `HeaderUmkm`, `KartuKontak`, serta empat `KartuMenu`.
3. **Kartu menu dan favorit** — setiap `KartuMenu` menampilkan nama, harga rupiah, dan kategori menu. `TombolFavorit` menampilkan ikon favorit dan memberi umpan balik melalui `SnackBar` saat ditekan.

## Pilihan Stateless dan Stateful

- **`StatelessWidget`** digunakan untuk `MenuApp`, `HalamanMenu`, `HeaderUmkm`, `KartuKontak`, dan `KartuMenu`. Tampilan komponen tersebut berasal dari konfigurasi atau data menu dan tidak menyimpan perubahan lokal.
- **`StatefulWidget`** digunakan untuk `TombolFavorit`, karena status favorit berubah ketika tombol ditekan. Perubahan state dilakukan dengan `setState`, lalu ditampilkan sebagai ikon dan pesan `SnackBar`.

## Menjalankan aplikasi

```bash
flutter pub get
flutter run
```

Jalankan pengujian dengan:

```bash
flutter test
```
