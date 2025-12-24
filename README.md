# Cypress QA Automation Project

## 📌 Deskripsi Proyek
Repository ini berisi project **Quality Assurance (QA) Automation** untuk website e-commerce demo [SauceDemo](https://www.saucedemo.com/).

Dibuat menggunakan framework **Cypress**, proyek ini mencakup **30 Test Cases** komprehensif yang dirancang untuk memastikan fungsionalitas utama website berjalan dengan baik, mulai dari proses Login hingga Checkout selesai.

Project ini cocok digunakan sebagai referensi tugas kelompok atau belajar dasar-dasar automation testing.

---

## 🛠️ Prasyarat (Requirements)
Sebelum memulai, pastikan komputer Anda sudah terinstall:
1.  **Node.js**: [Download di sini](https://nodejs.org/). (Disarankan versi LTS).
2.  **Git**: Untuk cloning dan version control.
3.  **Terminal**: PowerShell, CMD, atau WSL (Ubuntu).

---

## 📥 Cara Instalasi (Setup)

1.  **Download/Clone Repository**
    ```bash
    git clone https://github.com/dimsaditysap/cypress.git
    cd cypress
    ```
    *(Atau jika Anda membuat folder manual, pastikan berada di folder project tersebut di terminal)*.

2.  **Install Dependencies**
    Jalankan perintah ini untuk menginstall Cypress dan library pendukung:
    ```bash
    npm install
    ```

---

## 🚀 Cara Menjalankan Test

Ada dua cara untuk menjalankan automation test ini:

### 1. Mode Headless (Cepat & Tanpa UI)
Mode ini menjalankan test di background terminal. Hasil (Pass/Fail) akan langsung muncul di terminal.
```bash
npx cypress run
```

### 2. Mode GUI (Visual Interaktif)
Mode ini membuka aplikasi Cypress. Anda bisa melihat robot browser mengklik tombol dan mengetik secara otomatis.
```bash
npx cypress open
```
*Langkah setelah terbuka:*
1.  Pilih **E2E Testing**.
2.  Pilih Browser (misal: **Chrome**).
3.  Klik tombol **Start E2E Testing**.
4.  Klik file **`qa_tests.cy.js`** dari daftar spec.

---

## 🧪 Cakupan Test (30 Skenario)

Test suite ini dibagi menjadi 3 modul utama (cocok untuk pembagian tugas kelompok 3 orang):

### Modul 1: Authentication & Browsing
*   Login Valid & Invalid (Locked user, Wrong password)
*   Logout
*   Menampilkan Katalog Produk
*   Sorting Harga (High/Low) & Nama (A-Z/Z-A)

### Modul 2: Product Details & Cart
*   Navigasi ke Detail Produk & Kembali
*   Validasi Kesesuaian Harga
*   Add to Cart (dari Home & Detail Page)
*   Remove from Cart
*   Validasi Isi Keranjang

### Modul 3: Checkout Flow & UI Elements
*   Proses Checkout (Step 1 & 2)
*   Validasi Form Kosong (Negative Test)
*   Verifikasi Info Pembayaran
*   Selesaikan Order (Finish)
*   Cancel Checkout
*   Cek Link Social Media & Footer

---

## 📁 Struktur Folder
```
tgscypress/
├── cypress/
│   ├── e2e/
│   │   └── qa_tests.cy.js   # File utama berisi 30 test case
│   ├── support/
│   └── fixtures/
├── cypress.config.js        # Konfigurasi Cypress
├── package.json             # File dependency Node.js
└── README.md                # Dokumentasi Proyek
```

---
*Dibuat oleh Tim QA - Tugas Besar Automation.*
