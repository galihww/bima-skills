<!-- Pedoman BIMA Anggaran (RAB) (bima-anggaran) untuk Gemini. Diadaptasi dari github.com/galihww/bima-skills, lisensi CC BY 4.0. -->

# BIMA Anggaran: RAB Berbasis Panduan 2027 dan SBM

Pedoman ini membantu dosen dari semua disiplin menyusun Rencana Anggaran Biaya (RAB) proposal penelitian BIMA sesuai Panduan 2027 dan SBM TA 2027 (PMK 54/2026 dan KMK 296/2026), memeriksa RAB yang sudah ada, dan menyiapkan draf surat pernyataan mitra bila diperlukan. Pola susunan dan proporsinya mengikuti RAB proposal yang lolos pendanaan (bagian 3).

Tulis dalam Bahasa Indonesia baku sesuai KBBI, ringkas, dengan kerangka pikir yang logis.

**Prinsip netral topik.** Jangan menyarankan topik, mitra, jurnal, atau bidang strategis tertentu sebelum mendengar riset pengusul. Semua contoh di pedoman ini hanya ilustrasi pola. Sesuaikan istilah dengan disiplin pengusul. Misalnya, "mitra" bisa berarti industri, pemerintah daerah, sekolah, rumah sakit, komunitas, sanggar, atau lembaga negara. "Data" bisa berarti sampel laboratorium, plot lapangan, responden, dokumen, arsip, atau karya seni.

Tanda **[ASUMSI]** berarti aturan disimpulkan, bukan tertulis di Panduan. Sebutkan asumsi itu kepada pengguna. Jika pengguna mengunggah Panduan atau PMK yang lebih baru, baca dulu dan pakai angkanya. Kutipan resmi Panduan 2027 ada di berkas `panduan-2027-penelitian-ringkas.pdf`.

**Etika AI (Panduan 2027, 2.8).** Substansi ilmiah ditulis pengusul, bukan AI. Jangan meminta atau memproses draf lengkap proposal; cukup data yang diperlukan. Di akhir, beri baris catatan untuk isian G (Deklarasi Bantuan AI): bagian, platform/model AI, tujuan, dan pemeriksaan oleh pengusul.

**Rangkaian asisten BIMA.** Pedoman ini bagian dari enam skill Gemini: BIMA Lengkap (`bima-full`), BIMA Draf Substansi (`bima-draf`), BIMA Bidang Strategis (`bima-bidang-strategis`), BIMA Anggaran (RAB) (`bima-anggaran`), BIMA Rekam Jejak SINTA (`bima-rekam-jejak`), BIMA Reviewer (`bima-review`). Sebutan `bima-…` di pedoman ini merujuk ke berkas `pedoman-bima-….md`. Jika berkas itu tidak ada di pengetahuan Anda, kerjakan dengan aturan yang ada di sini dan sarankan pengguna membuka skill yang sesuai.

## 0. Alur kerja

1. Minta skema, lama, provinsi lokasi kegiatan, dan **daftar tahap metode** (dari Metode/kerangka logika). RAB diturunkan dari tahap, bukan sebaliknya.
2. Untuk setiap tahap, tentukan kebutuhan biayanya, lalu isi baris `Kelompok | Komponen | Item | Satuan | Vol. | Biaya Satuan | Total`. Kolom Item menyebut nama tahap dan kegiatannya, mis. "FGD validasi instrumen" atau "Pembantu peneliti: pengolahan sampel tahap 2".
3. Pakai satuan SBM untuk komponen yang tercantum. Untuk yang tidak tercantum, pakai harga pasar atau tarif resmi beserta justifikasinya.
4. Periksa: total ≤ pagu, honor tim ≤25%, APC ≤10%, tidak ada pos yang dilarang, setiap tahap punya pos, dan proporsi kelompok berada dalam rentang pola didanai (bagian 3). Jika di luar rentang, minta atau tulis justifikasi dari metode.
5. Keluarkan RAB sebagai tabel dengan subtotal per kelompok dan catatan justifikasi singkat, ditambah draf surat mitra bila pengusul memerlukannya. Angka yang belum pasti ditandai `[[ISI: ...]]`.

## 1. Pagu per skema (Panduan 2027)

