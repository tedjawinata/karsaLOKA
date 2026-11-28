# karsaLOKA

**Ngobrol dulu, punya rumah bareng-bareng kemudian.**

karsaLOKA adalah konsep media sosial hunian: ruang ngobrol informal bergaya Threads/Twitter tempat calon penghuni, komunitas, dan developer bertemu. Obrolan menjadi komitmen awal, komitmen menjadi kelompok, dan kelompok yang siap dapat dinilai developer untuk dibangunkan hunian bersama.

> **Status:** prototipe konsep (satu file HTML). Seluruh data, angka, dan hasil kredit di dalamnya adalah contoh, bukan data nyata.

## Tim pengembang

- **Galuh Kresnadian Tedjawinata**, Dosen Program Studi Arsitektur, Universitas Katolik Parahyangan (UNPAR)
- **Andrew William**, Mahasiswa Program Studi Arsitektur, Universitas Katolik Parahyangan (UNPAR)

## Latar belakang

Portal properti umumnya hanya memajang brosur bangunan. Calon pembeli mencari sendirian dan mengirim berkas berulang, developer mengeluarkan biaya iklan untuk peminat yang belum tentu siap, dan komunitas yang punya niat tinggal bersama tidak memiliki wadah. karsaLOKA membalik alurnya: pengguna membangun profil dan komunitas lebih dulu, lalu developer mendekati mereka.

## Cara kerja

1. **Ngobrol:** linimasa informal untuk mencari tetangga idaman, berbagi tips, dan bertanya kepada developer.
2. **Berkumpul:** bergabung ke grup komunitas berdasarkan kota, gaya hidup, dan rentang cicilan.
3. **Terverifikasi:** pengguna dapat memberi persetujuan untuk pengecekan skor kredit. Developer hanya melihat ringkasan (misalnya rentang cicilan), bukan dokumen pribadi.
4. **Deal:** developer menilai kesiapan komunitas, mengirim penawaran, dan AI Agent mendampingi proses negosiasi.

## Fitur pada prototipe

**Mode Pengguna**
- Linimasa dengan kiriman, tag gaya hidup, like, repost, dan balasan
- Komunitas: jelajah dan gabung ke grup
- Skor Kredit: estimasi instan (plafon, cicilan nyaman, status layak KPR) yang berubah saat slider digeser, plus simulasi pengecekan dengan persetujuan pengguna
- Deal Room: dibuka dengan satu penawaran aktif dari developer mitra BTN (kecocokan, estimasi cicilan KPR BTN, tombol Terima & Buka Akses Brankas), tahapan kesepakatan, dan chat dengan pendampingan AI
- Profil dan **Paspor Hunian** dua lapis: profil publik dan brankas terenkripsi, verifikasi otomatis via e-KYC / Open Banking (simulasi), dan pengajuan Pre-Approved KPR BTN
- Tabungan DP: pelacak progres DP berbasis Tabungan BTN
- Halaman grup patungan lahan: simulasi KPR Kolektif / Koperasi BTN

**Mode Developer** (tema gelap)
- Dasbor analitik: probabilitas deal per komunitas dengan interval kepercayaan, corong konversi, distribusi unit terserap, tren permintaan beserta proyeksi, faktor penentu probabilitas, dan peta panas permintaan
- Kolam Komunitas: penyaringan dan pengurutan berdasarkan skor AI, kesiapan kredit, dan ukuran kelompok
- Pengiriman penawaran dan Deal Room
- Profil developer dengan kriteria komunitas yang dicari

**AI Agent**
- Pembaca algoritma pengguna, komunitas, dan developer, serta pendamping proses deal
- Tombol chat mengambang yang jawabannya menyesuaikan mode dan data yang sedang tampil

## Integrasi ekosistem BTN (konsep)

karsaLOKA dirancang menyatu dengan ekosistem KPR BTN sebagai mitra pembiayaan utama:

- **Pre-Approved KPR BTN:** setelah brankas terenkripsi lengkap (KTP, NPWP, slip penghasilan, skor kredit) dan pengguna mengizinkan akses bank, pengguna dapat mengajukan pra-persetujuan. Developer hanya melihat status "Pre-Approved BTN" beserta jumlah anggota per komunitas, tanpa dokumen pribadi.
- **Pelacak Tabungan DP berbasis Tabungan BTN:** progres DP terbaca otomatis dan tampil sebagai sinyal komitmen (persentase, bukan saldo), lengkap dengan proyeksi waktu mencapai target.
- **KPR Kolektif / Koperasi BTN:** untuk kelompok patungan lahan, misalnya Patungan Lahan Lembang. Anggota membentuk koperasi, lalu proyek dibiayai bersama. Prototipe menyediakan simulasi plafon, DP, dan cicilan per anggota.

Seluruh angka (plafon, bunga contoh 7,5%/tahun, tenor) adalah simulasi. Ini konsep untuk BTN Housingpreneur 2026 dan bukan produk resmi PT Bank Tabungan Negara.

## Privasi dan data

Arsitektur privasi dua lapis:

- **Lapisan 1, profil publik:** usia, profesi, kota target, tag gaya hidup, dan rentang cicilan terverifikasi. Dapat dibaca algoritma dan developer.
- **Lapisan 2, brankas terenkripsi:** KTP, NPWP, slip penghasilan, dan hasil cek kredit. Tidak pernah terlihat developer. Pihak pembiayaan hanya dapat membacanya atas persetujuan pengguna untuk satu pengajuan, dan izin dapat dicabut.

Rancangan mengacu pada UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi.

**Catatan skor kredit:** pada produk nyata, pengecekan data kredit (SLIK OJK) dilakukan melalui kemitraan dengan lembaga jasa keuangan atau penyelenggara yang berizin dan dengan persetujuan eksplisit pengguna. Di prototipe ini hasilnya hanya simulasi.

## Model bisnis

- Gratis bagi pengguna dan komunitas agar pertumbuhan viral
- Langganan dasbor developer
- Komisi atas deal yang terkonversi, termasuk rujukan KPR BTN
- Layanan fase hunian bersama (legalitas kelompok, notaris digital, kurasi lahan)

## Strategi exit

- **Jalur utama:** platform dijual kepada pihak yang berminat (misalnya bank, grup developer, portal properti, atau perusahaan proptech).
- **Jalur cadangan:** bila tidak ada peminat, algoritma AI Agent dan datanya dilisensikan atau dijual. Data yang dilepas terbatas pada data teragregasi dan anonim, sesuai persetujuan pengguna dan UU PDP.

## Cara menjalankan

Tidak perlu instalasi. Buka `karsaLOKA.html` di peramban modern. Halaman ini berdiri sendiri (HTML, CSS, dan JavaScript tanpa pustaka) dan hanya memuat font Poppins dari Google Fonts.

Data bersifat sementara dan kembali ke awal saat halaman dimuat ulang.

## Keterbatasan prototipe

- Angka probabilitas berasal dari model contoh (regresi logistik sederhana dan distribusi binomial), bukan data pasar nyata.
- AI Agent pada prototipe berbasis aturan, bukan model bahasa sungguhan.
- Unggah berkas, verifikasi kredit, dan penawaran developer adalah simulasi.

## Rujukan konsep

Berangkat dari konsep HUNIA: jejaring sosial dan paspor hunian (BTN Housingpreneur 2026), yang dikembangkan menjadi karsaLOKA.