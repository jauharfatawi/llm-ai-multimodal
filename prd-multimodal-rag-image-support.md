# PRD: Multimodal RAG for AI Customer Service

**Version:** v0.1  
**Last Updated:** 2026-07-15  
**Status:** Draft  
**Reviewer:** Bhakti  
**Approver:** [TBD]

---

## §1 Initiative Name

Multimodal RAG for AI Customer Service

---

## §2 Document Status

| Field | Value |
|-------|-------|
| Status | Draft |
| Reviewer | Bhakti |
| Approver | [TBD] |
| Target Release | [TBD] |
| Jira/Epic | [TBD] |

---

## §3 Background

### Problem

majoo telah mengimplementasikan AI LLM + knowledge RAG via n8n untuk memproses keluhan dan pertanyaan pelanggan secara otomatis. Namun pipeline ini hanya bisa memproses teks.

Pelanggan majoo — admin outlet, manager outlet, dan owner outlet — sering mengirimkan **screenshot kendala** melalui WhatsApp Business dan Chatwoot (in-app chat). Karena AI tidak bisa membaca gambar, setiap screenshot yang masuk harus di-handle **manual oleh tim CS**.

### Evidence

- Dua channel terdampak: WhatsApp Business + Chatwoot
- Screenshot berisi informasi dense: error code, nominal transaksi, timestamp, UI page majoo
- Tidak ada mekanisme otomatis untuk klasifikasi maupun pembelajaran dari screenshot historis

### Cost of Inaction

- **Setiap screenshot = 1 tiket manual** yang tidak bisa diproses AI
- Backlog CS meningkat seiring pertumbuhan jumlah outlet
- AI tidak belajar dari insiden sebelumnya — setiap keluhan serupa ditangani dari nol
- Customer experience turun karena response time lebih lambat untuk keluhan berbasis gambar

---

## §4 Objective

**Outcome:** Pipeline RAG majoo mampu memahami dan memproses screenshot kendala pelanggan secara otomatis, mengurangi tiket manual CS untuk keluhan berbasis gambar.

**Key Results:**

| KR | Metric | Baseline | Target | Link to OKR |
|----|--------|----------|--------|--------------|
| KR1 | Persentase screenshot yang berhasil diproses otomatis (tanpa intervensi CS) | 0% | [TBD] | [TBD — company OKR] |
| KR2 | Rata-rata response time untuk keluhan berbasis gambar | [TBD] | [TBD] | [TBD — company OKR] |
| KR3 | CS satisfaction score untuk jawaban AI pada keluhan gambar (thumbs rating) | N/A | [TBD] | [TBD — company OKR] |

---

## §5 Scope & Boundaries

### In-Scope

| Item | Detail |
|------|--------|
| Format gambar | JPEG, PNG (format screenshot umum dari WA & Chatwoot) |
| Channel | WhatsApp Business + Chatwoot (1 n8n workflow, conditional routing) |
| Pipeline | Full ingestion (Flash-Lite summary + embedding + storage) + retrieval (Pro re-analysis + hybrid search) |
| Identifikasi outlet | Dari nomor WhatsApp terdaftar di DB majoo |
| Deduplikasi | Content-hash check sebelum ingestion |
| Resize/compress | Auto-resize untuk gambar >5MB |
| Confidence threshold | Flash-Lite confidence < threshold → flag ke CS manusia |
| Pro fallback | Pro confidence rendah → gunakan Flash-Lite summary saja |
| Budget control | Alert $50 warning, $100 auto-pause |
| Gambar rusak/expired | Fallback ke Flash-Lite summary |
| CS feedback loop | Rating thumbs up/down per jawaban |
| Multi-image | [TBD — menunggu data frekuensi dari CS team] |

### Out-of-Scope

