# To Do List Vue - F1D022081

## Deskripsi Tugas

Aplikasi ini merupakan tugas pembuatan Kanban-style **To Do List** menggunakan **Vue 3 + Vite**. Fitur utama meliputi tiga status tugas (“Task To Do”, “On Progress”, “Done”) dengan fungsi tambah, edit, hapus, dan pindah antar status. Semua data tersimpan otomatis di `localStorage` sehingga tidak hilang setelah refresh. UI bersih, responsif, dan ramah pengguna.

## Cara Instalasi dan Menjalankan Proyek

1. **Clone/Download Proyek**
   - Simpan folder proyek (misal: `todoVue_F1D022081`) di komputer kamu.

2. **Instalasi Dependensi**
    ```bash
    npm install
    ```

3. **Menjalankan Server Development**
    ```bash
    npm run dev
    ```

    Kunjungi `http://localhost:5173` di browser untuk melihat aplikasi.

## Struktur Folder dan Penjelasan
- **App.vue**: Komponen utama yang memuat seluruh layout board.
- **main.js**: Menginisialisasi aplikasi dan mounting ke elemen root.
- **components/**: Tempat komponen modular (misal ToDoBoard.vue untuk board tugas).
- **style.css**: Style global tambahan jika diperlukan.
- **index.html**: HTML root aplikasi.
- **assets/**: Letakkan gambar atau file ikon pendukung UI di sini jika ada.

---

## Penjelasan CRUD Pada Aplikasi

- **Create**: Klik “+ Add Card” di kolom status untuk buat tugas baru. Isi judul, pilih kategori, lalu simpan.
- **Read**: Semua tugas tampil sebagai “kartu” di papan, dikelompokkan per status.
- **Update**:
  - Edit isi tugas: Klik ⋯ → Edit, ubah teks lalu simpan.
  - Pindah status tugas: Klik ⋯ → Move, pilih status tujuan.
- **Delete**: Klik ⋯ → Delete di kartu yang ingin dihapus.
- **Penyimpanan Otomatis**: Setiap perubahan tugas langsung tersimpan di `localStorage`.

---

## Screenshot Folder dan Penjelasan

![Output root](Folder.png)

- Struktur folder di atas memudahkan navigasi, setiap bagian proyek terpisah jelas untuk development maupun review.
- Semua source code terkait logic Vue dan visual board berada dalam folder `src/` sehingga mudah di-maintain.
- Jika ingin menambah screenshot UI dan output aplikasi, simpan di subfolder misal `src/assets/` atau `public/`.

---

## Output & UI Aplikasi

![Output root](LandingPage.png)
- **Tampilan Board**: Tiga kolom utama dengan “Task To Do”, “On Progress”, “Done”. Kartu tugas tampil dengan chip kategori berwarna, tombol menu ⋯ di pojok kanan atas.

![Output root](AddCard.png)

![Output root](Edit_Delete_Move.png)

![Output root](Edit.png)

- **Interaksi**: Menu popup saat klik ⋯ menawarkan Edit, Delete, dan Move. Tugas yang sudah selesai statusnya akan tercoret dan berwarna lebih abu-abu.

![Output root](Delete.png)

- **UI dan CSS**:
  - Desain modern dan minimalis.
  - Card dibuat rounded dan ada shadow.
  - Responsif di desktop maupun mobile (lihat style pada `App.vue` dan `style.css`).
  - CSS modular diatur agar layout rapi, warna chip membedakan tiap kategori, tombol selalu mudah diakses.

---