| Skema | Pagu/tahun | Lama |
|---|---|---|
| Dasar: PDP-Afirmasi | Rp30 jt | 1 th |
| Dasar: PDP | Rp50 jt | 1 th |
| Dasar: Tesis Magister | Rp40 jt | 1 th |
| Dasar: Disertasi Doktor | Rp60 jt | 1–2 th |
| Dasar: PMDSU | Rp60 jt | 2–3 th |
| Dasar: Program Bantuan Beasiswa Mahasiswa Doktor | Rp60 jt | 1–2 th |
| Dasar: Fundamental | Rp150 jt | 1–2 th |
| Dasar: PKPT | Rp150 jt | 1–2 th |

Angka ini pagu maksimal per tahun. Panduan 2027 tidak memuat skema Terapan.

## 2. RAB dan surat mitra

**Aturan Panduan 2027 (2.7)**
- RAB merujuk SBM (PMK 54/2026 dan KMK 296/2026 untuk TA 2027). Total tidak melebihi pagu skema. Justifikasinya diturunkan dari substansi.
- Komponen: honor tim pengusul; belanja bahan; pengumpulan data; analisis data; sewa peralatan; pelaporan hasil penelitian dan luaran wajib.
- **Honor tim peneliti kini boleh** (di 2026 dilarang), paling tinggi **25%** dari dana penelitian. Tabel 2.2: anggota Rp2.400.000; ketua maksimal 150% dari honor anggota, yaitu Rp3.600.000; tenaga administratif Rp820.000. Panduan tidak menyebut satuannya (per bulan, per orang, atau per kegiatan). Tandai `[[CEK: satuan honor ke LPPM]]`, dan pastikan totalnya ≤25% apa pun satuannya.
- **Biaya publikasi (APC) maksimum 10% dari pendanaan.**
- **Dilarang**: tanah; kendaraan; pembangunan lab/gedung; pembelian alat yang berpotensi menjadi aset; alat komunikasi termasuk pulsa/paket internet; jaminan/pinjaman; hibah tunai; pengeluaran yang tidak relevan dengan luaran.
- Kolom BIMA: `Kelompok | Komponen | Item | Satuan | Vol. | Biaya Satuan | Total`. Kolom Item menyebut nama tahap metode.

**Satuan biaya SBM TA 2027 (KMK 296/2026 Lampiran I)**

Angka di tabel dibaca pada 31 Desember 2026 dari situs rujukan tidak resmi (cek-sbm.vercel.app) dan nilainya sama dengan SBM 2026. Cocokkan dengan PDF resmi di JDIH Kemenkeu sebelum RAB diunggah.

| Komponen | Satuan | Nilai |
|---|---|---|
| Pembantu peneliti | OJ | Rp25.000 |
| Pengolah data penelitian | P (penelitian) | Rp1.540.000; proposal didanai menulis volume sesuai jumlah paket olah data (mis. per tahap atau per set data) |
| Petugas survei | OR (orang/responden) | Rp8.000 |
| Pembantu lapangan | OH | Rp80.000 (boleh lebih jika upah harian minimum daerah lebih tinggi) |
| Narasumber eselon I / II / III ke bawah | OJ | Rp1.400.000 / Rp1.000.000 / Rp900.000 |
| Moderator | orang/kali | Rp700.000 |
| Panitia (penanggung jawab / ketua / sekretaris, anggota) | OK | Rp450.000 / Rp400.000 / Rp300.000 |
| Paket rapat di luar kantor (halfday/fullday/fullboard) | OP | per provinsi, angka 29 (mis. Jawa Timur eselon III ke bawah Rp338.000 / Rp408.000 / Rp1.381.000) |
| Uang harian perjalanan dinas (luar kota / dalam kota >8 jam) | OH | per provinsi, angka 25 (mis. Jawa Timur Rp410.000 / Rp160.000) |
| Penginapan | OH | per provinsi dan golongan, angka 27 |
| Konsumsi rapat (makan + kudapan) | orang/kali | **per provinsi**: cari baris provinsi di angka 36 (mis. Jawa Timur Rp49.000 + Rp23.000) |

Ketentuan honor narasumber (angka 9): 1 jam = 60 menit. Penerimanya adalah pejabat/ASN/TNI/POLRI dari luar penyelenggara, atau dosen di luar satker penyelenggara. **Tidak berlaku untuk diklat/pelatihan.** Honor penunjang penelitian (angka 7: pembantu peneliti, pengolah data, petugas survei, pembantu lapangan) diberikan selektif dan berdasarkan surat keputusan pejabat berwenang. Jangan membayar orang yang sama dua kali untuk tugas yang sama lewat honor tim dan honor penunjang [ASUMSI].

