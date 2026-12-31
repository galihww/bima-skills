# Versi Claude: Skill untuk Proposal Penelitian BIMA

> **Halaman ini untuk pengguna Claude (claude.ai atau Claude Code).** Pakai Google Gemini? Buka [versi Gemini](../gemini/README.md). Kembali ke [halaman utama](../README.md).

Kumpulan enam skill Claude untuk membantu dosen menyusun proposal penelitian di BIMA Kemdiktisaintek, skema **Penelitian Dasar**, mengacu pada **Panduan Program Penelitian Tahun 2027** dan **SBM TA 2027 (PMK 54/2026 dan KMK 296/2026)**.

Skill ini netral topik. Skill ini bisa dipakai dosen dari semua disiplin: sains dan teknik, pertanian, kesehatan, sosial, ekonomi, hukum, pendidikan, humaniora, dan seni. Topik, metode, dan mitra tetap datang dari pengusul. Skill menyediakan struktur, aturan, dan cara memeriksa.

## Isi

| Skill | Kegunaan |
|---|---|
| [`bima-full`](skills/bima-full/SKILL.md) | Alur lengkap dari cek skema dan kelayakan sampai checklist siap unggah. Mulai dari sini jika menyusun dari nol. |
| [`bima-draf`](skills/bima-draf/SKILL.md) | Mendampingi penulisan isian A–I per bagian: pertanyaan pemandu, kerangka, penyuntingan bahasa, batas kata, dan deklarasi AI. |
| [`bima-bidang-strategis`](skills/bima-bidang-strategis/SKILL.md) | Memilih bidang strategis, butir rumusan masalah resmi Ditjen Risbang, bidang fokus RIRN, dan prioritas riset, lalu menulis Uraiannya. |
| [`bima-anggaran`](skills/bima-anggaran/SKILL.md) | Menyusun atau memeriksa RAB berbasis SBM 2027, termasuk batas honor tim, batas APC, dan pos terlarang. |
| [`bima-rekam-jejak`](skills/bima-rekam-jejak/SKILL.md) | Membaca profil SINTA, memilih karya yang relevan, memformat daftar pustakanya, dan menyiapkan kerangka rekam jejak serta peta jalan. |
| [`bima-review`](skills/bima-review/SKILL.md) | Memeriksa mandiri dengan rubrik 2027 tanpa mengunggah draf lengkap: administrasi, perkiraan skor substansi, konsistensi, dan sitasi. |

Setiap skill bisa dipakai sendiri. Jika semuanya terpasang, `bima-full` akan memakai skill lain untuk tahap yang sesuai.

## Cara 1: Pasang di claude.ai (web, desktop, atau ponsel)

1. Buka halaman [Releases](https://github.com/galihww/bima-skills/releases/latest) dan unduh ZIP yang namanya diawali **`claude-`**, misalnya `claude-bima-full.zip`. Disarankan unduh keenamnya. **Jangan pakai ZIP berawalan `gemini-`**, karena itu untuk Google Gemini. Jangan mengekstrak ZIP. Tautan unduh langsung: [claude-bima-full.zip](https://github.com/galihww/bima-skills/releases/latest/download/claude-bima-full.zip).
2. Di claude.ai, buka **Settings > Capabilities**. Pastikan **Code execution and file creation** aktif (pada tampilan baru bernama **Create and edit files**), karena skill memerlukannya.
3. Buka **Customize > Skills**, klik tombol **+**, pilih **+ Create skill**, lalu **Upload a skill**. Pilih satu file ZIP. Ulangi untuk setiap ZIP.
4. Pastikan setiap skill dalam keadaan aktif (toggle menyala).
5. Mulai percakapan baru, lalu minta misalnya: *"Dampingi saya menyusun proposal Penelitian Dasar BIMA 2027 tentang ..."*. Claude akan memakai skill yang cocok secara otomatis. Jika belum, sebut nama skillnya, misalnya *"Pakai skill bima-full ..."*.

Untuk memperbarui ke versi baru: di **Customize > Skills**, buka skill lama, matikan toggle-nya, klik **…** > **Delete**, lalu unggah ZIP versi baru.

Catatan: menurut [bantuan resmi Claude](https://support.claude.com/en/articles/12512180), Skills tersedia untuk paket Free, Pro, Max, Team, dan Enterprise. Akun gratis bisa memakainya, tetapi batas pemakaiannya lebih ketat untuk pekerjaan panjang seperti menyusun proposal. Pada paket Team dan Enterprise, admin organisasi mungkin perlu mengaktifkan code execution dan Skills di **Organization settings > Plugins & skills**. Letak menu bisa sedikit berbeda jika tampilan claude.ai diperbarui.

## Cara 2: Pasang sebagai plugin Claude Code

Jalankan dua perintah ini di Claude Code:

```
/plugin marketplace add galihww/bima-skills
/plugin install bima@bima-skills
```

Setelah itu keenam skill langsung tersedia. Untuk memperbarui ke versi terbaru, jalankan `/plugin marketplace update bima-skills`.

Alternatif tanpa plugin: salin folder di dalam `claude/skills/` ke `~/.claude/skills/` (untuk semua proyek) atau ke `.claude/skills/` di folder proyek Anda.

## Bahan yang perlu disiapkan pengguna

Skill tidak menyertakan dokumen resmi. Agar hasilnya akurat, unggah atau sediakan:

- PDF **Panduan Program Penelitian Tahun 2027** (atau versi yang lebih baru).
- PDF **KMK 296/2026 (rincian SBM TA 2027)** jika ingin menyusun RAB.
- Data pengusul: skema, ID SINTA, anggota tim, mitra, dan rencana riset.
- Bila ada, proposal yang pernah didanai dari bidang Anda sendiri sebagai contoh pola.

Jika Panduan atau SBM yang lebih baru tersedia, skill akan membacanya dan memakai ketentuan terbaru.

## Peringatan

- Panduan 2027 melarang mengunggah draf lengkap proposal ke platform AI dan melarang AI menyusun substansi ilmiahnya. Karena itu skill ini mendampingi per bagian (pertanyaan pemandu, kerangka, bahasa, pemeriksaan), dan pemakaiannya wajib ditulis di isian G, Deklarasi Bantuan AI.
- Skill ini alat bantu, bukan pengganti Panduan resmi. Selalu cocokkan hasil akhir dengan Panduan dan ketentuan LPPM di perguruan tinggi Anda.
- Bagian bertanda **[ASUMSI]** di dalam skill adalah aturan yang disimpulkan, bukan tertulis di Panduan. Periksa bagian itu dengan teliti.
- Data rekam jejak, angka anggaran, dan sitasi wajib diperiksa ulang oleh pengusul sebelum diunggah ke BIMA.

## Lisensi

© 2026 Galih Wasis Wicaksono. Isi repositori ini dilisensikan di bawah [Creative Commons Attribution 4.0 International (CC BY 4.0)](../LICENSE). Anda boleh memakai, menyalin, mengubah, dan membagikan ulang skill ini untuk keperluan apa pun, asalkan mencantumkan nama pembuat, tautan ke lisensi, dan keterangan bila ada perubahan.