| Item | Reason |
|------|--------|
| PDF input | Customer mayoritas kirim screenshot, bukan dokumen PDF. Akan dipertimbangkan di versi berikutnya |
| Backfill data historis | Mulai dari deployment — pipeline langsung bersih tanpa noise data lama |
| Tenant-level data restriction | Saat ini tidak ada restriksi data lintas outlet di sistem CS majoo |
| Channel selain WA & Chatwoot | Hanya dua channel yang terdampak berdasarkan data existing |
| Self-hosted VLM | Menggunakan Gemini API; self-hosting dipertimbangkan jika ada kebutuhan privacy/scale di masa depan |

---

## §6 Hypothesis

> **We believe that** menambahkan pipeline multimodal RAG dengan arsitektur Dual-VLM (Gemini Flash-Lite untuk ingestion, Gemini Pro untuk retrieval re-analysis) ke dalam sistem AI CS majoo  
> **Will result in** penurunan tiket manual untuk keluhan berbasis gambar sebesar [TBD]%  
> **As measured by** persentase screenshot yang berhasil diproses otomatis tanpa intervensi CS manusia.  
> **We will know this is validated when** ≥[TBD]% screenshot customer berhasil diklasifikasikan, dianalisis, dan dijawab oleh AI tanpa human hand-off dalam periode 30 hari pasca-deployment.

**Confidence Level:** Medium (65%)  
**Rationale:** Arsitektur Dual-VLM sudah terbukti di research literature (Akshay Kalane, Mar 2026) untuk use case informasi visual dense. Model Gemini sudah mature untuk OCR dan UI understanding. Namun confidence diturunkan karena:
1. Belum ada data akurasi pada UI spesifik majoo (perlu prompt engineering)
2. Variabilitas kualitas screenshot customer (blur, crop, pencahayaan)
3. Multi-image behaviour belum diketahui

**Falsification Condition:** Jika setelah 60 hari deployment, <[TBD]% screenshot berhasil diproses otomatis tanpa human hand-off, maka hipotesis dianggap tidak terbukti dan perlu dievaluasi ulang.

---

## §7 Success Metrics

### Primary Metrics

| Metric | Type | Baseline | Target | Measurement Method | Owner |
|--------|------|----------|--------|--------------------|-------|
| Auto-resolution rate (screenshot) | Leading | 0% | [TBD] | `(screenshot_auto_resolved / total_screenshots) × 100` per minggu | [TBD] |
| CS manual ticket reduction (image-based) | Lagging | [TBD] tickets/mo | [TBD] | Count per bulan dari CS dashboard | [TBD] |
| Average response time (image queries) | Lagging | [TBD] | [TBD] | Time delta: message_in → answer_sent | [TBD] |

### Guardrail Metrics

| Metric | Threshold | Action if Breached |
|--------|-----------|--------------------|
| AI answer accuracy (CS rating) | <70% thumbs-up | Review prompt template, Flash-Lite & Pro confidence threshold |
| Gemini API monthly cost | >$50 warning, >$100 pause | Auto-alert → review ingestion volume & model tier |
| False positive rate (non-support image classified as support) | >[TBD]% | Tune classification prompt, tambahkan training examples |
| Response latency p95 | >[TBD] detik | Review Pro timeout, pertimbangkan Flash-only untuk query sederhana |
| Flash-Lite failure rate | >5% | Investigasi API stability, pertimbangkan fallback model alternative |

---

## §8 Requirements

### User Stories

#### US-1: AI Membaca Screenshot dari WhatsApp

**As a** Customer Service Agent,  
**I want to** menerima jawaban otomatis dari AI ketika pelanggan mengirim screenshot kendala via WhatsApp,  
**So that** saya tidak perlu membaca dan menganalisis setiap screenshot secara manual.

**MoSCoW:** Must

**Acceptance Criteria:**

