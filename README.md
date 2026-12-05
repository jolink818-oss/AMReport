# AMReport — Report Kutipan Event & Bajet Resit

Aplikasi web mudah alih berasaskan HTML, Tailwind CSS, Alpine.js, dan IndexedDB untuk merekod kutipan harian event serta mengurus wang pendahuluan (advance), perbelanjaan resit, eksport Excel, dan cetakan/PDF penyata.

---

## Ciri-Ciri Utama

* **Header Padat & Responsif:** Butang **Backup** dan **Restore** diletakkan sebaris di sebelah **Excel** dan **Cetak / PDF** supaya tidak berlapis dua baris pada skrin kecil.
* **Modul 1 — Report Kutipan Harian Event:**
  * Menjana senarai tarikh secara automatik berdasarkan **Tarikh Mula Event** dan **Tarikh Tamat Event** (atau hingga akhir bulan jika tarikh tamat dikosongkan).
  * Menyokong penambahan hari seterusnya (**+ Tambah 1 Hari Seterusnya**), kiraan jumlah terkumpul automatik, reset dengan pengesahan 2 langkah, serta salinan teks report ke clipboard.
* **Modul 2 — Bajet Event & Resit:**
  * **Ringkasan Utama:** Memaparkan **Total Diterima**, **Total Belanja**, serta **Baki Dipulangkan** atau **Tuntutan / Lebihan**.
  * **Semakan Bajet & Baki Ikut Kategori:** Hanya dipaparkan apabila amaun wang advance (`Diterima`) diisi bagi kategori berkaitan, dan mengira baki atau lebihan secara langsung.
  * **Kategori Pilihan:** Menyokong pilihan kategori **Penginapan**, **Minyak (Fuel)**, **Tol / TNG Reload**, **Elaun**, dan **Lain-lain**.
  * **Pengurusan Resit & Gambar:** Tambah, padam, dan susun semula urutan item resit (naik/turun), muat naik gambar resit (dikompres automatik ke JPEG), serta lihat gambar penuh melalui modal pratonton.
  * **Cetakan / PDF & Eksport Excel:** Menjana penyata rasmi untuk cetakan/PDF (termasuk lampiran gambar resit berputar 90 darjah dalam grid 4 kolum) serta eksport fail `.xlsx` (`Laporan_Bajet_Event.xlsx`).
* **Storan & Sandaran Data (.json):**
  * Menyimpan profil data bajet menggunakan **IndexedDB** dengan fallback **LocalStorage** dan migrasi automatik.
  * Menyokong muat turun fail sandaran penuh (**Backup**) dan pemulihan data (**Restore**) dalam format `.json`.

---

## Panduan Penggunaan Ringkas

1. **Kutipan Event:** Pilih tab **Report Kutipan Event**, isi maklumat salam, penerima, tajuk event, dan tarikh mula, kemudian masukkan amaun harian dan tekan **Copy** untuk menyalin teks report.
2. **Bajet & Resit:** Pilih tab **Bajet Event & Resit**, isikan maklumat formal pada Bahagian 1, masukkan wang pendahuluan pada Bahagian 2, dan rekodkan resit perbelanjaan pada Bahagian 3 menggunakan butang **+ Tambah Resit / Belanja** (kedudukan *sticky* dilaraskan automatik mengikut tinggi header).
3. **Backup & Restore:** Tekan **Backup** untuk menyimpan fail `.json` ke peranti anda, atau **Restore** untuk memulihkan data daripada fail sandaran `.json`.
