# Pustaka AI Skills — Mada Aditia Wardhana

Kumpulan kurasi `SKILL.md` terstruktur untuk mendukung ekosistem kerja **Dekan Fakultas Humaniora dan Kesehatan (FHK) Universitas Mulia**, dosen, periset Scopus/SLR, penulis akademik, konsultan manajemen/SDM, analis data (R, Jamovi, PLS-SEM, Bibliometrik), *synthetic data generator*, serta *web scraper*.

## Cara Pemanggilan di ChatGPT & Gemini
Sebutkan **Kode Skill** atau **Path Folder** di bawah ini saat memulai tugas (contoh: *"Gunakan skill **RS-02** untuk membandingkan 10 artikel jurnal ini"*).

---

## Katalog Skill Berdasarkan Peran & Bidang Kerja

### 01. Riset & Publikasi Ilmiah (`01-riset-publikasi/`)
| Kode | Nama Skill & Lokasi Folder | Fungsi Utama | Sumber Upstream |
| :--- | :--- | :--- | :--- |
| **RS-01** | `01-riset-publikasi/ai-research-wenyuchiou` | Peta induk alur kerja riset 8 tahap (*end-to-end research harness*) & integrasi alat riset. | [WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills) |
| **RS-02** | `01-riset-publikasi/literature-triage-matrix` | Menyusun matriks perbandingan 5–20 artikel jurnal (metode, sampel, keterbatasan, kontradiksi, & temuan). | [WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills) |
| **RS-03** | `01-riset-publikasi/gap-to-topic` | Menguji kelayakan *research gap* melalui 3 gerbang validasi (*open*, *contribution*, *feasibility*). | [WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills) |
| **RS-04** | `01-riset-publikasi/research-design-helper` | Merumuskan pertanyaan riset (*RQ*), hipotesis, kerangka konseptual, dan desain metodologi yang dapat diuji. | [WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills) |

### 02. Penulisan Akademik & Produksi Dokumen (`02-penulisan-akademik/`)
| Kode | Nama Skill & Lokasi Folder | Fungsi Utama | Sumber Upstream |
| :--- | :--- | :--- | :--- |
| **PN-01** | `02-penulisan-akademik/academic-writing-skills` | Mengaudit naskah dari pola bahasa AI, repetisi, dan *overclaim*, serta menyusun draf respons *reviewer* jurnal. | [WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills) |
| **PN-02** | `02-penulisan-akademik/paper-review` | Melakukan simulasi *peer-review* kritis pada draf manuskrip sebelum dikirim ke jurnal bereputasi. | [WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills) |
| **PN-03** | `02-penulisan-akademik/docx-generator` | Mengonversi naskah, laporan akreditasi, atau modul ajar menjadi file Microsoft Word (`.docx`) terformat rapi via Python. | [anthropics/skills](https://github.com/anthropics/skills) |
| **PN-04** | `02-penulisan-akademik/pdf-generator` | Membuat dan memformat dokumen PDF formal siap cetak maupun laporan eksekutif via Python. | [anthropics/skills](https://github.com/anthropics/skills) |

### 03. Kurikulum OBE & Tata Kelola Struktural PT (`03-kurikulum-struktural/`)
| Kode | Nama Skill & Lokasi Folder | Fungsi Utama | Sumber Upstream |
| :--- | :--- | :--- | :--- |
| **KR-01** | `03-kurikulum-struktural/internal-comms` | Menyusun draf Renstra/Renop fakultas, laporan siklus mutu PPEPP, nota dinas, dan komunikasi pimpinan. | [anthropics/skills](https://github.com/anthropics/skills) |
| **KR-02** | `03-kurikulum-struktural/xlsx-kpi-tracker` | Membangun lembar kerja Excel (`.xlsx`) berformula untuk pemantauan KPI, IKU, dan ketercapaian CPL/OBE. | [anthropics/skills](https://github.com/anthropics/skills) |
| **KR-03** | `03-kurikulum-struktural/obe-rubric-local` | Panduan penyusunan peta kurikulum OBE, CPL–CPMK–Sub-CPMK, serta rubrik penilaian berbasis KKNI & LAM. | Kustom Lokal (`mawwardhana`) |

### 04. Konsultan Manajemen & Strategi Organisasi (`04-konsultan-strategi/`)
| Kode | Nama Skill & Lokasi Folder | Fungsi Utama | Sumber Upstream |
| :--- | :--- | :--- | :--- |
| **KS-01** | `04-konsultan-strategi/brainstorming-framework` | Pemetaan masalah organisasi terstruktur (*root-cause analysis*, *trade-off*, & perancangan solusi kebijakan). | [obra/superpowers](https://github.com/obra/superpowers) |
| **KS-02** | `04-konsultan-strategi/writing-plans` | Menyusun rencana implementasi proyek, SOP operasional, dan pembagian peran tim secara bertahap. | [obra/superpowers](https://github.com/obra/superpowers) |

### 05. Data Analis & Synthetic Data Generator (`05-data-analis-generator/`)
| Kode | Nama Skill & Lokasi Folder | Fungsi Utama | Sumber Upstream |
| :--- | :--- | :--- | :--- |
| **DA-01** | `05-data-analis-generator/statistical-analysis` | Analisis eksploratori (EDA), uji asumsi, regresi, EFA/SEM, dan pembuatan skrip R/Python siap eksekusi. | [K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) |
| **DA-02** | `05-data-analis-generator/exploratory-data-analysis` | Audit kualitas data mentah, deteksi *outlier*/*missing value*, dan ringkasan statistik deskriptif otomatis. | [K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) |
| **DA-03** | `05-data-analis-generator/synthetic-data-gen` | Membangun dataset simulasi (kuesioner skala Likert, demografi responden, & *time-series*) dengan parameter statistik terkontrol. | Kustom Lokal (`mawwardhana`) |

### 06. Web Scraping & Otomasi Python (`06-web-scraping/`)
| Kode | Nama Skill & Lokasi Folder | Fungsi Utama | Sumber Upstream |
| :--- | :--- | :--- | :--- |
| **WS-01** | `06-web-scraping/webapp-testing` | Inspeksi struktur DOM halaman web dan perancangan skrip ekstraksi berbasis Playwright/Python. | [anthropics/skills](https://github.com/anthropics/skills) |
| **WS-02** | `06-web-scraping/academic-scraper-local` | Standar pembuatan skrip Python/Google Colab untuk scraping repositori jurnal (Garuda/No-APC) dengan jeda *rate-limit* aman. | Kustom Lokal (`mawwardhana`) |

---
*Catatan Pembaruan: Seluruh skill upstream disinkronkan secara otomatis setiap hari pukul 08:00 WITA melalui GitHub Actions (`.github/workflows/sync-skills.yml`).*
