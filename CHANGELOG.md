# Changelog

## [3.2.19] — 15 Desember 2026

### Fitur Baru
- **Cetak BKU ARKAS (30 format laporan)** — halaman Penatausahaan baru: Buku Kas Umum, Buku Kas Pembantu Bank, Buku Pembantu Pajak, dan Buku Kas Pembantu Tunai (bulanan/tahunan, per sumber dana maupun Semua Sumber Dana), Rekapitulasi Realisasi (bulanan/tahapan/tahunan), Rekapitulasi Barang Habis Pakai & Barang Modal, Buku Pembantu Rincian Objek Belanja, SPTJM (bulanan/semester), dan Laporan Penggunaan Hibah Dana (semester/tahunan).
- **Cetak semua buku sekaligus** — satu dokumen berurutan BKU Umum → Tunai → Bank → Pajak, satu buku per lembar; pratinjau ditampilkan per lembar sesuai ukuran kertas.
- **Ukuran kertas F4 / ARKAS / A4** — dokumen mengikuti dimensi cetakan resmi ARKAS (font Arial Narrow 9,9pt, lebar kolom 6,50/6,85/7,95/5,77/46,58/8,30/9,74/8,30%, blok penutupan dan tanda tangan sesuai pengukuran PDF ARKAS).
- **Simpan PDF & Cetak langsung dari jendela native** — dialog cetak tidak lagi bergantung iframe tersembunyi yang gagal di sebagian mesin sekolah; berlaku juga untuk Register Kas, Nota Group, Kertas Kerja, dan pratinjau PDF.

### Perbaikan
- **Nama sumber dana di dokumen** memakai nama lengkap dari database (mis. "BOSP Reguler Perubahan Revisi Ke 3"), bukan nama pendek filter.
- **Baris BKU hasil gabungan** (merge/honor) tampil utuh per bukti pada dokumen BKU ARKAS.
- **Baris nomor kolom abu-abu** ikut tercetak di PDF (print-color-adjust) dan tinggi header tabel dinaikkan.
- **Pantau SIPLAH**: penyimpanan kredensial tidak lagi error (`toast` belum diimpor).
- **Komite — Mutasi Kas**: submit tidak lagi crash karena variabel `jenis` yang tidak ada.

### Peningkatan
- **Halaman Bukti Transaksi** didesain ulang: tab underline, chip Lampiran Checklist ringkas, ringkasan Total Nota/Item/Nilai satu baris, dan daftar nota bergaya tabel dengan kolom Sumber, Tanggal, dan Nilai.

---
---

## [3.2.18] — 14 Desember 2026

### Perubahan
- **Kanal pembayaran online difokuskan ke Tripay** — kanal DANA OpenAPI dan Midtrans Snap dihapus dari halaman lisensi dan server (tidak di-acc penyedia). Satu-satunya kanal pembayaran online kini **Tripay** (QRIS/VA/e-wallet/retail).
- **Validasi NPSN dilonggarkan** menjadi 6–15 digit (sebelumnya 8–15) pada seluruh endpoint pembayaran — NPSN uji dan NPSN baru tetap dapat membeli.
- iPaymu diperbaiki dari sisi server (buyerPhone wajib) namun kanalnya juga nonaktif; kode kanal non-Tripay dibersihkan dari aplikasi dan server.

---

## [3.2.17] — 14 Desember 2026

### Perbaikan
- **Order pembayaran ganda kini selalu punya halaman bayar** — saat ada order pending sebelumnya, aplikasi menyimpan dan membuka URL terbaru dari server (sebelumnya "Gagal membuka halaman pembayaran" bila URL lama tidak tersimpan di perangkat). Berlaku untuk keempat kanal: Midtrans, iPaymu, Tripay, DANA. Sejalan dengan perbaikan server yang selalu menghasilkan URL pembayaran dan menghanguskan order pending lama otomatis.

---

## [3.2.16] — 14 Desember 2026

