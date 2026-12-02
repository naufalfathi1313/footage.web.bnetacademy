# footage.web.bnetacademy

Foto, video, dan logo untuk website BNET Academy (dev: https://bnet.andikadevs.space).

**Tanda ✅ = file sudah ada di repo.** Yang belum ada tanda berarti masih dicari.

Daftar logo sekolah partner: [03-trusted-by/school-partner/DAFTAR-LOGO.md](03-trusted-by/school-partner/DAFTAR-LOGO.md)

Developer cukup cari **nama file** di tabel bawah untuk tahu foto itu dipasang di mana.

## Aturan nama file

```
NN-section_slot_opsiA.jpg
```

- **NN** = nomor urut section di website (01 = paling atas)
- Huruf kecil semua, pisah kata pakai `-`, pisah bagian pakai `_`, **tanpa spasi**
- Tiap slot ada **2 opsi**: `_opsiA` dan `_opsiB`. Yang dipilih Bu Zulfah tetap pakai nama itu, tidak perlu di-rename
- **Foto:** `.jpg`, landscape minimal **1920 px** sisi panjang (thumbnail kecil minimal 800 px)
- **Video:** `.mp4`, **landscape 16:9**, 1080p
- **Logo:** `.png` **latar transparan**, minimal 500 px, logo di tengah kanvas persegi yang sama ukurannya

## Struktur folder

```
Website BNET Academy/
├── README.md
├── 01-hero/
├── 02-jembatan/
├── 03-trusted-by/
│   ├── school-partner/
│   ├── company-partner/
│   └── government-partner/
├── 04-impact/
├── 05-ready/
├── 06-program-sekolah/
├── 07-keunggulan/
├── 08-job-connect/
│   ├── alumni/
│   └── best-project-pkl/
├── 09-mentor/
└── 10-mitra-industri/
```

## Daftar nama file

### 01-hero/ ("Siap kerja, bersama industri.")
| Nama file | Dipakai di |
|---|---|
| ✅ `01-hero_video-bg_opsiA.mp4` / `_opsiB.mp4` | Video background paling atas |

### 02-jembatan/ ("Kami membangun jembatan nyata antara sekolah dan industri")
| Nama file | Kartu |
|---|---|
| `02-jembatan_kurikulum_opsiA.jpg` | Kurikulum SMK yang selaras dengan kebutuhan industri |
| `02-jembatan_praktisi-mengajar_opsiA.jpg` | Praktisi industri mengajar langsung di ruang kelas |
| ✅ `02-jembatan_csr-esg.png` | Program CSR dan ESG dengan dampak terukur (foto "1 miliar" dari Bu Zulfah) |
| ✅ `02-jembatan_sertifikasi.png` | Sertifikasi internasional yang diakui secara global |
| ✅ `02-jembatan_portofolio_opsiA.jpg` | Portofolio project nyata sebelum lulus |
| `02-jembatan_upskilling-guru_opsiA.jpg` | Upskilling guru dengan standar industri |
| ✅ `02-jembatan_lms.png` | Belajar-mengajar lebih rapi lewat LMS sekolah |
| `02-jembatan_penempatan-kerja_opsiA.jpg` | Jalur penempatan kerja setelah lulus |

*(masing-masing juga ada `_opsiB.jpg`)*

### 03-trusted-by/ ("Dipercaya SMK mitra")
| Nama file | Isi |
|---|---|
| ✅ `school-partner/03-school_smkn-1-karawang.png` | Logo sekolah partner, satu file per sekolah. **59 dari 61 sudah ada**, belum: SMK PGRI Klari, SMKN 1 Tempel (lihat DAFTAR-LOGO.md) |
| `company-partner/03-company_nama-perusahaan.png` | Logo perusahaan partner |
| ✅ `government-partner/03-gov_kemendikdasmen.png` | Kemendikdasmen |
| ✅ `government-partner/03-gov_direktorat-smk.png` | Direktorat SMK |
| ✅ `government-partner/03-gov_lpdp.png` | LPDP |

*(logo tidak pakai opsi A/B)*

### 04-impact/ ("Angka yang membuat kami terus bergerak", 5 tab)
| Nama file | Tab |
|---|---|
| `04-impact_01-the-scale_opsiA.jpg` | The scale: 14.185 SMK di Indonesia |
| ✅ `04-impact_02-the-gap_opsiA.jpg` | The gap: 5 juta siswa SMK (tambah foto siswa kita) |
| ✅ `04-impact_03-our-bridge_opsiA.jpg` | Our bridge: siswa & guru aktif |
| `04-impact_04-the-result_opsiA.jpg` | The result: alumni langsung kerja |
| `04-impact_05-the-network_opsiA.jpg` | The network: mitra |

### 05-ready/ ("Ready." + tombol Tonton cerita)
| Nama file | Dipakai di |
|---|---|
| ✅ `05-ready_video_opsiA.mp4` | Video "Tonton cerita". **Pakai file yang sama dengan hero: `01-hero/01-hero_video-bg_opsiA.mp4`** (video Tefa SMKN 1 Plered), tidak diduplikat biar repo tidak berat |
| `05-ready_kolase-1_opsiA.jpg` s.d. `05-ready_kolase-4_opsiA.jpg` | 4 foto kecil di sekitar video |

### 06-program-sekolah/ ("School Digital Builder")
| Nama file | Program |
|---|---|
| `06-program_kelas-industri_opsiA.jpg` | Kelas Industri |
| `06-program_school-partner_opsiA.jpg` | BNET Academy School Partner (pengganti Sekolah Binaan) |
| `06-program_superlab_opsiA.jpg` | Superlab |
| ✅ `06-program_teaching-factory_opsiA.jpg` / ✅ `_opsiB.jpg` | Teaching Factory |
| `06-program_business-center_opsiA.jpg` | Business Center (baru) |

*(Kelas Binaan dihapus, tidak perlu foto)*

### 07-keunggulan/ ("Tujuh alasan memilih BNET Academy")
| Nama file | Alasan |
|---|---|
| `07-keunggulan_01-mentor-praktisi_opsiA.jpg` | Mentor praktisi industri berpengalaman dan bersertifikat |
| `07-keunggulan_02-kurikulum-standar_opsiA.jpg` | Kurikulum standar industri dan internasional |
| `07-keunggulan_03-sertifikasi_opsiA.jpg` | Sertifikasi BNET Academy dan internasional |
| `07-keunggulan_04-project-based_opsiA.jpg` | Pembelajaran berbasis proyek sebagai portofolio siswa |
| `07-keunggulan_05-teaching-factory_opsiA.jpg` | Model belajar Teaching Factory di sekolah |
| `07-keunggulan_06-upskilling-guru_opsiA.jpg` | Upskilling guru terstandar industri |
| `07-keunggulan_07-kewirausahaan_opsiA.jpg` | Program kewirausahaan dan bisnis |

*(Bu Zulfah minta 7–10 foto; kalau lebih, lanjut `08-…`, `09-…`, `10-…`)*

### 08-job-connect/ ("Dari kelas, ke dunia kerja")
| Nama file | Isi |
|---|---|
| `alumni/08-alumni_nama-lengkap_perusahaan.jpg` | Foto alumni yang sudah kerja, contoh `08-alumni_aditya-nugraha_pt-honda-prospect-motor.jpg` |
| `best-project-pkl/08-project_batch-NN_nama-project_opsiA.jpg` | Foto/slide Best Project PKL, contoh `08-project_batch-14_cyber-security-network_opsiA.jpg` (3–4 batch terakhir, ±2 project per batch) |

### 09-mentor/ ("Belajar dari yang ahli di bidangnya")
| Nama file | Isi |
|---|---|
| `09-mentor_nama-lengkap.jpg` | Foto tiap tutor/mentor/asesor, contoh `09-mentor_zulfah-haifa.jpg`. Portrait, latar & ukuran seragam |

### 10-mitra-industri/ ("Mitra industri tempat siswa PKL dan alumni bekerja")
| Nama file | Isi |
|---|---|
| `10-mitra_segmen_nama-mitra.png` | Logo mitra per segmen, contoh `10-mitra_hospitality_mercure.png`, `10-mitra_hospitality_resinda.png`, `10-mitra_rumah-sakit_rs-izza.png` |

*(Section Peta dan Dokumentasi Kelas Industri sudah oke, tidak perlu folder)*
