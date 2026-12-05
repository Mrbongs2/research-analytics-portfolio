# Konsep Skill & Flow Portfolio — Market Research dan Data Analyst

Dokumen ini menjelaskan (1) konsep setiap `SKILL.md` di repo ini, (2) bagaimana skill saling
terhubung menjadi satu alur kerja, dan (3) cara memakainya untuk membangun portfolio
**Market Research Analyst** dan **Data Analyst**.

---

## 1. Konsep dasar: MCP server + SKILL.md

Repo ini punya dua lapisan:

| Lapisan | Isi | Analogi |
|:--|:--|:--|
| **MCP server** (`src/research_analytics_mcp/`) | 58 *tools*: ambil data dari API publik, simpan ke SQLite, hitung statistik, model pasar | **Mesin / alat** |
| **Skills** (`skills/*/SKILL.md`) | Langkah kerja, aturan, dan format hasil yang memandu agen AI memakai tools itu | **SOP / resep kerja analis** |

Setiap `SKILL.md` mengikuti format Agent Skills yang sama:

```markdown
---
name: marketresearch                 # nama skill (dipanggil sebagai /marketresearch)
description: ... Use for "analisa pasar", "market size", ...   # kapan skill dipakai (trigger)
metadata:
  version: "1.0"
  requires: research-analytics MCP server   # dependensi
---
# Judul
Aturan emas  →  Langkah 1..n (tool apa, input apa)  →  Format output  →  Batasan
```

Prinsip yang sama di semua skill:

1. **Tidak ada angka karangan** — setiap angka, paper, DOI, harga, atau judul berita berasal dari hasil tool, lengkap dengan sumber dan tanggal.
2. **Estimasi ≠ data** — hasil model diberi label *estimasi model*, asumsi dipisah dari data resmi.
3. **Jejak audit** — pencarian dicatat (`db_log_search`), data disimpan di SQLite, hasil bisa diekspor ke CSV.
4. **Etika** — tidak ada saran investasi, tidak ada data pasien yang dapat diidentifikasi, tidak ada API key di repo.

---

## 2. Konsep tiap skill

### 2.1 `marketresearch` — ukuran pasar & strategi wilayah

| | |
|:--|:--|
| **Pertanyaan bisnis** | Berapa besar pasar produk/jasa X di Indonesia, di provinsi mana paling besar, di mana *white space*-nya, siapa pesaingnya, berapa harganya? |
| **Alur** | M1 Scope → M2 Demand (BPS, prevalensi dari literatur) → M3 Supply (register penyedia, kapasitas) → M4 Harga, pemain, regulasi → M5 Model 3 skenario → M6 Regional & white space → M7 Proses bisnis → M8 Deliverable |
| **Tools** | `market_example_assumptions`, `market_size_model`, `market_regional_split`, `stats_trend`, `who_indicator_data` |
| **Output** | Nilai pasar low/base/high (IDR & USD), kasus per tahun, nilai per produk, tier provinsi, peta white space, customer journey, spreadsheet asumsi |
| **Kompetensi** | Market sizing (top-down × bottom-up), segmentasi, analisis kompetitor, *pricing*, strategi ekspansi |

### 2.2 `market-news` — monitor pasar, berita, dan makro

| | |
|:--|:--|
| **Pertanyaan bisnis** | Apa yang terjadi di pasar hari ini? Bagaimana kurs, inflasi, belanja kesehatan? Berita apa yang memengaruhi industri/perusahaan X? |
| **Alur** | Daily brief · Topic/company watch · Health-sector watch · Umpan data untuk `marketresearch` |
| **Tools (tanpa kunci)** | `bloomberg_headlines`, `news_headlines`, `market_fx_rate`, `market_fx_history`, `macro_indicator` |
| **Tools (kunci gratis)** | `market_quote`, `market_symbol_search`, `market_history`, `market_news_sentiment` (Alpha Vantage) |
| **Output** | Brief 5–8 poin bersumber, tabel kurs & indikator, tren/volatilitas/drawdown, sentimen berita |
| **Kompetensi** | Market intelligence, analisis makro, *news monitoring*, analisis deret waktu |

