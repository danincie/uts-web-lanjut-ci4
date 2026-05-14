# Tugas UTS - Pemrograman Web Lanjut

Repositori ini berisi implementasi dan perbaikan kode fitur CRUD (Create, Read, Update, Delete) menggunakan AJAX pada *framework* CodeIgniter 4. Proyek ini dikerjakan sebagai syarat pemenuhan Ujian Tengah Semester (UTS).

## 👨‍💻 Identitas Mahasiswa

* **Nama:** Dani Setiaji
* **NIM:** 2023018056
* **Program Studi:** Informatika
* **Universitas:** Universitas Sarjanawiyata Tamansiswa (UST Jogja)

## 🛠️ Teknologi yang Digunakan
* CodeIgniter 4
* PHP
* MySQL (XAMPP)
* jQuery / AJAX
* Bootstrap / CSS Native (Opsional)

## 📝 Detail Perbaikan Kode
Proyek ini memuat penyelesaian dari beberapa *bug* arsitektur MVC dan AJAX, di antaranya:
1. Penambahan properti `$allowedFields` pada Model untuk melewati proteksi *mass assignment*.
2. Perbaikan siklus *Request-Response* menggunakan `setJSON()` pada Controller.
3. Perbaikan pemanggilan fungsi AJAX agar tabel dapat *refresh* secara otomatis pasca-*insert* data.
4. Penghindaran *hardcode* URL menggunakan fungsi dinamis `base_url()`.

---
*Dibuat untuk memenuhi tugas evaluasi tengah semester.*
