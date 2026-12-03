# Search Sources — Pencarian Literatur Online

Panduan pencarian paper akademik untuk **Mode A (Search)** dan **Mode C (Hybrid)** pada skill paper-review.
Dukungan **filter Scopus Quartile (Q1–Q4)**, snowballing, dan literatur fondasi, di samping
**metode review folder lokal** (lihat `extracting-papers.md`).

## 1. Klarifikasi Awal

Sebelum mencari (selain Step 0 di SKILL.md), pastikan parameter berikut sudah jelas dari user:

| Parameter | Opsi | Default |
|-----------|------|---------|
| Topik / kata kunci | wajib diisi | — |
| Filter Scopus Quartile | Q1 / Q2 / Q3 / Q4 / tanpa filter | Tanpa filter (tapi tetap tag quartile) |
| Rentang tahun | bebas | 5 tahun terakhir |
| Jumlah target | bebas | 10–15 (search), seluruh file (folder) |
| Bahasa paper | Indonesia / Inggris / semua | Inggris |
| Sumber | Paper Search MCP (`search_papers` / `search_openalex` / `search_semantic` / `search_crossref` / `search_arxiv` / `search_pubmed` / dll.) | Semua melalui Paper Search MCP (`search_papers` + `search_openalex` dulu) |
| Jenis dokumen | artikel riset / review / semua | Artikel riset + review |
| Folder target | wajib (untuk Folder/Hybrid) | — |

## 2. Mesin Pencarian Utama: Paper Search MCP (Wajib untuk Mode Search & Hybrid)