### 2.3 `research-journalscopus` — desk research & bibliometrik

| | |
|:--|:--|
| **Pertanyaan bisnis** | Apa bukti ilmiah tentang topik X, tren risetnya, negara mana yang aktif, apa *gap*-nya, jurnal mana yang cocok? |
| **Alur** | 0 Scope → 1 Peta topik (tren tahun, negara) → 2 Cari & simpan literatur → 3 Screening & matriks → 4 Research gap → 5 Target jurnal |
| **Tools** | `topic_trend`, `search_openalex`, `search_semantic_scholar`, `search_pubmed`, `citation_graph`, `db_add_papers`, `db_literature_matrix`, `journals_for_topic`, `journal_profile` |
| **Output** | Grafik tren publikasi, sebaran negara, matriks literatur (CSV), daftar gap + pertanyaan riset, shortlist jurnal |
| **Kompetensi** | Desk research, bibliometrik, sintesis informasi, metodologi riset |

### 2.4 `medical-analytics` — evidence & analisis statistik

| | |
|:--|:--|
| **Pertanyaan bisnis** | Apakah intervensi A lebih baik dari B? Apakah ada hubungan antar variabel? Berapa sampel yang dibutuhkan? |
| **Alur** | A Evidence (PICO, PubMed, level bukti, uji klinis, WHO, PRISMA) → B Analisis data → C Penulisan hasil |
| **Tools** | `stats_describe`, `stats_compare_groups`, `stats_paired`, `stats_crosstab`, `stats_correlate`, `stats_trend`, `stats_kappa`, `stats_sample_size` |
| **Output** | Table 1 deskriptif, uji beda + effect size, uji asosiasi, korelasi, tren, kappa, perhitungan sampel |
| **Kompetensi** | Statistik inferensial, pemilihan uji, interpretasi effect size, pelaporan hasil |

### 2.5 `learning-development` — desain & evaluasi pelatihan

| | |
|:--|:--|
| **Pertanyaan bisnis** | Apakah pelatihan berdampak? Langkah mana yang paling lemah? Apakah penilaian antar-observer konsisten? |
| **Alur** | 1 Kebutuhan & bukti → 2 Desain (Bloom, agenda, checklist) → 3 Media (opsional, berbayar) → 4 Rekam observasi → 5 Evaluasi Kirkpatrick |
| **Tools** | `training_blueprint`, `training_observation_checklist`, `db_add_observations`, `training_evaluation_report`, `stats_*` |
| **Output** | L1 kepuasan, L2 pre/post + normalised gain, L3 pass rate checklist & langkah terlemah, kappa, L4 outcome |
| **Kompetensi** | HR/people analytics, evaluasi program, *impact measurement* |

### 2.6 `edit-videoremotion` — data storytelling dalam video

| | |
|:--|:--|
| **Pertanyaan bisnis** | Bagaimana menyampaikan temuan riset/analisis dalam video singkat yang akurat dan menarik? |
| **Alur** | Bukti → naskah per adegan → aset berlisensi → voiceover → caption → edit FFmpeg/Remotion → QA → evaluasi |
| **Tools** | `video_lesson_plan`, `video_captions`, `video_probe`, `media_search_openverse` |
| **Output** | Naskah, edit plan, SRT, MP4 16:9 / 9:16 |
| **Kompetensi** | Komunikasi insight, presentasi ke stakeholder non-teknis |

---

## 3. Flow besar: bagaimana skill saling terhubung