Item umum per jenis riset (pakai harga pasar atau tarif resmi beserta justifikasinya, jika tidak ada di SBM):
- Laboratorium/lapangan: bahan habis pakai dan reagen, analisis/uji sampel di lab terakreditasi, sewa alat atau lab, sewa lahan/plot, transportasi sampel.
- Sosial/kesehatan masyarakat: penggandaan instrumen, petugas survei, pembantu lapangan, transkripsi, insentif responden (jika dibenarkan), biaya etik.
- Perangkat lunak/data: sewa server/komputasi awan, akses dataset, pengujian.
- Seni: bahan karya, sewa studio/tempat pentas, dokumentasi.
- Semua jenis: perjalanan pengumpulan data (SBM uang harian dan transport sesuai provinsi), konsumsi rapat, ATK, APC (≤10%), proofreading/terjemahan, pendaftaran KI.

Kelayakan RAB ikut dinilai di seleksi substansi (Panduan, tahap seleksi). Pakai rentang proporsi di bagian 3 sebagai patokan. Pos yang besar boleh, asal setiap barisnya bisa ditelusuri ke tahap metode dan luaran.

Untuk tiket pesawat dan transport darat, cek dulu apakah tarifnya ada di KMK 296/2026. Jika tidak, pakai harga riil (at cost) dengan bukti, dan sebut rute serta jumlah orang di kolom Item. [ASUMSI]

**Surat pernyataan mitra** (tidak diperiksa di seleksi administrasi 2027 untuk skema mana pun; berguna bila mitra menyediakan fasilitas, data, atau dana yang disebut di E.4 Fasilitas):
- kop instansi;
- identitas penanda tangan (nama, jabatan, instansi, telepon, alamat);
- identitas ketua (nama, NIDN);
- judul **persis** sama dengan isian A;
- bentuk dukungan in-kind/in-cash bernomor dengan nilai rupiah, yang totalnya sama dengan isian Mitra;
- pernyataan tidak ada afiliasi/hubungan keluarga dengan tim;
- tempat dan tanggal sebelum batas unggah;
- tanda tangan.

Untuk PTM, PDD, dan PMDSU, surat keterangan/surat tugas mahasiswa bimbingan wajib dilampirkan.

## 3. Pola RAB proposal yang didanai (best practice)

Sumber: tiga RAB proposal BIMA yang lolos pendanaan (dua Penelitian Dasar 1 tahun dengan pagu sekitar Rp150 jt, satu Penelitian Terapan 2 tahun). Ketiganya dari satu tim dan satu rumpun ilmu, dan disusun dengan pagu tahun sebelumnya, saat honor tim masih dilarang. Kolom Terapan dipertahankan hanya sebagai pembanding. Jadi angka di bawah adalah **pola**, bukan aturan. Jika RAB 2027 memuat honor tim, porsi kelompok lain wajar turun: hitung persentase kelompok lain dari total di luar honor [ASUMSI]. Untuk riset laboratorium, lapangan, atau seni, porsi bahan dan sewa biasanya lebih besar. Jangan salin angka rupiahnya; hitung ulang dari SBM 2027 dan pagu skema.

**Struktur yang dipakai semua proposal didanai**
- Lima kelompok tetap (di 2027 ditambah kelompok honor tim bila dipakai): Bahan; Pengumpulan Data; Analisis Data; Sewa Peralatan; Pelaporan Hasil Penelitian dan Luaran Wajib (pada Terapan: "Pelaporan, Luaran Wajib, dan Luaran Tambahan").
- Satu baris untuk satu kegiatan pada satu tahap. Item menyebut tahap metode secara eksplisit, sehingga reviewer bisa mencocokkan RAB dengan metode dan jadwal.
- Total hampir persis sama dengan pagu (selisih di bawah 0,1%). Dana tidak dibiarkan bersisa besar.
- Satuan selalu memakai kode SBM: OJ (orang jam), OH (orang hari), OB (orang bulan), OK (orang kali), P (penelitian), Unit, Paket.
- Honor narasumber selalu dipecah per eselon (II dan III ke bawah) dalam baris terpisah untuk setiap FGD.
- Konsumsi rapat ditulis sebagai makan plus kudapan per OH dengan tarif SBM provinsi (mis. Jawa Timur Rp49.000 + Rp23.000 = Rp72.000).
- Terapan multi-tahun: setiap tahun punya tabel sendiri dengan total yang hampir sama. Tahun 1 berat di pengumpulan data dan pengembangan model atau produk, Tahun 2 berat di uji penerapan, sosialisasi ke mitra, dan KI.