Skill ini menggunakan **[Paper Search MCP](https://github.com/openags/paper-search-mcp)** sebagai antarmuka utama pencarian literatur online, verifikasi DOI, snowballing sitasi, dan pengambilan full text open-access. Pastikan server MCP `paper-search` sudah terpasang dan aktif di host AI Anda (lihat bagian *Installation* di `README.md`).

### Tool Paper Search MCP yang Digunakan

1. **Pencarian Multi-Sumber Terpadu (Prioritas Utama)**
   - `search_papers(query, ...)` — pencarian konkuren lintas sumber akademik dengan deduplikasi otomatis.
2. **Konektor Spesifik Sumber** (gunakan bila butuh kontrol sumber/filter lebih ketat):
   - **Metadata & jurnal terindeks Scopus**: `search_openalex`, `search_crossref`, `search_semantic`, `search_doaj`, `search_dblp`, `search_acm`.
   - **Biomedis & ilmu hayati**: `search_pubmed`, `search_europepmc`, `search_pmc`, `search_biorxiv`, `search_medrxiv`.
   - **Preprint & repositori open-access**: `search_arxiv`, `search_core`, `search_openaire`, `search_zenodo`, `search_hal`, `search_openreview`, `search_iacr`, `search_ssrn`. *(Untuk preprint seperti arXiv/bioRxiv, beri label `non-Scopus` / `UNVERIFIED` pada quartile.)*
3. **Verifikasi DOI & Metadata Bibliografi**
   - `get_crossref_paper_by_doi(doi)` — memverifikasi eksistensi DOI, judul, penulis, jurnal, volume, issue, halaman, dan penerbit secara langsung dari Crossref.
   - `search_unpaywall` — cek status open-access berbasis DOI (jika `PAPER_SEARCH_MCP_UNPAYWALL_EMAIL` dikonfigurasi).
4. **Snowballing Sitasi (Round 2)**
   - `get_referenced_papers` — **backward snowballing** (menelusuri referensi yang dikutip oleh paper kunci).
   - `get_citing_papers` — **forward snowballing** (menelusuri paper terbaru yang mensitasi paper kunci).
5. **Pengambilan Full Text & Kunci Referensi di Zotero (Paper Search MCP → Zotero MCP → AnyMD MCP)**
   - `download_with_fallback` — mengunduh PDF open-access dengan rantai fallback otomatis (sumber asli → OpenAIRE/CORE/Europe PMC/PMC → Unpaywall).
   - Simpan kandidat yang lolos skrining + lampiran PDF lokalnya ke koleksi target di **Zotero MCP** (`zotero_add_item`, `zotero_attach_file`, `zotero_set_item_collections`) agar metadata & `Citation Key` (Better BibTeX) terkunci sebagai *single source of truth*.
   - Baca PDF lokal (dari `zotero_get_attachment_path` atau hasil unduhan) menggunakan **AnyMD MCP** (`anymd:outline` + `anymd:read` dengan penanda `<!-- page N -->`) untuk ekstraksi full-text yang rapi (2 kolom & tabel utuh).

> **Prasyarat CLI-Only:** Skill ini hanya berjalan pada host **AI Agent CLI** yang mendukung MCP lokal (`paper-search`, `zotero`, dan `anymd`). Aplikasi web/chat tanpa dukungan MCP lokal tidak didukung.

## 3. Strategi Pencarian Multi-Tahap

### Round 1 — Pencarian Langsung (Literatur Primer)
1. Pecah topik menjadi 3–5 konsep inti.
2. Buat 8–15 kombinasi kata kunci: `konsep1 + konsep2`, `konsep + metode`,
   sinonim/varian disiplin. Contoh untuk "pengaruh medsos terhadap akademik":
   ```
   - "social media" AND "academic performance"
   - "social media usage" AND "student"
   - "screen time" AND "learning outcomes"
   - "media multitasking" AND "grade point average"
   - sinonim: "digital distraction", "technology use"
   ```
3. Jalankan setiap kombinasi menggunakan `search_papers` (atau `search_openalex` + `search_semantic` + `search_crossref`) di Paper Search MCP.
4. Kumpulkan kandidat hingga ≥ 1.5× jumlah target (30–50 kandidat untuk target besar).
5. Skor relevansi 0–10 dari judul + abstract; pertahankan yang ≥ 7/10.

### Round 2 — Snowballing (bila jumlah kurang)
- **Backward**: panggil `get_referenced_papers` pada paper kunci → verifikasi DOI via `get_crossref_paper_by_doi` → tambahkan.
- **Forward**: panggil `get_citing_papers` pada paper kunci untuk menemukan paper terbaru yang mensitasinya.
- Kumpulkan **5–15 paper tambahan** dari jaringan sitasi.

### Round 3 — Literatur Klasik / Fondasi (opsional)
- Identifikasi paper highly-cited (>100 sitasi) yang relevan → **2–5 paper fondasi** untuk konteks
  (cocok untuk kolom Theory Used).
- Rentang tahun **dilonggarkan** untuk fondasi; tetap tag quartile bila dari jurnal.

## 4. Metadata yang Diambil per Paper

Kumpulkan minimal:
- `doi`, `title`, `year`, `authors` (format `Penulis1, Penulis2, & Penulis3`), `journal/publisher`, `abstract`.

Jika abstract tidak tersedia di metadata, coba `abstract_inverted_index` OpenAlex untuk merekonstruksi;
bila tetap kosong → field yang bergantung abstract diisi `—`.

## 5. Filter Scopus Quartile (Q1–Q4)

### Prinsip
- **Hanya Scopus denominator.** Quartile mengacu pada **CiteScore/SJR quartile** Scopus (Q1, Q2, Q3, Q4),
  bukan SINTA/ARJUNA/Lainnya.
- Data quartile dari **Scimago Journal Rank (SJR)** di scimagojr.com atau metadata yang dapat dipercaya.
- Sarankan **kolom `Quartile`** pada tabel (bisa jadi kolom custom, mis. `Quartile` / `Source Quartile`).

### Verifikasi Quartile per Jurnal
1. Ambil nama jurnal + ISSN dari metadata paper (OpenAlex `primary_location.source`).
2. Tentukan quartile dari salah satu:
   - Fetch halaman scimagojr.com (jika tools web tersedia)
   - Basis pengetahuan yang yakin (Nature, Cell, IEEE TPAMI, dll.)
   - Perkiraan → label **`ESTIMATED`**
3. Pemetaan quartile:
   - **Q1**: CiteScore ranking atas 25% bidang
   - **Q2**: persentil 25–50%
   - **Q3**: persentil 50–75%
   - **Q4**: persentil 75–100% (atau jurnal tidak terindeks Scopus → `OUT`)

Tidak dapat diverifikasi → tag `[quartile: UNVERIFIED]`.

### Skema Filter (berlaku di matrix/tabel)

| Mode | Perilaku |
|------|----------|
| **Tanpa filter** | Semua paper lolos relevansi masuk tabel; kolom Quartile tetap diisi (label jurnal + quartile) |
| **Filter Q1** | Hanya jurnal Q1 yang masuk; Q2–Q4 dan non-Scopus dibuang |
| **Filter Q1–Q2** | Quartile Q1 dan Q2 masuk; Q3, Q4, non-Scopus dibuang |
| **Filter Q3–Q4 dsb.** | analog |
| **Peer-reviewed saja** | Buang preprint / tanpa metadata penerbit |

**Jurnal non-Scopus** (arXiv preprint, paper konferensi non-Scopus, dsb.): masukkan ke **tabel terpisah**
berlabel `[non-Scopus]`, supaya tidak menggabungkan standar — tanyakan ke user apakah perlu disertakan.

### Laporan Penyaringan (di laporan triase akhir)
```
Dari X kandidat:
- Lolos relevansi ≥ 7/10 : Y paper
- Scopus Q1 : a | Q2 : b | Q3 : c | Q4 : d
- Non-Scopus : e
- Dibuang (relevansi < 7 / duplikat / tidak terbukti / di luar filter quartile) : f
```

## 6. Anti-Hallucination (Wajib)

1. Setiap DOI wajib diverifikasi melalui `get_crossref_paper_by_doi` di Paper Search MCP (atau dapat di-resolve di `https://doi.org/<doi>`). Gagal → `UNVERIFIED`.
2. Referensi yang disebut tanpa bukti DOI/keberadaan → JANGAN masuk tabel; beri tahu user.
3. Jangan menebak nama jurnal, volume, halaman, atau tahun.
4. Metadata tidak lengkap → isi kolom yang kurang dengan `—`; quartile tak terverifikasi → `UNVERIFIED`.

## 7. Output

Simpan daftar kandidat sebagai:
```
candidate_papers.md  — daftar kandidat + mode + skor relevansi + status quartile + status verifikasi DOI
```
Lanjut ke `extracting-papers.md` untuk ekstraksi per-field (termasuk cara baca folder PDF/LaTeX),
lalu `table-builder.md` untuk render.