### Perbaikan
- **Rekap Saldo BA Rekonsiliasi menampilkan "0", bukan strip (-), untuk saldo yang memang habis** — baris Desember, Triwulan 4, Semester 2, dan Jumlah 1 Tahun pada sekolah yang dananya terbelanjakan 100% kini terbaca "0" (saldo akhir), bukan terlihat kosong/belum ada angka. Berlaku di layar maupun hasil Cetak PDF tabel rekap; sel yang benar-benar tidak berdata tetap "-".

---

## [3.2.15] — 10 Desember 2026

### Perbaikan
- **Crash Realisasi Belanja (React error #300) saat pindah filter SEMUA DANA ↔ dana spesifik** — guard "Pilih Sumber Dana Spesifik" dipindah ke setelah seluruh hook sehingga urutan hook selalu konsisten; berpindah filter tidak lagi memicu "Terjadi Kesalahan".
- **Rekonsiliasi Bank menerima nilai 0** — mengetik 0 pada saldo rekening koran (mis. Desember saat dana habis terbelanjakan) kini tersimpan dan tampil SESUAI, bukan dianggap "Belum input".
- **Berita Acara Pemeriksaan Kas konsisten** — baris "Saldo menurut Buku Kas" memakai saldo buku menyeluruh (tunai + bank + panjar + pajak), bukan hanya buku tunai, sehingga Perbedaan nyambung dengan selisih kas fisik.

---

## [3.2.14] — 8 Desember 2026

### Perbaikan
- **Pembatalan dedup rollover v3.2.13 (PENTING)** — baris rollover ganda ternyata bukan duplikat, melainkan satu pasang PER SUMBER DANA. Sejak v3.2.13, sekolah dengan lebih dari satu sumber dana kehilangan saldo pembuka (contoh: November amblas ke −Rp 67 juta, puluhan baris saldo minus). Kini seluruh baris rollover dihitung lagi sesuai sumber dananya, persis seperti ARKAS.
- **Penutupan buku ikut difilter sumber dana** — rincian "Saldo Bank / Saldo Kas Tunai" kini memakai pocket tunai sumber dana yang dipilih, sehingga tidak muncul Saldo Bank negatif saat BKU dibuka pada sumber dana non-BOS Reguler.
- **Penerimaan BOS Reguler tidak lagi menyerap sumber dana lain** — kartu Penerimaan & Total Dana Tersedia di dashboard kini hanya menghitung penerimaan yang benar-benar terhubung ke anggaran BOS Reguler; penerimaan sumber "Lainnya"/SiLPA tidak lagi ikut (yang sebelumnya membuat selisih terhadap sisa anggaran).
- **BA Rekon: baris SiLPA tidak dihitung dua kali** — saldo awal bulanan tidak lagi memasukkan baris penerimaan "silpa" (sudah dihitung di kolom penambahan). Contoh: saldo April 250.292 → 125.146, dan kontinuitas saldo antar-bulan kembali nyambung.
- **Penanda sumber dana pada baris saldo pembuka** — di mode SEMUA DANA, baris rollover/Bunga yang sama dari lebih dari satu sumber dana kini menampilkan nama sumbernya agar tidak terlihat dobel.

---

## [3.2.13] — 4 Desember 2026

### Perbaikan
- **Saldo pembuka ganda tidak lagi dihitung dua kali** — sebagian database ARKAS berisi baris rollover 2× (contoh: "Saldo Bank Bulan November" muncul dua kali dengan nilai berbeda). Cetakan resmi ARKAS hanya memakai pasangan pertama; SmartSPJ kini sama — BKU Umum, Buku Pembantu Bank, dan Buku Pembantu Tunai identik dengan ARKAS.
- **Rincian penutupan export Excel & PDF akurat** — "Saldo Bank / Saldo Kas Tunai" kini diambil dari saldo buku pembantu tunai (sama dengan penutupan versi layar) sehingga selalu berjumlah sama dengan saldo akhir; sebelumnya diambil dari statistik dashboard yang bisa melewatkan baris pengembalian/refund.
- **Perbaikan crash laten export PDF BKU** pada blok lampiran SIPLAH (variabel tidak terdefinisi).

---

## [3.2.12] — 3 Desember 2026

### Perbaikan
- **BKU tidak lagi berantakan setelah gabung transaksi** — kehadiran baris gabungan membuat urutan kembali ke urutan mentah (Tarik/Setor Tunai & Pergeseran melayang ke akhir tanggal) sehingga saldo berjalan sempat minus (baris merah). Kini urutan kanonik selalu dipakai: saldo pembuka di awal tanggal, transfer tanpa bukti berikutnya, baris ber-no. bukti urut nomor dengan pajak menempel induknya, sisanya mengikuti urutan entri ARKAS.

---

## [3.2.11] — 3 Desember 2026

### Peningkatan
- **BKU Umum, Buku Pembantu Bank, dan Buku Pembantu Tunai identik format cetak ARKAS** — baris saldo pembuka (Saldo Bank/Tunai Bulan bulan lalu) kini menampilkan nominalnya di kolom Penerimaan dan saldo berjalan bertahap per baris (mis. Desember: 58.800.570 → 58.835.990 → 58.836.410 → 58.835.990), bukan lagi 0/0 dengan saldo langsung penuh.
- **Baris Jumlah & export Excel/PDF ikut format ARKAS** — Jumlah Penerimaan menghitung saldo pembuka; saldo akhir, penutupan buku, dan komposisi bank/tunai tidak berubah.

---

## [3.2.10] — 3 Desember 2026

### Perbaikan
- **Setor Tunai & Pergeseran Uang ke Bank netral di BKU** — sebelumnya keduanya dihitung sebagai penerimaan sehingga saldo tergelembung (mis. setor 420 menaikkan saldo 840) dan saldo tunai salah Rp 0. Kini sesuai matriks arus kas ARKAS: "Pergeseran Uang ke Bank" (ref 13/33) adalah sisi keluar pasangan Setor Tunai — saldo akhir, saldo bank, dan saldo tunai akurat.
- **Arus kas dashboard mengikuti matriks buku tunai ARKAS** — masuk = Tarik Tunai (3/23); keluar = belanja tunai (BPU, ref 4/24), Setor Tunai (5/25), biaya admin/ongkos/lain; "Pergeseran di/ke Bank" tidak lagi dihitung ganda; belanja non-tunai (BNU, ref 15/35) tidak dianggap keluaran tunai.
- **Klasifikasi frontend-backend disinkronkan** (signed_amount & daftar PENERIMAAN/PENGELUARAN) — kartu ringkasan BKU, penutupan kas, badge status, dan grafik dashboard ikut akurat.

---

## [3.2.9] — 3 Desember 2026

### Peningkatan
- **Sistem template checklist dihapus** — lampiran A2 selalu memakai checklist nasional (Susunan SPJ BOS, format daftar centang). Pilihan template di Pengaturan → Data Pejabat Sekolah dihapus.

### Perbaikan
- **Butir checklist kini kontekstual sesuai belanja** — "foto majalah yang diterima" hanya muncul untuk tagihan langganan majalah/surat kabar (bukan listrik/air/internet); "dokumentasi proses pengerjaan (0%–50%–100%)" hanya muncul untuk upah tukang (bukan honor kebersihan/keamanan/administrasi).

---

## [3.2.8] — 2 Desember 2026

### Perbaikan
- **Tabel BKU tidak lagi "hilang separuh" setelah edit uraian + Enter** — batas render bertahap (120 baris) kini hanya di-reset saat ganti bulan/tahun, bukan setiap data diperbarui (edit, refetch, muat lagi). Berlaku juga untuk Buku Pembantu Tunai dan Bank.
- **Urutan Bunga Bank, Pajak Bunga, dan biaya admin bank mengikuti urutan entri ARKAS** di akhir tanggal — sebelumnya baris tanpa no. bukti ini melayang ke atas tanggal. Tarik/Setor Tunai, Pergeseran, dan baris saldo tetap di awal tanggal; pajak tetap menempel induknya.
- **Hasil pencarian/filter BKU tidak lagi tertukar dengan query sebelumnya** saat input berubah cepat — respons permintaan usang diabaikan.
- **Tombol "Muat data lagi"** (view SEMUA, tahun dengan ≥ 5.000 baris) memakai offset yang benar sehingga tidak menambah baris ganda.


---

## [3.2.7] — 2 Desember 2026

### Fitur Baru
- **Template Checklist SPJ per daerah** — pilihan di Pengaturan → Data Pejabat Sekolah: *Nasional — Susunan SPJ BOS 2026*, *form ceklist verifikasi SPJ Dindikpora*, atau *Checklist Referensi Gabungan*. Lampiran A2 mengikuti template terpilih: judul form, kolom No/Uraian/Cek List/Keterangan (kosong untuk dicentang verifikator), catatan, dan tanda tangan verifikator bila ada. Dokumen SIPLAH tetap dilampirkan.
- **Checkbox "Lampiran Checklist SPJ"** di halaman Bukti Transaksi — tentukan apakah halaman checklist ikut tercetak di setiap A2 (ketentuan lampiran tiap kabupaten/kota berbeda). Pilihan tersimpan di perangkat dan berlaku juga di halaman Cetak Kwitansi A2.
- **Template checklist tambahan: Checklist Referensi Gabungan** — satu pilihan yang menggabungkan tiga dokumen referensi checklist SPJ (label dinas rangkap 4, lampiran SPJ BOS, kelengkapan LPJ BOS); butir kategori sama digabung dan ambang mengikuti sumber masing-masing (kolom Cek List/Keterangan, tanpa tanda tangan verifikator).
- **Checklist nasional ditambah butir umum** dari ketiga referensi tersebut: bukti transfer CMS & daftar hadir honor GTT/PTT, fotokopi KTP tenaga, dokumentasi proses tukang (0%–50%–100%), surat konfirmasi kesanggupan serta materi/foto narasumber–pelatih, notulen, undangan/brosur & RAB diklat, tanda terima konsumsi dan foto makanan, foto barang yang diservis, SPK & CMS pada SPJ SIPLAH, foto majalah, serta bukti pengadaan barang/jasa bertingkat sebagai butir opsional. Ambang BOS 2026 (mis. BAST 10–50 jt) tidak diubah.
- **Baris PPh 4(2) pada panel pajak A2** — pajak sewa tanah/bangunan (10%) yang dipungut di ARKAS kini tampil di A2 dan mengurangi Jumlah Bersih.
- **Tiga jenis checklist baru** — Belanja Hadiah Lomba, Belanja Kursus Singkat/Pelatihan (termasuk pengiriman peserta), dan Biaya Transfer Keuangan/Administrasi Bank.
- **Checklist nasional diperkaya** — butir Lampiran rangkap 3, bukti setoran PPh 22 untuk pembelian > Rp 2 jt, pakta integritas + kuitansi perjalanan dinas, SPTJ PA/PPTK/penyedia & surat pernyataan verifikasi PPK pada SPJ SIPLAH, KTP/NPWP/rekening & No. HP penyedia pada makan minum, dokumen harga pembanding pada modal 25–50 jt, dan lainnya.

### Perbaikan
- **Pemetaan checklist kini berdasar kode rekening resmi** — seluruh 280 kode belanja format BOS dipetakan eksplisit; fallback lama yang memasukkan semua kode jasa tenaga (5.1.02.02.01.*) ke "Jasa Tenaga Administrasi" dihapus. Registrasi/Keanggotaan (0066), Lembur (0071), Tagihan (0059–0065), Jasa Pelaksanaan Transaksi Keuangan (0042), Kursus/Pelatihan, Sewa Gedung/Tanah, Pakaian Dinas, Makan Minum, dan Bahan Cetak tidak lagi salah checklist.
- **Pajak tampil di A2 dari "Cetak A2" per rekening / Cetak Semua A2** — sebelumnya PPN, PPh 21, PPh 23, PPh 4(2), dan Pajak Daerah selalu kosong pada jalur tersebut; kini dibaca dari baris Pungut Pajak ARKAS per grup rekening.
- **Hitung ulang pajak PPh 4(2) untuk baris pajak bersaldo 0** — memakai 10% bila terkait sewa tanah/bangunan (sebelumnya selalu 2%).

### Peningkatan
- Kartu ringkasan BKU berlabel **"Pengeluaran {bulan}"** (sebelumnya "Belanja") sesuai isi kolom — total pengeluaran, bukan belanja riil.
- Tombol **Cetak Bukti** di kartu Nota Group dihapus — dokumen Bukti Pengeluaran tetap dapat dicetak dari halaman Cetak Kwitansi A2.


---

## [3.2.6] — 24 November 2026

### Perbaikan
- **Draft RKAS tidak lagi tampak kosong setelah pindah tahun** — pindah tahun kembali ke versi Awal; sebelumnya versi terpilih dari tahun sebelumnya (mis. Pergeseran 5) tetap terbawa sehingga draft tahun tujuan (mis. 2027) tampak kosong padahal datanya ada

---

## [3.2.5] — 24 November 2026

### Perbaikan
- **Halaman RKAS kembali tampil di aplikasi terpasang** — sejak 3.2.0 modul pendukung `rkas-revisions` tidak ikut terkemas, sehingga seluruh handler RKAS (versi, item, pagu, realisasi) gagal dimuat dan halaman tampak kosong; modul kini ikut terkemas
- **Pembacaan database menunggu & mencoba ulang** bila aplikasi ARKAS sedang membuka database — halaman RKAS/BKU tidak lagi kosong saat keduanya terbuka bersamaan
- **Log diagnostik loader** — registrasi handler proses utama dicatat ke file (loader-log.txt) di dua lokasi agar kegagalan muat bisa didiagnosis

---

## [3.2.4] — 24 November 2026

### Perbaikan
- **Cek update kini via feed publik tanpa kredensial** — updater tidak lagi gagal diam-diam karena konfigurasi lama; aplikasi beta/stabil sama-sama akan menerima rilis terbaru

---

## [3.2.3] — 24 November 2026

### Perbaikan
- **Kegagalan memuat RKAS kini tampil di layar** dengan pesan yang jelas + tombol Coba Lagi (tidak lagi senyap) — agar penyebab halaman kosong langsung terlihat

---

## [3.2.2] — 24 November 2026

### Perbaikan
- **Pembacaan database menunggu & mencoba ulang** bila aplikasi ARKAS sedang membuka database — halaman RKAS/BKU tidak lagi kosong saat keduanya terbuka bersamaan
- Termasuk seluruh perbaikan & fitur 3.2.1 (PAGU ARKAS terdeteksi, kartu ringkasan tahun draft, SSH 2027, proteksi draft, saldo tunai akurat, duplikat nota multi-item, daftar barang lengkap)

---

## [3.2.1] — 23 November 2026

### Fitur Baru
- **PAGU ARKAS otomatis terdeteksi** untuk tahun yang kertas kerjanya sudah diaktivasi — tidak lagi bertanda "pagu sementara"; pensil pagu hanya tampil untuk pagu manual
- **Kartu ringkasan RKAS tampil juga untuk tahun draft** — realisasi Rp 0 sampai tahun berjalan, layout lengkap seperti tahun resmi
- **Katalog Standar Harga terbaru** — 15.155 item (SSH/HSPK/ASB/SBU) terintegrasi di pencarian Standar Harga & form tambah item RKAS, dengan badge SSH 2027
- **Fallback referensi kegiatan/rekening** — tahun baru yang belum punya referensi otomatis memakai tahun terakhir
- **Peringatan "perubahan belum disimpan"** saat menutup/reload aplikasi, pindah tahun, atau pindah versi

### Perbaikan
- **Saldo tunai Register Penutupan Kas & BKU** — dihitung dari kumulatif kas tunai resmi (bukan heuristik uraian), akurat di Register & kartu BKU
- **Peringatan duplikat no. bukti** — tidak lagi salah tandai nota multi-item (deteksi per nota/id_kas_nota, satu nota = satu penggunaan)
- **Daftar barang form tambah item** — memuat seluruh item kode rekening (sebelumnya maksimal 200); pencarian aktif setelah 3 huruf

---

## [3.2.0] — 23 November 2026

### Fitur Baru
- **PAGU ARKAS otomatis terdeteksi** untuk tahun yang kertas kerjanya sudah diaktivasi — tidak lagi bertanda "pagu sementara"; pensil pagu hanya tampil untuk pagu manual
- **Kartu ringkasan RKAS tampil juga untuk tahun draft** — realisasi Rp 0 sampai tahun berjalan, layout lengkap seperti tahun resmi
- **Katalog Standar Harga terbaru** — 15.155 item (SSH/HSPK/ASB/SBU) terintegrasi di pencarian Standar Harga & form tambah item RKAS, dengan badge SSH 2027
- **Fallback referensi kegiatan/rekening** — tahun baru yang belum punya referensi otomatis memakai tahun terakhir
- **Peringatan "perubahan belum disimpan"** saat menutup/reload aplikasi, pindah tahun, atau pindah versi

### Perbaikan
- **Saldo tunai Register Penutupan Kas & BKU** — dihitung dari kumulatif kas tunai resmi (bukan heuristik uraian), akurat di Register & kartu BKU
- **Peringatan duplikat no. bukti** — tidak lagi salah tandai nota multi-item (deteksi per nota/id_kas_nota, satu nota = satu penggunaan)
- **Daftar barang form tambah item** — memuat seluruh item kode rekening (sebelumnya maksimal 200); pencarian aktif setelah 3 huruf

---

## [3.1.0] — 4 November 2026

### Fitur Baru
- **Asisten Tutup Bulan ARKAS** (BA Rekonsiliasi → tab TUTUP BULAN) — siapkan angka Bunga Bank & Pajak Bunga untuk dialog tutup bulan ARKAS; checklist pra-tutup: status & urutan bulan, nota SIPLAH tanpa PPN, aturan pecah nota (nota manual ber-PPN > Rp 2.220.000/bulan per kegiatan+rekening), hutang pajak, dan pengingat pajak daerah (belanja rekening kena SSPD belum dicatat). Ringkasan bulan: jumlah transaksi, penerimaan, belanja, pajak dipungut/disetor, saldo akhir. Sadar status: pratinjau pasca-tutup vs periksa pra-tutup; bulan masa depan tidak bisa dipilih.
- **Pembanding Saldo ARKAS ⇄ Rekening Riil** (tab BA REKONS) — dua angka berdampingan per periode + selisih (= pajak dipungut belum disetor) dengan penjelasan singkat.
- **Asisten Tutup Tahun** — status 12 bulan, pratinjau Saldo Awal tahun baru saat SIAP KONVERSI, pengingat akun konversi (NPSN+tahun/koreg), device binding harddisk, dan tenggat BOS Kinerja 2 tahun.
- **Tahap Pencairan Dana** — dari tabel salur ARKAS per sumber dana: tahap, tanggal persetujuan, nilai bersih, potongan silpa/carry over.
- **Kalkulator pajak otomatis** di Input Pajak Manual — Pajak Daerah 10%, PPN 11%→12% (mulai 2025, opsi harga termasuk pajak/gross-up), PPh 23 & PPh 4(2) 2%; kolom nominal kini berformat titik ribuan.
- **Info revisi RKAS** — chip label Murni/Pergeseran/Perubahan per sumber dana di BA Rekonsiliasi (dekode is_revisi ARKAS).
- **Checklist SPJ sesuai Sosialisasi BOS 2026 Temanggung** — 23 jenis checklist dari PPTM resmi: tambah Belanja Sosialisasi/Bimtek, Belanja Pemeliharaan, Belanja Kursus/Pelatihan; Jasa Tenaga dipisah Kependidikan (0013) vs Administrasi/Kebersihan/Keamanan (0015/26/27/30/31); semua butir selaras dokumen resmi pemda.
- **Kode BOS Besar pada cetakan A2** — baris kode program–kegiatan–rekening di bawah Tahun Anggaran; input manual + checkbox on/off di Pengaturan → Data Pejabat Sekolah.
- **Kelompokkan per Rekening** — tombol pintar di Gabung Manual: pilih semua grup se-rekening sekaligus untuk digabung jadi satu nota A2.
- **Riwayat SIPLAH diperluas** — pencarian (invoice/toko/barang), filter bulan, ringkasan jumlah transaksi & total nilai.
- Pajak daerah mengenali Input Pajak Manual: status LUNAS / BELUM SETOR (hutang) dengan sisa.

### Perbaikan
- **Pajak menempel induknya di BKU** — urutan cetak: belanja A → Terima pajak A → Setor pajak A (tidak lagi tercecer di atas); berlaku di layar dan export PDF/Excel.
- **Gabung Manual diperbaiki** — belanja non-SIPLAH kini bisa digabung (sebelumnya hanya SIPLAH); tombol tidak lagi disable padahal grup sudah dipilih; grup tanpa no. bukti tampil dengan kode TX_ otomatis.
- **Buku Pembantu Tunai & Bank** — filter transaksi memakai matriks kanonik ARKAS (persis bku-tunai-q2 / bku-bank-q2), bukan tebakan uraian.
- **Urutan Cetak ARKAS** — toggle di BKU: urutkan tanggal → waktu entri → jenis transaksi, dengan saldo resmi cetakan dinas (bku-q2.sql); untuk mencocokkan layar dengan kertas cetakan.
- **Export BKU diperbaiki** — perbaikan error "options is not defined" pada PDF; pajak kini menempel induknya di export semua bulan.
- **Deteksi SIPLAH** — hanya berdasarkan flag `is_siplah = 1` di database ARKAS (bukan pola nomor invoice); transaksi non-SIPLAH tidak lagi salah dapat checklist SIPLAH.
- **Pencocokan checklist berbasis kode rekening** — kode rekening diperiksa lebih dulu (dari REKAPITULASI BELANJA PER KODE REKENING), uraian hanya fallback; memastikan checklist SPJ sesuai jenis belanja resmi.
- **Perjalanan Dinas lengkap** — tambah tiket pesawat/boarding pass, bukti hotel/penginapan, bukti sewa kendaraan, Daftar Pengeluaran Riil, dan uang transport peserta.
- **Belanja Modal** — PPh pasal 22 (bukan pasal 23); Berita Acara serah terima kepada PPTK.
- **Belanja Online** — tambah Surat Pesanan, Bukti Tagihan, Bukti Serah Terima, Undangan, Daftar Hadir, Foto Kegiatan.
- **Belanja Tagihan** — label diperbaiki dari "Jasa Kantor" menjadi "Belanja Tagihan"; hanya 2 butir sesuai PPTM.
- **Materai otomatis dihapus dari checklist** — PPTM tidak memiliki butir materai terpisah.
- **Blok Penutupan Buku** — tampil rapi di BKU bulanan dengan saldo Bank & Tunai berdasarkan matriks kanonik.
- **Rekening 5.1.02.03** — kini terpetakan ke Pemeliharaan (sebelumnya salah ke Bahan Pakai Habis).
- **Rekening 5.1.02.02.01.0027** — kini terpetakan ke Jasa Tenaga Administrasi (sebelumnya salah ke Honor Narasumber).

---

## [3.0.9] — 31 Oktober 2026

### Fitur Baru
- **Menu "Hutang Pajak"** — daftar pajak yang dipotong dan belum disetorkan, dikelompokkan per bulan. Pelunasan dicatat lewat transaksi Setor Pajak di BKU.
- **Input Pajak Manual** — catat pajak yang tidak tercatat di ARKAS (Saldo Awal Tahun, Pajak Terlewat, Setor Pajak, Transaksi Manual) — lengkap dengan penjelasan tiap jenis.
- **Kini terintegrasi dengan SIPLAH Toko Ladang** — login otomatis lewat SSO belajar.id, kode keamanan (2FA) diminta langsung di aplikasi.
- **Jendela pembayaran lisensi yang tidak sengaja tertutup dapat dibuka lagi** — tautan pembayaran tersimpan dan tetap berlaku 24 jam.

### Perbaikan
- **Pajak yang dipotong dari belanja kini ikut terhitung di saldo laporan** — pajak yang sudah dipungut tetapi belum disetorkan tidak lagi "hilang" dari saldo BA Rekons & REKAP; saldo buku kini sama dengan rekening riil, dan begitu disetorkan saldo otomatis berkurang.