```mermaid
flowchart LR
    subgraph SRC["Sumber data publik"]
        A1["BPS / register / web harga"]
        A2["OpenAlex · PubMed · Semantic Scholar"]
        A3["World Bank · WHO · ECB"]
        A4["RSS Bloomberg · CNBC · Antara"]
        A5["CSV observasi / survei"]
    end

    subgraph MCP["MCP server: 58 tools"]
        T["Ambil data · hitung · model"]
        DB[("SQLite<br/>research.db")]
    end

    subgraph SK["Skills = SOP analis"]
        S1["market-news"]
        S2["research-journalscopus"]
        S3["marketresearch"]
        S4["medical-analytics"]
        S5["learning-development"]
        S6["edit-videoremotion"]
    end

    subgraph OUT["Deliverable portfolio"]
        O1["Laporan market sizing"]
        O2["Dashboard makro & berita"]
        O3["Analisis statistik"]
        O4["Evaluasi program"]
        O5["Video insight"]
    end

    SRC --> T --> DB
    DB --> SK
    S1 -->|kurs, makro, berita pesaing| S3
    S2 -->|prevalensi = need share| S3
    S2 -->|literatur| S4
    S4 -->|uji statistik| S5
    S2 -->|bukti untuk modul| S5
    S3 & S4 & S5 -->|temuan| S6
    S3 --> O1
    S1 --> O2
    S4 --> O3
    S5 --> O4
    S6 --> O5
```

### Siklus analitik di setiap proyek

Setiap studi kasus portfolio mengikuti siklus yang sama, dan setiap tahap punya skill/tool-nya:

| # | Tahap | Yang dilakukan | Skill / tool |
|:-:|:--|:--|:--|
| 1 | **Pertanyaan bisnis** | Rumuskan 1 pertanyaan utama + 3–5 sub-pertanyaan | Langkah *Scope* di tiap skill |
| 2 | **Pengumpulan data** | Ambil dari API publik, catat sumber & tanggal | `search_*`, `macro_indicator`, `bloomberg_headlines`, web |
| 3 | **Penyimpanan & cleaning** | Simpan, de-duplikasi, format panjang/lebar | `db_*` (SQLite), `db_import_observations_csv` |
| 4 | **Analisis** | Deskriptif → inferensial → model | `stats_*`, `market_size_model`, `topic_trend` |
| 5 | **Visualisasi** | Grafik skenario, peta wilayah, tren, dashboard | Ekspor CSV → Excel / Looker Studio / Tableau / Python |
| 6 | **Insight & rekomendasi** | 3–5 temuan + implikasi bisnis + batasan | Bagian *Final output* di tiap skill |
| 7 | **Dokumentasi** | README studi kasus, metodologi, sumber | Template di bagian 5 |

---

## 4. Rencana portfolio: 6 studi kasus

Pilih 3–4 untuk portfolio inti (minimal satu dari tiap jalur), sisanya pelengkap.

### Jalur Market Research Analyst

#### Studi kasus 1 — Potensi pasar clear aligner di Indonesia per provinsi ⭐ unggulan
- **Pertanyaan:** Berapa nilai pasar aligner/ortodonti di Indonesia, provinsi mana prioritas ekspansi?
- **Skill:** `marketresearch` + `market-news` (kurs USD/IDR, belanja kesehatan) + `research-journalscopus` (prevalensi maloklusi).
- **Data:** BPS (populasi, pendapatan per provinsi), register dokter gigi spesialis, harga klinik dari web, World Bank, ECB.
- **Metode:** Demand × supply, 3 skenario, indeks permintaan per provinsi, densitas penyedia per juta penduduk, deteksi white space.
- **Deliverable:** Laporan 8–10 halaman, spreadsheet asumsi (input = sel, hasil = rumus), 3 grafik (nilai per skenario, nilai per provinsi, white space), ringkasan 1 halaman untuk eksekutif.
- **Skill yang terlihat:** market sizing, segmentasi, competitive pricing, strategi wilayah.
- **Titik awal:** `market_example_assumptions()` sudah berisi contoh asumsi ortodonti Indonesia.

