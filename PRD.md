# **PRODUCT REQUIREMENTS DOCUMENT (PRD)**

## **Product Name:** CloUp

## **Product Type:** Web Platform

## **Category:** Circular Fashion, Sustainable Marketplace, Barter Platform

---

## 1. **Product Overview**

**CloUp** adalah platform berbasis website yang memungkinkan pengguna menukar pakaian preloved secara langsung antar pengguna tanpa transaksi uang. Sistem barter difasilitasi menggunakan mata uang virtual bernama **Cloin**, sehingga pertukaran tetap adil dan terukur.

CloUp hadir sebagai solusi untuk:

* Mengurangi limbah tekstil
* Menekan ketergantungan pada impor pakaian bekas
* Mendorong gaya hidup sustainable fashion
* Membentuk ekosistem circular fashion berbasis komunitas

---

## 2. **Problem Statement**

1. Banyak pakaian layak pakai berakhir menjadi limbah karena tidak terpakai.
2. Platform thrifting saat ini masih berbasis jual beli, bukan pertukaran.
3. Tidak ada sistem barter yang aman, terstruktur, dan berbasis lokasi.
4. Kurangnya kontrol kualitas barang dan mekanisme pelaporan.
5. Minimnya edukasi tentang sustainable fashion dalam platform fashion digital.

---

## 3. **Goals & Objectives**

### Product Goals

* Memfasilitasi pertukaran pakaian preloved tanpa uang.
* Membangun sistem barter yang adil dan transparan.
* Mendorong penggunaan ulang pakaian secara berkelanjutan.

### Business Goals

* Meningkatkan engagement berbasis komunitas.
* Menjadi platform circular fashion lokal berbasis wilayah.
* Membuka potensi kolaborasi dengan komunitas dan brand sustainable fashion.

### User Goals

* Menukar pakaian dengan aman dan mudah.
* Mendapat pakaian baru tanpa biaya.
* Berinteraksi langsung dengan pemilik pakaian lain.

---

## 4. **Target Users**

### Primary Users

* Mahasiswa dan Gen Z (18–30 tahun)
* Penggemar thrifting & sustainable fashion
* Pengguna urban (kota besar seperti Depok, Jakarta, Bandung)

### Secondary Users

* Komunitas fashion berkelanjutan
* Pengguna yang ingin decluttering pakaian

---

## 5. **User Personas (Ringkas)**

**Persona 1:**

* Nama: Alya
* Usia: 21
* Masalah: Lemari penuh, tapi jarang dipakai
* Tujuan: Tukar pakaian tanpa keluar uang

**Persona 2:**

* Nama: Raka
* Usia: 24
* Masalah: Suka fashion tapi budget terbatas
* Tujuan: Dapat outfit unik lewat barter

---

## 6. **Core Features & Requirements**

### 6.1 User Authentication

* Register & Login
* Profil pengguna (nama, foto, lokasi, bio singkat)
* Riwayat swap

---

### 6.2 Cloin System

* Cloin sebagai mata uang internal
* Setiap pakaian memiliki nilai Cloin
* Cloin didapat dari:
  * Upload pakaian
  * Bonus awal pendaftaran
* Tidak bisa diuangkan

---

### 6.3 Upload & Katalog Pakaian

**Requirements:**

* Foto pakaian (minimal 2)
* Deskripsi (jenis, ukuran, kondisi)
* Nilai Cloin
* Lokasi (kota/kabupaten)
* Status: tersedia, dalam proses swap, sudah ditukar

**Filter & Search:**

* Lokasi
* Ukuran
* Jenis pakaian
* Rentang Cloin

---

### 6.4 Swap System (Core Feature)

**Flow:**

1. User melihat pakaian A (25 Cloin)
2. User mengajukan swap dengan pakaian miliknya (25 Cloin)
3. Pemilik pakaian A melihat daftar pengajuan swap
4. Pemilik memilih satu pengajuan
5. Swap disetujui → status terkunci
6. Chat terbuka antar dua user

**Rules:**

* Cloin harus setara
* Tidak bisa swap satu arah
* Satu pakaian hanya bisa disetujui satu swap

---

### 6.5 Chat System

* Chat hanya aktif setelah swap disetujui
* Digunakan untuk:
  * Detail kondisi barang
  * Metode pengiriman
  * Koordinasi COD

---

### 6.6 Shipping & Delivery

**Options:**

* COD
* Kurir (JNE, J&T, GoSend, GrabSend)

**Features:**

* Input alamat
* Pilih metode kirim
* Upload resi
* Status pengiriman

---

### 6.7 Location-Based System

* Setiap item memiliki tag lokasi
* Filter katalog berdasarkan wilayah
* Mendukung transaksi lokal dan COD

---

### 6.8 Report & Safety System

**Report Options:**

* Barang tidak sesuai deskripsi
* Barang rusak parah
* Penipuan
* Akun mencurigakan

**Admin Actions:**

* Review laporan
* Suspend akun
* Hapus item

---

### 6.9 Rating & Trust (Opsional MVP+)

* Rating setelah swap selesai
* Review singkat
* Meningkatkan kepercayaan user

---

### 6.10 Educational Content

* Artikel tentang fast fashion
* Sustainable fashion tips
* Campaign konten edukasi

---

## 7. **Non-Functional Requirements**

### Performance

* Page load < 3 detik
* Chat real-time ringan

### Security

* Enkripsi data user
* Validasi input
* Anti spam swap

### Scalability

* Mendukung penambahan fitur AI Matching
* Modular backend

---

## 8. **Tech Stack (Rekomendasi)**

### Frontend

* HTML, CSS, JavaScript
* Framework: React / Laravel Blade

### Backend

* Laravel / Node.js
* REST API

### Database

* MySQL / PostgreSQL

### Storage

* Cloud storage untuk foto pakaian

### Others

* Map API (lokasi)
* Chat service (WebSocket)

---

## 9. **Admin Panel Requirements**

* Manage user
* Review laporan
* Monitoring swap
* Konten edukasi
* Statistik platform

---

## 10. **MVP Scope**

**Include:**

* Auth
* Upload pakaian
* Cloin
* Swap system
* Chat
* Lokasi
* Report

**Exclude (Phase 2):**

* AI Matching
* Community forum
* Gamification lanjutan

---

## 11. **Success Metrics (KPI)**

* Jumlah swap berhasil
* Active users per bulan
* Retention rate
* Jumlah pakaian yang ditukar
* Jumlah laporan valid vs resolved
