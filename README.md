<div align="center">

# StatLab
### Statistical Research Studio

**From data to defensible statistical conclusions.**  
*Dari data menuju kesimpulan statistik yang dapat dipertanggungjawabkan.*

[Open interactive demo / Coba demo](https://statlab-demo.vercel.app/?demo=1) · [Open StatLab / Buka StatLab](https://statlab-studio.vercel.app/) · [Reproducible case study / Studi kasus](CASE_STUDY.md)

**Portfolio case study · Documentation only · Private application source**  
**Source & deployment review: 29 December 2026 · Prior interactive demo check: 28 December 2026**

</div>

---

## English

### Overview

StatLab is a full-stack statistical research workspace for students, lecturers, researchers and practitioners. It brings data preparation, method selection, statistical analysis, diagnostic review and scientific reporting into one project-oriented workflow.

The goal is not simply to produce charts or p-values, but to help researchers understand what was calculated, assess uncertainty and assumptions, and keep a traceable record of their work.

### Try the public demo

1. Open the [interactive demonstration](https://statlab-demo.vercel.app/?demo=1). No account is required.
2. Select **Studi hasil belajar** (learning outcomes). The example contains **140 synthetic observations**, displayed through aggregate statistics and binned visualizations.
3. Explore **Flow** to inspect the research stages, then open **Analyze** to switch between distribution, simple OLS regression and the two-sample Welch t-test.
4. Select **Hybrid vs Konvensional** and a 5% significance level in Welch. Open **Journal** to review the same result and its interpretation.
5. Explore the additional synthetic examples: logit, probit, ANOVA, survey reliability and time series.

The demo is interactive but deliberately limited to example data; it is not the complete registered workspace and does not provide access to private projects or files. Public notes are temporary. The interface offers light/dark themes and optional 2D/3D/4D projections where appropriate.

### Research workflow

![Research workflow: new or saved project, data, exploration, method, assumptions, analysis, diagnostics and journal, followed by verified save or discard](assets/research-flow.svg)

Seven connected stages organize the research work. Data profiling, cleaning and a variable dictionary support preparation; assumptions, diagnostics and interpretation encourage review before reporting. A stage indicator is evidence availability, **not** an automatic scientific approval.

Authorized Developer or enabled Free accounts first create or open a named project. Changes can be saved and verified before leaving, or uncommitted workspace changes can be discarded. Already saved records are not erased by discard. The public demo remains separate from account workspaces.

### What the product demonstrates

| Capability | Scope and examples |
| --- | --- |
| Data preparation | Import tabular files, profiling, data types, missing values, duplicates, filters and variable definitions. |
| Statistical analysis | Descriptive statistics, assumption tests, parametric and nonparametric inference, correlation, regression and GLMs, multivariate analysis, time series, reliability, survival, SPC and power analysis. |
| Advanced research labs | Survey and sampling design, regression/model comparison, missing-data sensitivity, complex surveys, longitudinal/panel modeling and research learning. |
| Visualization | Interactive plots, charts and diagnostics, with optional dimensional projections when data support them; 2D remains available for precise reading. |
| Scientific reproducibility | Research audit, reference benchmarks for selected methods, saved configurations and seeds, and evidence bundles for supported analyses. |
| Scientific reporting | Journal sections, results, figures, notes and interpretation; supported account workflows offer document and machine-readable exports. |
| Project lifecycle | Named projects, project-specific state, verified checkpoints, reopening saved results and clear exit choices. |
| Software engineering | Type-safe interface, account-scoped data access, responsive themes, automated regression tests and controlled deployments. |

### Access and technology

| Environment | Intended use |
| --- | --- |
| Public demo | Explore aggregate synthetic examples without signing in. |
| Free workspace (when enabled) | Basic methods and personal projects; documented quota of two successful analyses per month. Public activation and registration depend on release settings; the showcase does not promise open signup. |
| Authorized Developer Studio | Extended method catalogue and specialist research labs. Some methods require the local Python runtime. |
| Pro | Planned access tier; not advertised here as a purchasable or available subscription. |

**Technology:** React · TypeScript · Vite · Node.js · Python for supported local statistical methods · PostgreSQL/Supabase for persistent account data · Vercel for web delivery · GitHub Actions for automated verification.

The established base catalogue includes 48 browser-based and 11 additional local Python methods across 10 families; specialist labs extend the catalogue. This does **not** mean that every method is enabled in the demo or Free account.

### December release highlights · Atlas & Research Frontier

| Update | What it adds |
| --- | --- |
| Atlas Data Universe | Unified responsive research interface, accessible navigation and optional animated headers. |
| Missing Data & Sensitivity Lab | Complete-case and multiple-imputation comparisons, pooled estimates and sensitivity scenarios for supported continuous-response designs. |
| Complex Survey 2.0 | Weighted logistic regression, supported multistage survey estimates and raking, with explicit design limitations. |
| Longitudinal & Panel Data Lab | Fixed effects, selected random-effects and random-intercept models, panel diagnostics and aggregate evidence. |
| Research Learning | Design-based method guidance, worked examples and practice; not automatic scientific approval. |
| My Projects | Named projects, checkpoint verification, conflict handling, restoring saved results without rerunning and clear save/discard choices. |
| Web & Windows | Authorized workspace synchronization; specialist local Python methods remain runtime-dependent. |

The research frontier features are intended for the authorized Developer Studio unless explicitly supported by another access tier. They are not all available in the public demo. The 28 December branded-domain production build was reported READY by Vercel; the prior project-lifecycle release records 155 passing tests in its release commit. These are recorded release checks, not newly rerun tests or validation of every research design.

### Reproducible statistical case study

**Question:** Do mean synthetic exam scores differ between the Hybrid and Conventional learning groups?

| Result | Value |
| --- | ---: |
| Group sizes | 47 / 46 |
| Mean difference (Hybrid − Conventional) | 7.923 points |
| Welch t / degrees of freedom | 3.599 / 90.255 |
| Two-sided p | 0.000522 |
| 95% confidence interval | [3.549, 12.297] |
| Cohen's d (pooled SD) | 0.746 |

At alpha = 0.05, reject the equal-means null hypothesis for this synthetic comparison. The result is **not** evidence that a teaching method causes better outcomes, and is not a real educational study.

[Read the full case study, summary-statistic inputs, formulas, and independent reproduction instructions →](CASE_STUDY.md)

### Evidence, limits and privacy

- The public URL was opened on 28 December 2026 and Flow, OLS output, Welch and Journal were checked interactively. The selected Welch result was independently checked from public synthetic group summaries.
- The application has automated numerical, regression and UI checks, but passing tests for selected methods and fixtures is not proof of validity for every research design, parameter or dataset. Local Python methods have separate runtime requirements.
- This repository is a documentation-only portfolio. Application implementation, deployment configuration, credentials, raw datasets, private account data and internal infrastructure identifiers are intentionally omitted. The demonstration uses synthetic data.
- Use statistical judgment and independent references before relying on output for academic or professional research.

---

## Bahasa Indonesia

### Tentang StatLab

StatLab adalah aplikasi full-stack untuk pengolahan data dan analisis statistika yang ditujukan bagi mahasiswa, dosen, peneliti, statistisi, dan praktisi. Satu ruang kerja menghubungkan persiapan data, pemilihan metode, pengujian asumsi, analisis, diagnostik, hingga laporan ilmiah.

Fokusnya adalah penelitian yang transparan, interpretatif, dan dapat direproduksi, bukan sekadar dashboard bisnis.

### Coba demo interaktif

1. Buka [demo publik StatLab](https://statlab-demo.vercel.app/?demo=1) tanpa login.
2. Pilih **Studi hasil belajar**, yang memuat ringkasan agregat dari **140 observasi sintetis**.
3. Buka **Flow** untuk menjelajahi tahap penelitian, lalu **Analyze** untuk memilih Distribusi, Regresi OLS sederhana atau Uji Welch.
4. Pada Uji Welch, pilih **Hybrid vs Konvensional** dengan taraf signifikansi 5%. Buka **Journal** untuk melihat hasil dan interpretasi yang sama.
5. Coba contoh sintetis lainnya: logit, probit, ANOVA, reliabilitas survei dan deret waktu.

Demo tidak menampilkan data pengguna, tidak membuka proyek privat, dan bukan akses penuh Studio. Catatan demo bersifat sementara. Tersedia mode terang/gelap dan pilihan visualisasi 2D/3D/4D jika sesuai.

### Alur penelitian

Lihat [diagram Research Flow](assets/research-flow.svg). Tujuh tahap terhubung dari Data hingga Journal. Profil data, pembersihan dan kamus variabel mendukung persiapan penelitian. Indikator tahap menandakan ketersediaan bukti, bukan jaminan bahwa metode sudah valid secara ilmiah.

Pada akun Developer atau Free yang diaktifkan, pengguna membuat atau membuka Project. Progres dan hasil yang disimpan dapat dibuka kembali; keluar dari Project menyediakan pilihan simpan terverifikasi atau buang perubahan kerja yang belum tersimpan. Discard tidak menghapus catatan yang sudah tersimpan.

### Kemampuan utama

| Area | Fitur dan contoh |
| --- | --- |
| Pengolahan data | Impor tabular, profiling, tipe variabel, missing values, duplikat, penyaringan dan kamus data. |
| Analisis statistika | Deskriptif, uji asumsi, parametrik/nonparametrik, korelasi, regresi/GLM, multivariat, deret waktu, reliabilitas, survival, SPC dan power analysis. |
| Lab lanjutan | Sampling dan survei, perbandingan model, sensitivitas data hilang, survei kompleks, data panel/longitudinal serta pembelajaran metode. |
| Visualisasi | Grafik interaktif, diagnostik dan pilihan dimensi tambahan bila bermakna secara statistik. |
| Validasi dan reproduksibilitas | Audit penelitian, benchmark metode terpilih, konfigurasi dan seed, paket bukti untuk analisis yang didukung. |
| Scientific Journal | Pertanyaan, metode, hasil, grafik, diagnostik, interpretasi, catatan serta ekspor sesuai akses. |
| Manajemen Project | Pembuatan dan pembukaan proyek bernama, pemulihan hasil dan progres, simpan terverifikasi serta pilihan keluar. |
| Rekayasa perangkat lunak | Antarmuka responsif, isolasi data per akun, pengujian otomatis dan rilis terkontrol. |

Katalog dasar yang telah tersedia mencakup 48 metode berbasis browser dan 11 metode Python lokal dalam 10 kelompok, di luar tambahan lab khusus. Akses setiap metode berbeda menurut akun dan runtime.

**Akses:** demo sintetis tanpa akun; Free dengan fitur dasar dan kuota (dua analisis berhasil per bulan) jika diaktifkan; Developer Studio terotorisasi dengan metode dan lab lanjutan. Pendaftaran publik bergantung pada konfigurasi rilis, bukan otomatis terbuka. Pro masih direncanakan, bukan layanan berbayar yang diklaim tersedia.

**Teknologi:** React, TypeScript, Vite, Node.js, Python untuk metode lokal tertentu, PostgreSQL/Supabase, Vercel dan GitHub Actions.

### Pembaruan terbaru · Atlas & Research Frontier

- Missing Data & Sensitivity, Complex Survey 2.0, Panel Data dan Learning Mode untuk desain yang didukung.
- Antarmuka Atlas dengan navigasi responsif dan proyek bernama; checkpoint terverifikasi serta pemulihan hasil tanpa menjalankan analisis ulang.
- Sinkronisasi ruang kerja Developer web–Windows dan metode Python lokal.
- Deployment domain bermerek 28 Desember tercatat READY di Vercel. Rilis gateway proyek sebelumnya mencatat 155 pengujian lulus. Fase ini meninjau catatan rilis, bukan menjalankan ulang seluruh pengujian atau mengklaim seluruh metode tervalidasi.

### Studi kasus

Data sintetis Hybrid (47 observasi) dan Konvensional (46 observasi) dibandingkan dengan uji t Welch dua sisi. Selisih rerata **7,923 poin**, t = 3,599, df = 90,255, p = 0,000522, IK 95% [3,549; 12,297], Cohen d = 0,746 (SD gabungan).

Pada taraf 5%, terdapat bukti perbedaan rerata pada contoh sintetis. Hasil tersebut bukan bukti kausal ataupun temuan penelitian pendidikan nyata.

[Lihat studi kasus lengkap dan langkah reproduksi →](CASE_STUDY.md)

### Bukti, batasan dan privasi

Demo produksi diperiksa pada 28 Desember 2026, termasuk Flow, OLS, Welch dan Journal. Perhitungan Welch diverifikasi secara independen dari ringkasan kelompok sintetis yang dipublikasikan oleh demo. Pengujian terpilih bukan validasi ilmiah menyeluruh atas semua analisis.

Repositori ini hanya untuk dokumentasi portofolio. Source code aplikasi, konfigurasi deployment, kredensial, data mentah, data pengguna privat dan pengenal infrastruktur internal tidak dipublikasikan.

---

**Portfolio by Prianto Sanema Wau** · [GitHub profile](https://github.com/wauprianto)  
© 2026 StatLab. All rights reserved. This showcase does not grant a license to the private application.