```
Scenario 1: Happy path — pelanggan kirim screenshot error
  Given pelanggan terdaftar dengan nomor WA di DB majoo
  And pipeline menerima webhook WhatsApp dengan media type image/jpeg
  When screenshot diproses oleh ingestion pipeline
  Then Gemini Flash-Lite menghasilkan structured summary JSON (type, error_code, description, confidence)
  And embedding tersimpan di vector DB
  And gambar asli tersimpan di object storage
  And LLM memberikan jawaban ke pelanggan berdasarkan hasil analisis gambar

Scenario 2: Gambar buram — confidence di bawah threshold
  Given pelanggan mengirim screenshot dengan kualitas rendah (blur, crop)
  When Flash-Lite menghasilkan confidence < 0.7
  Then tiket di-flag ke CS manusia
  And CS menerima notifikasi bahwa gambar tidak bisa diproses otomatis

Scenario 3: Bukan screenshot support — stiker/meme/foto random
  Given pelanggan mengirim gambar non-support
  When Flash-Lite mengklasifikasikan type = "non-support"
  Then gambar tidak masuk ke vector DB
  And AI membalas dengan pesan default (abaikan dari konteks support)
```

#### US-2: AI Membaca Screenshot dari Chatwoot

**As a** Customer Service Agent,  
**I want to** menerima jawaban otomatis dari AI ketika pelanggan mengirim screenshot kendala via Chatwoot,  
**So that** semua channel support mendapatkan kemampuan yang sama.

**MoSCoW:** Must

**Acceptance Criteria:**

```
Scenario 1: Happy path — pelanggan Chatwoot kirim screenshot
  Given pelanggan aktif di Chatwoot conversation
  And pipeline menerima webhook Chatwoot dengan attachment image
  When screenshot diproses oleh ingestion pipeline
  Then Gemini Flash-Lite menghasilkan structured summary JSON
  And pipeline behaviour identik dengan WhatsApp (same ingestion + retrieval logic)

Scenario 2: Chatwoot payload berbeda — conditional routing
  Given webhook dari Chatwoot memiliki struktur payload berbeda dari WhatsApp
  When n8n workflow mendeteksi source channel
  Then routing conditional mengarahkan ke logic ekstraksi binary yang sesuai
  And ingestion pipeline berjalan normal setelah ekstraksi
```

#### US-3: CS Query Mendapatkan Konteks dari Screenshot Historis

**As a** Customer Service Agent,  
**I want to** AI mencari dan menganalisis ulang screenshot relevan dari database ketika saya menangani keluhan,  
**So that** AI bisa memberikan jawaban berbasis riwayat kejadian serupa.

**MoSCoW:** Must

**Acceptance Criteria:**

```
Scenario 1: Query CS memicu retrieval screenshot relevan
  Given CS mengetik pertanyaan tentang "error saat closing shift"
  When hybrid search (full-text + vector) dijalankan
  Then top-K chunks yang relevan di-retrieve (termasuk image chunks)
  And gambar asli di-fetch dari object storage
  And Gemini 2.5 Pro menganalisis ulang gambar dengan konteks pertanyaan CS
  And LLM final menggabungkan semua konteks → jawaban ke CS

Scenario 2: Tidak ada screenshot relevan — cold start
  Given CS mengetik pertanyaan spesifik
  When hybrid search tidak menemukan screenshot relevan (cold start — belum ada data)
  Then system memberi flag ke CS: "Belum ada data gambar untuk pertanyaan ini"
  And CS melanjutkan penanganan manual
```

#### US-4: Deduplikasi Screenshot

**As a** System Administrator,  
**I want to** sistem mendeteksi dan mengabaikan screenshot duplikat,  
**So that** vector DB tidak terisi data redundant dan biaya ingestion tidak terbuang.

**MoSCoW:** Should

**Acceptance Criteria:**

```
Scenario 1: Screenshot identik terkirim dua kali
  Given screenshot dengan content-hash X sudah ada di database
  When screenshot yang sama (hash X) dikirim ulang
  Then ingestion dilewati
  And metadata timestamp & message_id baru tetap tercatat
  And tidak ada pemanggilan Gemini Flash-Lite ulang

Scenario 2: Screenshot mirip tapi tidak identik (crop/resize berbeda)
  Given screenshot mirip dengan yang sudah ada tapi hash berbeda
  When screenshot baru masuk
  Then ingestion tetap dijalankan (hash tidak match)
```

