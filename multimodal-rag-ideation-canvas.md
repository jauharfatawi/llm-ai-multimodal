# Multimodal RAG — Image Support untuk AI Customer Service

**Ideation Canvas** | 2026-07-15 | Status: Draft

---

## Platform Context

```
Platform      : majoo (SaaS FnB & Services)
Problem       : Pipeline RAG existing (n8n + LLM) hanya bisa memproses teks.
                Customer (admin, manager, owner outlet) sering mengirim
                screenshot kendala via WhatsApp & Chatwoot — AI tidak bisa
                membaca gambar, semua harus di-handle manual oleh CS.
Target User   : Admin outlet, Manager outlet, Owner outlet
Channel       : WhatsApp Business + Chatwoot (in-app chat)
Cost of       : Backlog CS meningkat seiring pertumbuhan outlet.
Inaction        Setiap screenshot yang tidak bisa diproses AI = 1 tiket manual.
```

---

## Arsitektur Dual-VLM

```
   CUSTOMER (WA / Chatwoot)
            │
    ┌───────┴───────┐
    │    Teks       │   Gambar
    ▼                ▼
  [Pipeline    [n8n Vision Node]
   existing]        │
             GEMINI 2.5 FLASH-LITE
             (ingestion — cepat, murah)
                    │
     ┌──────────────┼──────────────┐
     ▼              ▼              ▼
  Structured    Embedding    Gambar Asli
  Summary       → VECTOR DB  → STORAGE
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
        (retrieval-time — question-aware,
         baca ulang gambar dengan konteks
         pertanyaan CS spesifik)
               │
               ▼
        [LLM FINAL]
        Gabung semua konteks →
        Jawaban ke Customer
```

---

## Model Selection