#### Studi kasus 2 — Monitor sektor kesehatan ASEAN (market intelligence)
- **Pertanyaan:** Bagaimana daya beli layanan kesehatan Indonesia dibanding Malaysia, Thailand, Vietnam, Filipina, dan berita apa yang menggerakkan industri?
- **Skill:** `market-news`.
- **Data:** `macro_indicator` (health_spending_per_capita_usd, out_of_pocket_pct_health, physicians_per_1000, gdp_per_capita_usd, inflation) untuk 5 negara × 10 tahun; `news_headlines` (Fierce Healthcare, STAT, CNBC Indonesia); `market_fx_history`.
- **Metode:** Perbandingan antar-negara, CAGR, tren (`stats_trend`), pengelompokan tema berita.
- **Deliverable:** Dashboard (Looker Studio/Tableau) + brief mingguan 1 halaman.
- **Skill yang terlihat:** analisis makro, benchmarking, dashboarding, monitoring berita.

#### Studi kasus 3 — Analisis berita & makro: AS–China dan industri chip
- **Pertanyaan:** Bagaimana peristiwa kebijakan (kontrol ekspor, tarif) tercermin di berita dan indikator makro?
- **Skill:** `market-news`.
- **Data:** Judul Bloomberg/CNBC (hanya judul + link), World Bank (PDB, inflasi, ekspor teknologi tinggi), kurs USD/CNY.
- **Metode:** Timeline peristiwa, tabel makro perbandingan, analisis skenario.
- **Deliverable:** Brief 2 halaman dengan pemisahan tegas: *fakta bersumber* vs *interpretasi analis*.
- **Catatan:** bukan saran investasi; jangan menyalin isi artikel, cukup judul, tanggal, dan link.

### Jalur Data Analyst

#### Studi kasus 4 — Analisis data observasi klinis (gaya A/B test) ⭐ unggulan
- **Pertanyaan:** Apakah kelompok intervensi menurunkan plaque index dan gingival index lebih besar dari kontrol?
- **Skill:** `medical-analytics`.
- **Data:** `examples/observations_example.csv` (subject, group, session, observer, plaque_index, gingival_index) — bisa diperbesar dengan data simulasi yang diberi label jelas.
- **Metode:** Table 1 (`stats_describe`), uji beda antar-kelompok (`stats_compare_groups`, otomatis pilih t-test/Mann-Whitney dari uji normalitas), pre/post (`stats_paired`), effect size, kappa antar-observer, hitung ukuran sampel untuk studi lanjutan.
- **Deliverable:** Notebook/laporan dengan Table 1, uji + effect size, grafik before/after, paragraf interpretasi awam.
- **Skill yang terlihat:** statistik inferensial, desain eksperimen, A/B testing, interpretasi effect size.
- **Bonus:** tunjukkan query SQL langsung ke `research.db` (tabel `observations`) untuk membuktikan kemampuan SQL.

#### Studi kasus 5 — Dashboard evaluasi pelatihan (Kirkpatrick L1–L4)
- **Pertanyaan:** Apakah pelatihan meningkatkan pengetahuan dan perilaku kerja? Langkah prosedur mana yang paling sering gagal?
- **Skill:** `learning-development` + `medical-analytics`.
- **Data:** Variabel `reaction_*`, `pre_score`/`post_score`, `step_NN`, `outcome_*` (data simulasi berlabel atau data asli yang dianonimkan).
- **Metode:** Normalised gain (Hake), pass rate per langkah, kappa, perbandingan per unit/batch, tren outcome.
- **Deliverable:** Dashboard KPI + rekomendasi modul berikutnya.
- **Skill yang terlihat:** people analytics, KPI design, evaluasi program.

#### Studi kasus 6 — Bibliometrik: tren riset & research gap
- **Pertanyaan:** Bagaimana tren publikasi topik X 10 tahun terakhir, negara mana dominan, dan apa celahnya?
- **Skill:** `research-journalscopus`.
- **Data:** OpenAlex (`topic_trend` per tahun & negara), PubMed, Semantic Scholar.
- **Metode:** Analisis tren, pangsa negara, jaringan sitasi paper kunci, matriks literatur.
- **Deliverable:** Grafik tren + peta negara + matriks literatur (CSV) + daftar gap.
- **Skill yang terlihat:** pengumpulan data via API, data cleaning (de-duplikasi), analisis deskriptif, sintesis.