#### US-5: Budget Control & Alerting

**As a** Product Manager,  
**I want to** mendapatkan alert ketika biaya Gemini API mendekati threshold,  
**So that** saya bisa mengambil tindakan sebelum biaya membengkak.

**MoSCoW:** Should

**Acceptance Criteria:**

```
Scenario 1: Monthly cost mencapai warning threshold $50
  Given total biaya Gemini API bulan ini mencapai $50
  When system mendeteksi threshold tercapai
  Then alert dikirim ke Slack/email: "Gemini API cost warning: $50/$100"

Scenario 2: Monthly cost mencapai auto-pause threshold $100
  Given total biaya Gemini API bulan ini mencapai $100
  When system mendeteksi threshold tercapai
  Then ingestion otomatis di-pause
  And semua screenshot baru di-flag ke CS manusia tanpa pemrosesan AI
  And alert critical dikirim: "Gemini API cost threshold breached: auto-pause activated"
```

#### US-6: CS Feedback Loop

**As a** Product Manager,  
**I want to** CS agent bisa memberi rating (thumbs up/down) untuk setiap jawaban AI,  
**So that** kita bisa mengukur kualitas jawaban dan melakukan perbaikan berkelanjutan.

**MoSCoW:** Could

**Acceptance Criteria:**

```
Scenario 1: CS memberi thumbs up untuk jawaban akurat
  Given AI memberikan jawaban untuk keluhan berbasis gambar
  When CS menilai jawaban dengan thumbs up
  Then rating tercatat: response_id, rating, timestamp, CS agent_id

Scenario 2: CS memberi thumbs down — trigger review
  Given AI memberikan jawaban yang kurang tepat
  When CS menilai jawaban dengan thumbs down
  Then rating tercatat dengan note opsional dari CS
  And jawaban di-flag untuk review tim product/engineering
```

### MoSCoW Summary

| Priority | User Stories |
|----------|-------------|
| **Must** | US-1 (WA screenshot), US-2 (Chatwoot screenshot), US-3 (Retrieval & re-analysis) |
| **Should** | US-4 (Deduplikasi), US-5 (Budget control) |
| **Could** | US-6 (CS feedback loop) |

---

## §9 Solution

### Design Reference

[No design link — status: Draft]

### Architecture Overview

```
   CUSTOMER (WA / Chatwoot)
            │
    ┌───────┴───────┐
    │    Teks       │   Gambar
    ▼                ▼
  [Pipeline    [n8n Vision Node]
   existing]        │
             GEMINI 2.5 FLASH-LITE
             (ingestion — structured summary)
                    │
     ┌──────────────┼──────────────┐
     ▼              ▼              ▼
  Structured    Embedding    Gambar Asli
  Summary       → VECTOR DB  → OBJECT STORAGE
  (JSON)        (Pinecone/   (S3/Supabase)
                 Qdrant)
                                    │
   CS QUERY ────────────────────────┤
     │                              │
     ▼                              ▼
  [HYBRID SEARCH]          [GAMBAR ASLI
  text + vector             di-retrieve]
     │                         │
     └─────────┬───────────────┘
               ▼
        GEMINI 2.5 PRO
        (retrieval-time — question-aware re-analysis)
               │
               ▼
        [LLM FINAL]
        Gabung semua konteks → Jawaban
```

### Coverage Map

