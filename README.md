AMReport — Kutipan Event & Bajet Resit
​AMReport ialah aplikasi web ringan berasaskan satu fail (index-v8.html) yang dibina untuk memudahkan pengurusan Report Kutipan Harian Event serta Bajet Event & Penyelarasan Resit (termasuk pengiraan wang pendahuluan/advance, perbelanjaan sebenar, lampiran gambar resit, eksport Excel, cetakan/PDF, dan sandaran data).
​Ciri-Ciri Utama
​1. Report Kutipan Event
​Borang Maklumat Event: Isikan salam, penerima, tajuk/lokasi event, serta tarikh mula dan tarikh tamat (pilihan; jika dikosongkan, tarikh dijana hingga akhir bulan).
​Input Amaun Harian (RM): Masukkan kutipan harian dengan pengiraan jumlah terkumpul secara automatik.
​Tambah Hari Seterusnya: Butang + Tambah 1 Hari Seterusnya untuk memanjangkan tempoh kutipan dengan pantas.
​Pratonton & Salin Teks: Jana format teks laporan secara langsung dan salin ke clipboard dengan satu klik.
​Reset Amaun 2-Langkah: Pengesahan dua langkah bagi mengelakkan padaman data secara tidak sengaja.
​2. Bajet Event & Resit
​Ringkasan Kewangan Masa Nyata: Paparan terus untuk Total Diterima, Total Belanja, serta Baki Dipulangkan atau Tuntutan / Lebihan.
​Semakan Bajet & Baki Ikut Kategori (Dinamik): Hanya memaparkan kad semakan bagi kategori yang mempunyai nilai wang advance (Diterima > 0) bagi mengurangkan kekusutan visual apabila tiada bajet diisi.
​Sokongan Pelbagai Profil Pengguna: Data bajet diasingkan mengikut ruangan Disediakan Oleh supaya setiap staf/pengguna dapat mengurus rekod bajet masing-masing.
​Kategori Perbelanjaan & Advance:
​Penginapan
​Minyak (Fuel)
​Tol / TNG Reload
​Elaun
​Lain-lain
​Pengurusan Resit & Gambar:
​Tambah, padam, dan susun semula (atas/bawah) item resit.
​Muat naik gambar resit dengan pemampatan automatik di sisi klien (max dimension 900px, JPEG kualiti 0.72) supaya saiz storan kekal cekap.
​Pratonton gambar resit secara penuh (modal) apabila thumbnail ditekan, termasuk butiran resit dan pilihan padam gambar.
​Eksport & Cetakan:
​Excel (.xlsx): Eksport ringkasan kategori, wang pendahuluan, dan senarai perbelanjaan ke fail Excel.
​Cetak / PDF: Susun atur cetakan khas A4 portrait untuk penyata utama dan halaman lampiran gambar resit berorientasi pusingan 90 darjah (grid 4 kolum).
​3. Storan & Sandaran Data (Backup / Restore)
​IndexedDB dengan Fallback LocalStorage: Data profil bajet disimpan dalam IndexedDB (dengan migrasi automatik daripada LocalStorage jika ada data lama), manakala data kutipan event disimpan dalam LocalStorage.
​Backup & Restore (.json): Muat turun fail sandaran .json pada bila-bila masa dan pulihkan data pada peranti atau pelayar yang sama/baharu.
​Cara Penggunaan
​1. Buka Fail Aplikasi: Buka fail index-v8.html melalui pelayar web (atau hoskan bersama aset seperti manifest.json, icon-192.png, dan service-worker.js jika digunakan sebagai PWA).
​2. Pilih Tab Modul:
​Tekan Report Kutipan Event untuk menyediakan laporan kutipan harian.
​Tekan Bajet Event & Resit untuk merekod wang advance, perbelanjaan, dan gambar resit.
​3. Buat Sandaran Berkala: Tekan butang Backup di header untuk menyimpan salinan .json sebelum membersihkan data pelayar atau berpindah peranti.
​Nota Penting
​Semua data diproses dan disimpan secara lokal pada peranti pengguna; tiada pelayan luaran digunakan untuk menyimpan rekod kewangan atau gambar resit anda.
​Jika menggunakan butang Cetak / PDF, pastikan tetapan Background graphics diaktifkan pada dialog cetak pelayar supaya warna jadual/header cetakan kelihatan jelas.
