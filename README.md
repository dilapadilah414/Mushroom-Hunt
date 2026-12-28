# Mushroom Hunt 3D

**Mushroom Hunt 3D** adalah game edukasi interaktif 3D multipemain berbasis web yang dirancang sebagai single-file portable (`mushroom_hunt_3d.html`) untuk mendukung pembelajaran **Kurikulum Merdeka** jenjang **SD Kelas 1–6** pada mata pelajaran **Matematika**, **IPAS**, dan **Pendidikan Pancasila**.

Terinspirasi dari nuansa eksplorasi 3D bergaya *sandbox*, siswa menjelajahi hutan luas berundakan dan berplatform untuk mencari jamur unik—setiap jamur menyimpan pertanyaan berbeda yang harus dijawab untuk mengumpulkan poin.

## Fitur Utama

- **Dunia 3D Luas & Menantang**
  - Hutan berundakan, sungai, jembatan, serta platform/dataran tinggi yang menuntut navigasi dan lompatan (termasuk jamur di dataran atas yang wajib dinaiki).
  - Karakter blok dengan kustomisasi warna, *name tag* melayang di atas kepala, serta animasi berjalan dan melompat.
  - Backsound musik bawaan menggunakan **Tone.js** dengan kontrol *mute/unmute*.
- **Dashboard Guru & Manajemen Soal**
  - Pembuatan kode room, pengaturan durasi, pantauan siswa yang masuk ke lobby, serta pemicu mulai permainan terpusat.
  - **Bank Soal Bawaan (1–100 soal)** terkurasi sesuai Kurikulum Merdeka per kelas dan mata pelajaran.
  - **Import/Export Template CSV/Excel** (`sep=;`) untuk memudahkan guru mengedit soal per kolom.
  - Rekap peringkat (rank) akhir sesi untuk mode kelas.
- **Portal Siswa (Mode Kelas & Regular)**
  - **My Kelas**: bergabung ke ruang guru menggunakan kode room dan memantau status tunggu hingga permainan dimulai.
  - **Regular**: memilih mata pelajaran dan kelas secara mandiri untuk bertemu pemain lain di room yang sama, dengan rekap skor di akhir waktu.
- **Sinkronisasi Lintas Tab**
  - Menggunakan kombinasi `BroadcastChannel`, `localStorage`, dan mekanisme `roomEpoch` agar status room dan posisi pemain tetap selaras pada *origin* yang sama.

## Teknologi yang Digunakan

- **HTML5** (arsitektur *single-file* tanpa instalasi server rumit)
- **Three.js** (rendering 3D, pencahayaan, terrain, dan karakter)
- **Tailwind CSS** (antarmuka dashboard, lobby, dan HUD)
- **Tone.js** (audio & backsound)

## Cara Menjalankan

1. Unduh atau buka file `mushroom_hunt_3d.html`.
2. Jalankan melalui browser modern (lebih disarankan lewat *local server* atau *preview* yang sama untuk pengujian multi-tab Guru & Siswa).
3. Untuk menguji sinkronisasi **My Kelas** atau **Regular**, buka tab Guru dan tab Siswa pada *origin*/URL yang sama.

## Catatan Pengembangan

- Sinkronisasi bawaan berjalan di *client-side* antar-tab pada *origin* yang sama; untuk penggunaan lintas perangkat/jaringan luas, integrasi *backend* (seperti WebSocket) dapat ditambahkan.