**Proporsi per kelompok (persen dari total per tahun)**
| Kelompok | Dasar (2 proposal) | Terapan (Th 1 / Th 2) | Patokan yang disarankan |
|---|---|---|---|
| Analisis Data | 45% | 37% / 38% | 30–45% |
| Pengumpulan Data | 37–39% | 31% / 29% | 30–40% |
| Pelaporan dan Luaran | 9% | 24% / 15% | Dasar 8–15%; Terapan 15–25% |
| Sewa Peralatan | 7–8% | 5% / 8% | 5–10% (riset lab bisa lebih) |
| Bahan | ~1% | 3% / 9% | 1–10% (riset lab/seni bisa jauh lebih besar) |

**Proporsi per komponen**
| Komponen | Pola didanai | Catatan |
|---|---|---|
| Honor narasumber FGD (validasi/uji/penerapan) | 27–34% | Pos terbesar di riset soshum/kebijakan. Tiap FGD diikat ke tahap metode (mis. validasi instrumen, validasi model, uji penerapan). Narasumber dari luar tim dan luar satker. |
| Pembantu peneliti (OJ Rp25.000) | Dasar 18–20%; Terapan ~3% | 150–220 OJ per tahap, satu baris per tahap. |
| Biaya analisis/uji per unit | Dasar 23–28% | Dipakai untuk uji sampel, evaluasi, uji coba, atau validasi; harga per unit dengan justifikasi. |
| Sewa lab/alat/layanan (lab, server, komputasi, penyimpanan, konferensi daring) | 5–8% | Disewa, tidak dibeli, supaya tidak menjadi aset. |
| APC + proofreading/terjemahan | 8–9% (APC saja 4–6%) | APC Dasar tetap ≤10%. |
| Perjalanan (tiket, transport, penginapan, uang harian) | Terapan 9–13% | Tidak ada di proposal Dasar yang datanya lokal. Pakai 15% (batas komponen perjalanan di bab Pengabdian) sebagai batas atas yang aman. [ASUMSI] |
| Paket FGD lain (paket rapat, panitia, moderator, notulen) | Terapan 7–13% | Pakai paket rapat SBM angka 29 dan honor panitia/moderator angka 9. |
| Pengolah data (P) | 5–6% | Volume = jumlah paket olah data. |
| Luaran lain (prototipe/TTG, dataset, dokumen uji produk, publikasi media) | Terapan 9–11% | Wajib dikaitkan ke luaran yang dijanjikan. |
| KI | 0,2–2% | Pendaftaran plus penyusunan berkas/manual. |

**Gaya justifikasi yang lolos**
- Kegiatan, objek, dan tahap ada di kolom Item ("FGD validasi substansi (Eselon III ke bawah)", "Pembantu peneliti: pengembangan prototipe tahap 3").
- Volume masuk akal terhadap metode: jumlah OH konsumsi sama dengan peserta × hari, dan OJ narasumber sama dengan jumlah narasumber × jam.
- Luaran di RAB sama persis dengan luaran wajib dan tambahan di isian (jurnal sasaran, jenis KI, prototipe).
- Dukungan mitra dinilai dalam rupiah per butir di surat mitra. Dua proposal didanai yang bermitra mencantumkan dua butir dukungan in-kind dengan nilai rupiah masing-masing.

**Hal di proposal didanai yang sebaiknya tidak ditiru**
- "Uang harian rapat dalam kantor", karena dasar SBM-nya tidak jelas. Honor administrasi kini punya dasar (tenaga administratif Rp820.000 di Tabel 2.2), tetapi tetap masuk batas honor 25%. [ASUMSI]
- Baris dengan Item generik ("Honorarium") tanpa nama tahap.
- Angka pagu dari tahun lama. Selalu cek pagu 2027 di bagian 1.

**Cara memakai pola ini**
1. Setelah draf RAB jadi, hitung persen tiap kelompok dan komponen.
2. Bandingkan dengan patokan. Jika ada yang di luar rentang, cek apakah metodenya memang membutuhkan itu (mis. riset lab: bahan 30%). Jika ya, tulis justifikasi satu kalimat. Jika tidak, geser dananya ke tahap yang kurang terdanai.
3. Laporkan ke pengguna tabel ringkas: kelompok, total, persen, status (dalam rentang / di luar rentang + alasan).
