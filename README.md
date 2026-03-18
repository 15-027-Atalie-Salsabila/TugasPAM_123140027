# My Profile App 💜

**My Profile App** adalah aplikasi dashboard profil personal modern yang dibangun menggunakan **Jetpack Compose** dengan arsitektur **MVVM (Model-View-ViewModel)**. Aplikasi ini menonjolkan estetika visual yang elegan dengan tema warna **Purple/Mauve**, efek **Glassmorphism**, serta interaksi pengguna yang responsif.

## 🌟 Fitur Utama

### 1. **Manajemen Profil Dinamis**
- Transisi antar mode tampilan dan mode edit yang mulus menggunakan `AnimatedContent`.
- **Validasi Cerdas:** Tombol simpan secara otomatis mendeteksi perubahan data dan kelengkapan input (Nama & Bio) sebelum diaktifkan.

### 2. **Completeness Meter (Indikator Kelengkapan)**
- Visualisasi tingkat kelengkapan profil melalui `CircularProgressIndicator` yang melingkari foto profil.
- Menggunakan animasi `animateFloatAsState` untuk memberikan kesan pengisian data yang interaktif.

### 3. **UI/UX Modern & Estetik**
- **Purple Aesthetic:** Skema warna kustom berbasis nuansa ungu yang konsisten di seluruh aplikasi.
- **Glassmorphism Design:** Implementasi kartu informasi dengan efek kaca transparan menggunakan teknik `alpha` blending.
- **Dynamic Gradient:** Latar belakang gradien dinamis yang berubah secara halus mengikuti mode tema.

### 4. **Dark Mode & Kontrol Tema**
- Mendukung fitur *Dark Mode* dengan transisi warna yang diproses melalui `animateColorAsState` untuk pengalaman visual yang nyaman.

### 5. **Haptic Feedback & Notifikasi**
- Memberikan respon fisik berupa getaran (*Haptic*) pada setiap aksi penting seperti menekan tombol atau berganti tema.
- Integrasi **Snackbar** untuk konfirmasi keberhasilan pembaruan data.

---

## 🛠️ Stack Teknologi

| Komponen | Teknologi |
| --- | --- |
| **Bahasa** | Kotlin |
| **UI Framework** | Jetpack Compose (Material 3) |
| **Arsitektur** | MVVM (Model-View-ViewModel) |
| **State Management** | StateFlow & ViewModel |
| **Animasi** | Compose Animation API |
| **Interaksi** | Haptic Feedback & Snackbar |

---

## 📂 Struktur Proyek

- **`data/ProfileUiState.kt`**: Pusat status UI yang menyimpan data profil dan logika validasi.
- **`viewmodel/ProfileViewModel.kt`**: Pengelola logika bisnis dan jembatan antara data dengan UI.
- **`MainActivity.kt`**: Implementasi antarmuka pengguna yang reaktif terhadap perubahan state.

---

## 📸 Tampilan Aplikasi
![Tampilan Aplikasi](screenshots/PAM1.jpeg)
![Tampilan Aplikasi](screenshots/PAM2.jpeg)
![Tampilan Aplikasi](screenshots/PAM3.jpeg)

---

## 🚀 Cara Menjalankan

1. **Clone** repositori ini ke komputer Anda.
2. Buka proyek menggunakan **Android Studio (Ladybug)** atau versi terbaru.
3. Tunggu proses **Gradle Sync** hingga selesai.
4. Jalankan aplikasi pada **Emulator** atau perangkat Android fisik.

---

**Dibuat oleh:**  
**Atalie Salsabila** (123140027)