| User Story | Component |
|------------|-----------|
| US-1 (WA screenshot) | n8n WA webhook → binary extraction → Flash-Lite node → JSON parser → vector DB write → object storage write → LLM answer |
| US-2 (Chatwoot screenshot) | n8n Chatwoot webhook → conditional routing → binary extraction → Flash-Lite node (same as US-1) |
| US-3 (Retrieval) | Hybrid search engine → top-K retrieval → object storage fetch → Pro re-analysis node → LLM final |
| US-4 (Deduplikasi) | Content-hash dedup check (pre-ingestion gate) → DB lookup |
| US-5 (Budget control) | Cost tracker (accumulate per API call) → threshold alert → auto-pause toggle |
| US-6 (CS feedback) | Rating UI component → feedback DB → analytics dashboard |

### Model Selection

| Role | Model | Rationale |
|------|-------|-----------|
| Ingestion | Gemini 2.5 Flash-Lite | $0.10/1M input. Cukup akurat untuk structured JSON summary. Volume tinggi. |
| Retrieval | Gemini 2.5 Pro | OCR Arena ELO 1643 (#7). 66.9% win rate vs Flash di OCR. Question-aware re-analysis untuk akurasi. |

### Key Technical Decisions

| Decision | Details |
|----------|---------|
| Arsitektur Dual-VLM | Flash-Lite ingestion (murah), Pro retrieval (akurat). Lihat gambar 2 kali — summary untuk retrieval, re-analysis untuk answering. |
| Satu workflow, dua channel | WA + Chatwoot berbagi ingestion & retrieval logic. Routing conditional di awal untuk ekstraksi binary. |
| Tidak backfill | Mulai dari deployment. Pipeline bersih dari noise data historis. |
| Outlet dari WA number | Lookup DB majoo — tidak perlu customer input manual ID outlet. |

### Rejected Alternatives

| Alternative | Reason Rejected |
|-------------|-----------------|
| Text Grounding only (parse → summary → embed, tanpa re-analysis) | Informasi hilang — summary generik tidak bisa menjawab pertanyaan CS spesifik (nominal transaksi, error code, timestamp) |
| Multimodal Embeddings (CLIP/Voyage) | Tetap butuh VLM untuk membaca gambar saat generate jawaban. Kompleksitas tambahan tanpa manfaat signifikan untuk use case ini. |
| Single VLM (hanya Flash atau hanya Pro untuk ingestion + retrieval) | Flash akurasinya kurang untuk retrieval question-aware. Pro terlalu mahal untuk ingestion volume tinggi. |
| GPT-4o / Claude sebagai alternatif Gemini | Gemini dipilih karena pricing lebih rendah, performa OCR untuk bahasa Indonesia baik, dan dual-model family (Flash-Lite + Pro) cocok untuk arsitektur Dual-VLM. |

---

## §10 Metric Monitoring

| Metric | DRI | Alert Threshold | Rollback Trigger |
|--------|-----|-----------------|------------------|
| Auto-resolution rate | [TBD] | <[TBD]% per minggu | <[TBD]% → evaluasi arsitektur/prompt |
| Gemini API cost | [TBD] | $50 warning, $100 auto-pause | Auto-pause ingestion |
| Response latency p95 | [TBD] | >[TBD] detik | Revert ke Flash-only mode |
| CS satisfaction (thumbs) | [TBD] | <70% thumbs-up | Review prompt template |
| Flash-Lite failure rate | [TBD] | >5% | Auto-switch ke Flash 2.5 (standard) |

---

## §11 Event & Data Tracking

| Event Name | Trigger | Maps to Metric | Sign-off |
|------------|---------|-----------------|----------|
| [TBD — event name to be confirmed by data team] | Screenshot diterima via WA/Chatwoot | Auto-resolution rate (KR1) | [TBD] |
| [TBD — event name to be confirmed by data team] | Flash-Lite analysis completed | Auto-resolution rate (KR1) | [TBD] |
| [TBD — event name to be confirmed by data team] | Flash-Lite confidence below threshold | Flash-Lite failure rate (Guardrail) | [TBD] |
| [TBD — event name to be confirmed by data team] | Screenshot di-flag ke CS manusia | Auto-resolution rate (KR1) | [TBD] |
| [TBD — event name to be confirmed by data team] | Pro re-analysis completed | Response latency (Guardrail) | [TBD] |
| [TBD — event name to be confirmed by data team] | Deduplikasi terdeteksi | Storage efficiency | [TBD] |
| [TBD — event name to be confirmed by data team] | Gemini API call cost recorded | API cost (Guardrail) | [TBD] |
| [TBD — event name to be confirmed by data team] | CS memberi rating (thumbs up/down) | CS satisfaction (Guardrail) | [TBD] |
| [TBD — event name to be confirmed by data team] | Budget threshold alert triggered | API cost (Guardrail) | [TBD] |

---

## §12 FAQ

| # | Question | Answer | Owner |
|---|----------|--------|-------|
| 1 | Kenapa tidak ada V1 (analyze-only)? | Ideation memutuskan langsung ke V2 full multimodal RAG. V1 analyze-only dianggap tidak memberikan cukup value karena AI tetap tidak belajar dari historis. | [TBD] |
| 2 | Bagaimana jika gambar tidak bisa di-download dari WA/Chatwoot? | n8n workflow harus handle download failure — retry 3x dengan exponential backoff, lalu flag ke CS jika gagal. | [TBD] |
| 3 | Apakah Gemini aman untuk data screenshot pelanggan? | Google Cloud API usage tidak menggunakan data customer untuk training (per Gemini API terms). [TBD — confirm with legal] | [TBD] |
| 4 | Berapa lama proses ingestion per screenshot? | Target <5 detik end-to-end (download → Flash-Lite → embed → store). | [TBD] |
| 5 | Bagaimana jika CS tidak setuju dengan jawaban AI? | CS bisa override dan memberikan jawaban manual. Feedback loop (US-6) akan mencatat kasus ini untuk perbaikan. | [TBD] |

### Open Items

| ID | Item | Owner | Status |
|----|------|-------|--------|
| O-1 | Frekuensi multiple screenshot dalam 1 keluhan | [TBD — CS team] | Need data |
| O-2 | Prompt template Flash-Lite (domain-specific UI majoo) | [TBD — Engineering] | Development phase |
| O-3 | N8n rate limit handler — built-in atau custom? | [TBD — Engineering] | Check n8n config |
| O-4 | Vector DB: Pinecone vs Qdrant vs existing infra? | [TBD — Infra] | Check infrastructure |
| O-5 | Object storage: S3 vs Supabase vs GCS? | [TBD — Infra] | Check infrastructure |
| O-6 | CS feedback loop — Chatwoot/WA API capability? | [TBD — Engineering] | Check API docs |

---

## §13 Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Flash-Lite OCR regression untuk angka presisi (nominal transaksi) | Medium | High — nominal salah → jawaban salah | Pro re-analysis sebagai second pass; confidence threshold untuk flag ke CS |
| Gemini API outage atau rate limit | Low | High — semua screenshot tidak bisa diproses | Queue system + exponential backoff. Flash (standard) sebagai fallback model |
| Screenshot UI majoo yang tidak dikenal Flash-Lite (cold start prompt) | Medium | Medium — classification accuracy rendah | Prompt engineering dengan examples UI majoo. Iterasi berdasarkan early production data |
| Latency Pro terlalu tinggi untuk real-time CS | Medium | Medium — CS menunggu terlalu lama | Timeout 10 detik untuk Pro → fallback ke Flash-Lite summary. Monitor p95 latency. |
| Biaya membengkak di luar ekspektasi | Medium | Medium — budget overrun | Budget threshold alert: $50 warning, $100 auto-pause. Monitor per minggu. |
| Gambar dari WA expired sebelum di-fetch ulang saat retrieval | Low | Medium — gambar tidak bisa di-re-analyze | Download & simpan ke object storage saat ingestion. Hash check sebelum fetch. |

---

## §14 Dependencies

| Dependency | Type | Status | Owner |
|------------|------|--------|-------|
| Gemini API (Flash-Lite + Pro) | External API | Available | Google Cloud |
| n8n community node `n8n-nodes-universal-llm-vision` | Community package | Available (v0.5.5, MIT) | Open source |
| n8n WhatsApp Business webhook | Internal platform | [TBD — confirm existing setup] | [TBD — Infra] |
| n8n Chatwoot webhook | Internal platform | [TBD — confirm existing setup] | [TBD — Infra] |
| Vector DB (Pinecone/Qdrant) | Infrastructure | [TBD — O-4] | [TBD — Infra] |
| Object storage (S3/Supabase/GCS) | Infrastructure | [TBD — O-5] | [TBD — Infra] |
| DB majoo (outlet lookup dari WA number) | Internal API | [TBD — confirm endpoint] | [TBD — Engineering] |

---

## §15 Launch Plan

| Phase | Scope | Target |
|-------|-------|--------|
| **Pre-launch** | Prompt engineering + prototype n8n workflow + infra setup (vector DB + object storage) | [TBD] |
| **Internal testing** | Test dengan screenshot historical (sample) — tidak backfill, hanya testing prompt + pipeline | [TBD] |
| **Soft launch** | Deploy ke 1 channel dulu (WA) — monitoring intensif 2 minggu | [TBD] |
| **Full launch** | Aktifkan Chatwoot + scaling | [TBD] |

### Rollback Plan

- Jika auto-resolution rate <[TBD]% setelah 2 minggu soft launch → pause ingestion, investigasi
- Jika Gemini API cost spike tidak wajar → auto-pause via budget control (US-5)
- Jika CS feedback negatif >50% thumbs-down → review prompt + confidence threshold sebelum lanjut full launch

---

## §16 Stakeholder Map

| Stakeholder | Role | Involvement |
|-------------|------|-------------|
| Bhakti | Reviewer | PRD review & approval (Document Status §2) |
| [TBD] | Approver | Final sign-off |
| [TBD — CS Lead] | Customer Service | Input untuk O-1 (multi-image frequency), user testing, feedback loop |
| [TBD — Engineering Lead] | Engineering | Development, n8n workflow, prompt engineering, integration |
| [TBD — Infra/DevOps] | Infrastructure | Vector DB setup, object storage, Gemini API provisioning |
| [TBD — Product] | Product Manager | PRD ownership, metric monitoring, backlog prioritization |

---

## Decision Log

| Date | Section | Decision | Reason |
|------|---------|----------|--------|
| 2026-07-15 | §9 Solution (Model) | Arsitektur Dual-VLM: Flash-Lite ingestion, Pro retrieval | Screenshot dense (error code, nominal, timestamp) — summary generik tidak cukup, butuh question-aware re-analysis. Flash-Lite hemat biaya ingestion, Pro akurat retrieval. |
| 2026-07-15 | §5 Scope | Fokus JPEG/PNG, tidak support PDF di versi ini | Customer mayoritas kirim screenshot, bukan dokumen PDF |
| 2026-07-15 | §5 Scope | Tidak backfill data historis | Mulai dari deployment — pipeline langsung bersih |
| 2026-07-15 | §9 Solution (Tech) | Outlet ID dari nomor WhatsApp terdaftar di DB majoo | Tidak perlu customer input manual ID outlet |
| 2026-07-15 | §5 Scope | Tidak ada tenant-level data restriction | Sistem CS majoo tidak menerapkan restriksi data lintas outlet |
| 2026-07-15 | §9 Solution (Channel) | Satu n8n workflow, conditional routing di awal | Logic ingestion & retrieval sama, hanya cara ekstraksi binary yang berbeda per channel |
| 2026-07-15 | §8 Requirements | Multi-image scope: [TBD] | Belum ada data apakah customer sering kirim multiple screenshot dalam 1 keluhan. Menunggu input CS team (O-1). |