### Penutup portfolio (opsional)
Gunakan `edit-videoremotion` untuk membuat **video ringkasan 60–90 detik** dari studi kasus unggulan
(naskah dari temuan, grafik sebagai visual, caption) — menunjukkan kemampuan *data storytelling*.

---

## 5. Struktur folder & template studi kasus

```text
portfolio/
├── README.md                        # profil singkat + daftar studi kasus + skill matrix
├── 01-market-sizing-aligner/
│   ├── README.md                    # pakai template di bawah
│   ├── data/                        # assumptions.json, regions.csv (dengan kolom source)
│   ├── outputs/                     # hasil tool (JSON/CSV), spreadsheet
│   └── charts/                      # PNG/SVG grafik
├── 02-asean-health-monitor/
├── 04-clinical-ab-analysis/
└── 05-training-evaluation/
```

Template `README.md` per studi kasus:

```markdown
# <Judul studi kasus>

**Ringkasan (3 kalimat):** masalah · pendekatan · temuan utama.

## 1. Pertanyaan bisnis
## 2. Data & sumber        (tabel: dataset · sumber · tanggal ambil · catatan)
## 3. Metode               (langkah + tool/skill yang dipakai + alasan)
## 4. Hasil                (grafik + tabel, angka dari output tool)
## 5. Insight & rekomendasi (3–5 poin, dengan implikasi bisnis)
## 6. Batasan              (asumsi terlemah, kualitas data, apa yang belum diuji)
## 7. Reproduksi           (perintah/tool yang dijalankan, versi repo)
```

---

## 6. Skill matrix untuk CV / LinkedIn

| Kompetensi | Bukti di portfolio | Studi kasus |
|:--|:--|:--|
| Market sizing & forecasting | Model 3 skenario, consistency check | 1 |
| Segmentasi & strategi wilayah | Tier provinsi, white space | 1 |
| Competitive & pricing analysis | Tabel pesaing & harga bersumber | 1 |
| Market intelligence & makro | Benchmark ASEAN, brief berita | 2, 3 |
| Statistik inferensial / A/B test | t-test, Mann-Whitney, chi-square, effect size | 4, 5 |
| SQL | Query ke SQLite `research.db` | 4 |
| Python & API data collection | MCP server, OpenAlex/World Bank/WHO API | semua |
| Data cleaning | De-duplikasi DOI/PMID/judul, format long/wide | 4, 6 |
| Dashboard & visualisasi | Looker Studio/Tableau/Excel | 1, 2, 5 |
| KPI & evaluasi program | Kirkpatrick, normalised gain | 5 |
| Research methodology | PICO, PRISMA, matriks literatur | 6 |
| Data storytelling | Ringkasan eksekutif, video insight | semua |

---

## 7. Checklist sebelum dipublikasikan

- [ ] Setiap angka punya sumber dan tanggal; hasil model berlabel *estimasi model*.
- [ ] Data simulasi diberi label "simulasi" dengan jelas.
- [ ] Tidak ada data pasien/peserta yang dapat diidentifikasi (pakai kode P01, P02 …).
- [ ] Tidak ada API key, token, atau path pribadi di file.
- [ ] Berita hanya judul + tanggal + link; tidak ada salinan isi artikel.
- [ ] Tidak ada saran investasi.
- [ ] Setiap studi kasus punya bagian *Batasan*.

---

## 8. Roadmap 4 minggu

| Minggu | Target |
|:--|:--|
| 1 | Studi kasus 1 (market sizing aligner): kumpulkan asumsi bersumber, jalankan model, buat 3 grafik |
| 2 | Studi kasus 4 (analisis data observasi): Table 1, uji statistik, effect size, query SQL |
| 3 | Studi kasus 2 (monitor ASEAN): tarik indikator World Bank, buat dashboard |
| 4 | Studi kasus 5 atau 6, `portfolio/README.md`, skill matrix, video ringkasan 60–90 detik |
