# PosNeagable - POS System untuk Penjualan Cookies & Brownies

Aplikasi Point of Sale (POS) yang dibangun dengan Flutter untuk memudahkan penjualan cookies, brownies, dan produk sejenis lainnya.

## 🎯 Fitur Utama

### 1. **Kasir** 💳
- Tampilkan produk dalam grid yang mudah diakses
- Tambahkan produk ke keranjang dengan satu klik
- Ubah jumlah item di keranjang
- Hitung kembalian secara otomatis
- Download struk pembelian dalam format TXT
- Tampilkan preview struk dengan design profesional

### 2. **Tambah Produk** ➕
- Masukkan nama produk
- Upload gambar (otomatis di-crop menjadi square 1x1)
- Tambahkan deskripsi
- Set harga
- Lihat semua produk yang sudah ditambahkan
- Hapus produk jika diperlukan

### 3. **History Penjualan** 📜
- Lihat riwayat semua transaksi
- Filter berdasarkan tanggal
- Lihat detail setiap transaksi
- Tampilkan struk ulang

### 4. **Grafik Penjualan** 📊
- Total penjualan keseluruhan
- Jumlah transaksi
- Rata-rata per transaksi
- Produk terlaris dengan visualisasi bar chart
- Persentase penjualan per produk

## 📱 Spesifikasi Teknis

### Technology Stack
- **Framework**: Flutter 3.0+
- **Language**: Dart
- **State Management**: StatefulWidget
- **Storage**: Local JSON Files (path_provider)
- **Image Processing**: image package

### Dependencies
```yaml
- flutter: ^3.0.0
- image_picker: ^1.0.4
- path_provider: ^2.1.1
- intl: ^0.19.0
- uuid: ^4.0.0
- image: ^4.0.17
```

## 🚀 Cara Menjalankan

### Prerequisites
- Flutter SDK (v3.0 atau lebih baru)
- Dart SDK
- Android Studio / Xcode (untuk emulator)

### Setup

1. Clone repository
```bash
git clone https://github.com/Kirasakti/posneagable.git
cd posneagable
```

2. Install dependencies
```bash
flutter pub get
```

3. Run aplikasi
```bash
flutter run
```

## 📂 Project Structure

```
lib/
├── main.dart                 # Entry point aplikasi
├── models/
│   ├── product.dart         # Model untuk produk
│   ├── cart_item.dart       # Model untuk item di keranjang
│   └── transaction.dart     # Model untuk transaksi
├── screens/
│   ├── home_screen.dart     # Home dengan bottom navigation
│   ├── kasir_screen.dart    # Layar kasir utama
│   ├── add_product_screen.dart # Layar tambah produk
│   ├── history_screen.dart  # Layar history penjualan
│   └── grafik_screen.dart   # Layar analytics & grafik
├── widgets/
│   ├── product_card.dart    # Widget kartu produk
│   └── receipt_preview.dart # Widget preview struk
├── services/
│   ├── database_service.dart # Service untuk menyimpan data JSON
│   └── file_service.dart    # Service untuk handling file & gambar
└── utils/
    └── constants.dart       # Konstanta warna, spacing, dll
```

## 💾 Data Storage

Aplikasi menggunakan local storage dengan format JSON:
- **products.json** - Menyimpan semua data produk
- **transactions.json** - Menyimpan semua data transaksi
- **posneagable_images/** - Folder menyimpan gambar produk

File-file ini disimpan di Application Documents Directory (platform-specific)

## 🎨 UI/UX Features

- **Responsive Design**: Support berbagai ukuran layar
- **Clean Interface**: Design minimalis dan user-friendly
- **Color Scheme**: Warna profesional dengan primary color ungu (#6C63FF)
- **Smooth Animations**: Transisi yang halus antar screen
- **Haptic Feedback**: Feedback visual untuk setiap aksi

## 📊 Data Models

### Product
```dart
- id: String (UUID)
- name: String
- description: String
- price: double
- imagePath: String?
- createdAt: DateTime
```

### CartItem
```dart
- productId: String
- productName: String
- price: double
- quantity: int
- imagePath: String?
```

### Transaction
```dart
- id: String
- items: List<CartItem>
- totalAmount: double
- amountPaid: double
- change: double
- transactionDate: DateTime
- paymentMethod: String
```

## 🔒 Security & Performance

- Local storage untuk data sensitif
- Validasi input pada setiap form
- Error handling yang comprehensive
- Optimasi image loading

## 🐛 Known Issues & Limitations

- Receipt preview saat ini berbentuk text (tidak image yang dapat di-print ke thermal)
- Tidak ada cloud backup (data hanya tersimpan lokal)
- Tidak ada fitur pengguna/login multi-user

## 🔄 Future Enhancements

- [ ] Export data ke CSV/Excel
- [ ] Multi-user support dengan login
- [ ] Cloud backup
- [ ] Thermal printer integration
- [ ] Inventory management
- [ ] Advanced analytics & reporting
- [ ] Discount & promo system
- [ ] Payment gateway integration

## 📝 License

Project ini open source dan bebas digunakan untuk keperluan komersial maupun personal.

## 👨‍💻 Developer

Dibuat dengan ❤️ oleh Kirasakti

## 📞 Support

Untuk pertanyaan atau bug report, silakan buka issue di repository ini.

---

**Version**: 1.0.0  
**Last Updated**: 2026-04-28