| Role | Model | Alasan |
|------|-------|--------|
| **Ingestion** | Gemini 2.5 Flash-Lite | $0.10/1M input, $0.40/1M output. Cukup akurat untuk structured summary + embedding. |
| **Retrieval-Time** | Gemini 2.5 Pro | OCR ELO 1643 (#7). 66.9% win rate vs Flash di OCR Arena. Question-aware re-analysis untuk akurasi tinggi. |

**Estimasi biaya (sebelum optimasi)**: 10.000 screenshot/bulan ≈ $1.30 (ingestion) + ~$26 (retrieval, asumsi 10% screenshot di-retrieve) = ~$27/bulan

---

## Cost Optimization Strategy — Retrieval

Target: mengurangi biaya Gemini 2.5 Pro di retrieval-time tanpa menurunkan akurasi.

### Lapis 1: Gemini Context Caching (auto-enabled, 0% effort)
Gemini 2.5+ punya implicit caching by default. Konten yang dikirim berulang otomatis di-cache — hanya charge **10% dari harga normal** untuk token yang kena cache hit.

**Cara maksimalkan:**
```
Prompt Structure:
┌──────────────────────────────────────┐
│ SYSTEM INSTRUCTION (static)          │ ← di-cache → 10% cost
│ - "Kamu adalah AI support majoo..."  │
│ - Output JSON schema                 │
│ - Domain knowledge UI majoo          │
├──────────────────────────────────────┤
│ QUERY + IMAGE (dynamic)              │ ← standard cost
│ - Pertanyaan CS spesifik             │
│ - Screenshot asli dari storage       │
└──────────────────────────────────────┘
```

Taruh instruksi sistem dan JSON schema di AWAL prompt — bagian paling panjang dan statis → selalu cache hit. Penghematan: **45-60%** pada Pro input tokens.

### Lapis 2: Tiered Retrieval Routing (rule-based, low effort)
Tidak semua query CS butuh Pro. Banyak cukup dari Flash-Lite summary saat ingestion.

```
CS Query masuk
       │
       ▼
┌─────────────────────┐
│  Query Classifier   │ ← rule-based atau Flash-Lite
│  (simple/complex)   │
└─────────────────────┘
       │
   ┌───┴───┐
   ▼       ▼
SIMPLE   COMPLEX
   │       │
   ▼       ▼
Flash-   Pro re-analysis
Lite     + gabung konteks
summary
saja
```

| Kategori Query | Route ke | Contoh |
|---|---|---|
| Jumlah / statistik | Flash summary saja | "Ada berapa laporan error hari ini?" |
| Detail presisi (error code, nominal, timestamp) | Pro re-analysis | "Error code apa di transaksi #4421?" |
| Screenshot type=laporan (chart/grafik) | Flash summary saja | "Total penjualan outlet X?" |
| Screenshot type=error/transaksi | Pro re-analysis | "Kenapa transaksi ini gagal?" |

Penghematan: **40-60%** query tidak perlu Pro sama sekali.

### Lapis 3: Semantic Cache pada Hasil Pro (medium effort)
Query mirip dalam waktu dekat → hasil Pro sebelumnya dipakai ulang tanpa panggil API.

```
Query → embed → cek semantic cache (Redis)
   │
   ├─ Similarity > 0.92 → return cached result (0 API call)
   └─ Similarity < 0.92 → panggil Pro → simpan ke cache
```

Efektif untuk CS team yang sering menangani keluhan serupa. Penghematan: **10-30%**.

### Lapis 4: Confidence-Gated Pro Call (low effort)
Cegah Pro terpanggil saat retrieval score rendah atau screenshot tidak dense:

```
Retrieve top-K image chunks
   │
   ├─ Retrieval score < threshold → skip Pro, pakai Flash summary
   ├─ Screenshot type = "laporan"/"stok" → skip Pro (tidak dense)
   └─ Screenshot type = "error"/"transaksi" + score OK → panggil Pro
```

Penghematan: **5-15%** fewer wasted Pro calls.

### Dampak Gabungan

| Lapis | Strategi | Kompleksitas | Penghematan Pro |
|-------|----------|-------------|-----------------|
| 1 | Gemini implicit context caching | Nol (auto) | 45-60% |
| 2 | Tiered query routing | Rendah | 40-60% fewer calls |
| 3 | Semantic cache hasil Pro | Menengah | 10-30% |
| 4 | Confidence-gated Pro call | Rendah | 5-15% |
| **Total** | | | **65-85% pengurangan biaya retrieval** |

**Estimasi biaya (setelah optimasi)**: dari ~$26/bulan → **~$4-9/bulan** untuk Pro retrieval.

---

## Fase Implementasi (V2 — Full Multimodal RAG)

| Fase | Scope | Key Deliverables |
|------|-------|-----------------|
| **V2** | Full pipeline: ingestion + storage + retrieval + re-analysis | • n8n workflow WA + Chatwoot image handling • Gemini Flash-Lite ingestion node • Vector DB setup + embedding • Object storage (S3/Supabase) • Pro re-analysis node • LLM final integration |

Tidak ada V1 — langsung V2. Backfill data historis tidak diperlukan, mulai dari deployment saja.

---

## Flow Diagram

### Ingestion (setiap screenshot masuk)

```
WA/Chatwoot Webhook
  → Detect MIME type = image/jpeg, image/png
  → Download media binary
  → Resize/compress jika > 5MB
  → Content-hash dedup check
  → Gemini 2.5 Flash-Lite analyze (structured prompt)
     Output JSON:
       - screenshot_type: error|laporan|transaksi|stok|lainnya
       - error_code: string|null
       - transaction_id: string|null
       - nominal: string|null
       - timestamp_in_screenshot: string|null
       - ui_page: string|null
       - description: string
       - confidence: 0-1
  → if confidence < threshold → flag ke CS manusia
  → Generate embedding dari summary → vector DB
  → Simpan gambar asli → object storage
  → Simpan metadata (outlet_id dari WA number, timestamp, message_id)
  → Gabung summary + teks customer → LLM jawab
```

### Retrieval (setiap query CS) — optimized with tiered routing + caching

```
CS Query masuk
  → Query classifier: simple vs complex
  → SIMPLE (jumlah/statistik, laporan/chart):
      → Hybrid search (full-text + vector)
      → Retrieve top-K text chunks
      → Pakai Flash-Lite summary dari ingestion → LLM jawab
      → Kirim response ke WA/Chatwoot
  
  → COMPLEX (detail presisi, error code, nominal, timestamp):
      → Cek semantic cache (Redis): similar query sebelumnya?
      → Cache hit (similarity > 0.92):
          → Return cached Pro result → LLM jawab
      → Cache miss:
          → Hybrid search (full-text + vector)
          → Retrieve top-K chunks (text + image)
          → Jika ada image chunk ter-retrieve:
              → Confidence gate:
                  • Retrieval score < threshold → skip Pro, Flash summary saja
                  • Screenshot type = "laporan"/"stok" → skip Pro (tidak dense)
                  • Screenshot type = "error"/"transaksi" + score OK → panggil Pro
              → Fetch gambar asli dari storage
              → Gemini 2.5 Pro re-analyze (dengan implicit context caching)
                 "User bertanya: {query}.
                  Extract spesifik yang relevan dengan pertanyaan ini."
              → Jika Pro confidence < threshold → gunakan Flash-Lite summary saja
              → Simpan hasil ke semantic cache (TTL: 2 jam)
          → Gabung semua konteks → LLM generate jawaban
          → Kirim response ke WA/Chatwoot
```

---

## Decision Log

```
[2026-07-15] §Model — Keputusan: Arsitektur Dual-VLM (Flash-Lite ingestion, Pro retrieval)
           | Alasan: Screenshot dense (error code, nominal, timestamp) — summary
             generik tidak cukup, butuh question-aware re-analysis. Flash-Lite
             untuk hemat biaya ingestion, Pro untuk akurasi retrieval.

[2026-07-15] §Scope — Keputusan: Fokus JPEG/PNG, tidak support PDF di v2
           | Alasan: Customer mayoritas kirim screenshot, bukan dokumen PDF.

[2026-07-15] §Backfill — Keputusan: Tidak backfill data historis
           | Alasan: Mulai dari deployment saja, biar pipeline langsung bersih.

[2026-07-15] §Customer ID — Keputusan: Outlet ID dari nomor WhatsApp terdaftar di DB majoo
           | Alasan: Tidak perlu customer input manual ID outlet.

[2026-07-15] §Privacy — Keputusan: Semua CS bisa akses semua data lintas outlet
           | Alasan: Tidak ada tenant-level data restriction di majoo CS system.

[2026-07-15] §Multi-Image — Keputusan: [TBD]
           | Alasan: Belum ada data apakah customer sering kirim multiple screenshot
             dalam 1 keluhan.

[2026-07-15] §Channel — Keputusan: Dua channel (WA + Chatwoot), satu n8n workflow
             dengan conditional routing di awal
           | Alasan: Logic ingestion & retrieval sama, bedanya hanya di cara
             ekstrak binary dari payload masing-masing channel.

[2026-07-15] §Cost — Keputusan: 4-lapis cost optimization strategy untuk retrieval
           | Alasan: Biaya Pro retrieval bisa ditekan 65-85% dengan kombinasi
             implicit context caching (Gemini native), tiered query routing
             (simple → Flash, complex → Pro), semantic cache (Redis), dan
             confidence-gated Pro call. Dari estimasi $26/bulan → $4-9/bulan.

[2026-07-15] §Cost — Keputusan: Taruh system prompt statis di awal setiap Pro call
           | Alasan: Memaksimalkan Gemini implicit cache hit rate. Bagian statis
             (instruksi sistem, JSON schema, domain knowledge) selalu di-cache
             dan hanya kena charge 10%.

[2026-07-15] §Cost — Keputusan: Semantic cache TTL = 2 jam, similarity threshold = 0.92
           | Alasan: Query CS biasanya repetitif dalam window singkat (shift kerja).
             TTL 2 jam cukup untuk menangkap repetisi tanpa stale cache.
             Threshold 0.92 tinggi untuk menghindari false positive.
```

---

## Edge Cases Covered

| ID | Case | Handling |
|----|------|----------|
| 1a | Gambar buram/resolusi rendah | Confidence threshold Flash-Lite → fallback ke CS manusia |
| 1b | Bukan screenshot support (meme/stiker/foto random) | Klasifikasi type="non-support" → abaikan dari RAG |
| 1c | Multiple gambar dalam 1 keluhan | [TBD] |
| 1d | Gambar + teks tidak related | LLM prompt: bedakan konteks gambar vs teks |
| 1e | Nomor WA tidak terdaftar di DB | Auto-reply: "Nomor Anda belum terdaftar..." |
| 1f | Gemini API rate limit | Queue system / exponential backoff |
| 2a | Gambar retrieved tidak relevan dengan query | Pro confidence threshold → jangan dipaksakan di final answer |
| 2b | Gambar expired/broken di storage | Fallback: pakai Flash-Lite summary saja |
| 2c | Cold start (belum ada data) | Flag ke CS: "Belum ada data gambar untuk pertanyaan ini" |
| 3b | Duplicate screenshot | Content-hash dedup sebelum ingestion |
| 3c | Gambar terlalu besar (>5MB) | Auto resize/compress |
| 3d | PDF input | Tidak di-handle (out of scope v2) |
| 4a | Flash-Lite failure vs Pro failure | Alert terpisah — Flash-Lite fail gap knowledge, Pro fail masih ada fallback summary |
| 4b | Token cost spike | Budget threshold alert: $50 warning, $100 auto-pause |
| 4c | Feedback loop | CS rating (thumbs up/down) per response |
| 5a | WhatsApp vs Chatwoot payload beda | Satu workflow, conditional routing |
| 5b | Semantic cache stale — jawaban outdated | TTL 2 jam + invalidate on new related query |
| 5c | Query classifier salah routing (simple query kena route ke Pro) | Monitor routing accuracy, threshold adjustment periodik |
| 5d | Implicit cache miss — context caching gagal | System prompt tetap di awal, monitor cache hit rate via `usage.total_cached_tokens` |

---

## Open Items

| ID | Item | Status |
|----|------|--------|
| O-1 | Multiple gambar dalam 1 keluhan — seberapa sering? | [TBD — need data from CS team] |
| O-2 | Prompt template untuk Flash-Lite (domain-specific untuk UI majoo) | To be designed in development phase |
| O-3 | N8n rate limit handler — apakah sudah ada built-in? | [TBD — check n8n config] |
| O-4 | Vector DB pilihan — Pinecone vs Qdrant vs alternatif lain? | [TBD — check existing infrastructure] |
| O-5 | Object storage pilihan — S3 vs Supabase vs GCS? | [TBD — check existing infrastructure] |
| O-6 | CS feedback loop — mekanisme rating di Chatwoot/WA? | [TBD — check Chatwoot API capability] |
| O-7 | Semantic cache infrastructure — Redis tersedia di existing stack? | [TBD — check infrastructure] |
| O-8 | Query complexity classifier — rule-based atau pakai Flash-Lite? | To be designed in development phase |

---

## Next Steps

1. Konfirmasi open items (survey CS team untuk O-1, check infra untuk O-4, O-5)
2. `/majoo_prd_create` — formalisasi PRD lengkap
3. Sprint planning — breakdown task development
4. Prompt engineering — desain Flash-Lite + Pro prompt
5. Prototype n8n workflow
