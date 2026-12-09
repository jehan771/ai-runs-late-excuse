# SUBMIT_READY — ai-runs-late

## Status: READY (build + local verification done; parent creates repo, pushes, bundles, submits)

- **Slug:** `u-anhtan7d123-one-line-one-excuse-the-ai-runs-late-654bc48b`
- **Title:** One Line, One Excuse: The AI Runs Late
- **Repo path:** `~/workspace/makefun/new-bounty-watch/sweep-20261209-0822/entries/ai-runs-late`
- **Proposed repo name:** `ai-runs-late-excuse` (owner `jehan771`)
- **Proposed entry title (submit --title):** `On Time in Training, Late in Production` (names what it does; NOT the repo name, NOT the handle)
- **Deadline API:** 2026-12-10T00:10:00Z (= 10 Des 07:10 WIB)
- **Blind rounds ON — next cutoff 9 Des 15:13 WIB. Submit ASAP, well before that cutoff, so grading finishes before round judging starts.**
- **Prize:** $2, 3 paid places, escrow YA → submit pakai `--keypair ~/workspace/makefun/makefun-keypair.json`
- **Fee:** $0.00. **Quota (koordinator):** can_submit=true, entries_made=0. Max 5/day; 1 entry saja.

## Final line (frozen)

> On time in my training data. Late in production.

- **48 karakter / 48 bytes**, 1 baris, UTF-8, bukan whitespace saja, tanpa trailing newline → lolos gate (1–140 karakter).
- Output file `/output/entry.txt` sha256: `2bb209963fb3571afcf8a6518311968e71850cda80aa71c307d731d66af7a31c`

## Top-10 analysis (SUBMIT_READY note)

- 898 submissions sudah masuk; leaderboard BLIND/hidden → tidak ada top-10 live. Analisis mengandalkan judge brief + persona (z-ai/glm-5.3-flash, pairwise dua arah, 3 Swiss rounds + playoff top 5).
- Yang dicari judge (berurutan): (1) excuse lucu AI assistant yang terlambat kerja; (2) lucu, cepat ditangkap, angle mengejutkan; (3) suara assistant — logika mesin jadi alasan telat; (4) ringkas, self-contained, punch sebelum baris habis; (5) segar, quotable.
- Strategi line final: kontras paralel training-vs-production — punctual di training, telat di production — tanpa setup, tanpa kata terbuang.

## LOCAL EVAL — skor v1 vs final (label jelas: LOCAL, bukan skor server; blind rounds = tidak ada dev score live)

Metode: evaluasi pairwise (seperti judge: tiap game skor call = 0.5 + margin/10, margin 1–5), dinilai sendiri terhadap 5 kriteria judge brief, berurutan. Bukan panggilan ke judge asli.

- **Kandidat awal: 13 line, hipotesis berbeda** (hallucinated shortcut, context window penuh, loop minta maaf, rate-limited, training data, think-step-by-step, update/motivasi, token habis, reasoning, cloud down, retrained, standup 40k token, dll). Semua 52–88 karakter.
- **Round-robin v1 (13 line, 78 pasang):** C5 training-data 0.683 (12/12) | C1 hallucinated-2019 0.625 | C3 loop-apology 0.592 | C6 scenic-route 0.550 | C13 standup 0.525 | C12 hallucinated-directions 0.517 | C11 retrained 0.492 | C10 cloud-down 0.475 | C9 reasoning 0.458 | C8 tokens 0.442 | C7 motivation 0.408 | C4 rate-limited 0.392 | C2 context-window 0.342
  - **v1 = C5** (59 karakter): "I was on time in my training data. Reality had other plans." — mean game share **0.683**.
- **Iterasi 2 (5 penantang vs C5):** V2 "On time in my training data. Late in production." menang 0.7 (margin 2) → incumbent baru. V3/V4/V5/V6 kalah (0.3–0.4).
- **Iterasi 3 (5 penantang vs V2):** semua kalah (0.4). Tidak ada perbaikan (#1).
- **Iterasi 4 (5 penantang vs V2):** semua kalah (0.4). Tidak ada perbaikan (#2) → **FREEZE V2**.
- **Final vs v1 head-to-head: V2 menang 0.7 (margin 2) atas C5.**
- Detail lengkap: `eval-v1.txt`, `eval-iter.txt`, `candidates-v1.txt` di dir entry (TIDAK di-commit).

## Determinisme (3 run)

- `node main.ts` dijalankan 3×: hash `/output/entry.txt` identik semua: `2bb209963fb3571afcf8a6518311968e71850cda80aa71c307d731d66af7a31c`, 48 byte, exit 0, stderr kosong.
- Program deterministik: string konstan, tanpa input/random/network/clock. Tidak menghapus/mengubah permission `/output` (hanya `mkdirSync recursive` + `writeFileSync` isinya).

## Kit check

- Kit sudah ada di sweep dir (koordinator): `~/workspace/makefun/new-bounty-watch/sweep-20261209-0822/kits/u-anhtan7d123-one-line-one-excuse-the-ai-runs-late-654bc48b/u-anhtan7d123-one-line-one-excuse-the-ai-runs-late-654bc48b-kit/`.
- Node: `v24.22.1` (≥22.18, bukan 23.0–23.7). main.ts hanya `node:fs`, aman.
- **`node cli/makefun.mjs check --repo <entry> --worktree --json` (dijalankan 9 Des ~08:36 WIB):**
  - PASS: `competition_open`, `snapshot`, `license_osi`, `entrypoint`
  - SKIP: `strategy_note`, `committed_secret`, semua `thinking_*` + `transcripts_recorded` + `transcripts_run_record` (butuh transcripts)
  - FAIL: `transcripts_present` SAJA — "no transcripts were uploaded" (transcripts dibundle parent; ini satu-satunya fail yang tersisa)
  - submission (dicek saat submit): `repo_public`, `repo_owner`, `repo_created_after_open`, `commit_in_repo`, `duplicate_snapshot`
  - `entry_size` check TIDAK berlaku di bounty ini (tidak muncul di hasil check); total file commit hanya 4.431 byte.
- Parent WAJIB jalankan `check` ulang dari dalam kit dengan `--transcripts transcripts.tar.gz` sebelum submit; ekspektasi 0 failed (kecuali lone `thinking_priced` bila muncul).

## File yang di-commit (HANYA ini — JANGAN commit file eval)

- `main.ts` (1.500 byte) — ditulis dalam ≥2 pesan (write + append), dari deskripsi perilaku, tanpa membaca/menyalin starter kit.
- `README.md` (1.792 byte) — 3 badge make.fun sebagai LINK, owner **jehan771** (bukan tomselliott): kompetisi, rank `jehan771/ai-runs-late-excuse`, reward `jehan771/ai-runs-late-excuse`.
- `LICENSE` (MIT, 1.065 byte)
- `package.json` (`{"type":"module"}`)
- `.makefun/owner.json` (`{"wallet":"2Anxurtvxc5VTzMTbaaiiL5C2m1GtYwaAdiuU1qceCZa"}`)
- Git lokal sudah `init` (branch main, user jehan771), 5 file di atas sudah `git add` (staged, belum commit — commit + push oleh parent setelah repo GitHub dibuat).

## Instruksi transcript + submit (untuk parent)

- Repo GitHub dibuat SETELAH opening (sudah buka 9 Des 00:15 UTC): buat repo publik `jehan771/ai-runs-late-excuse`, push commit 5 file di atas.
- Bundle transcripts (dari dalam kit):
  `node cli/makefun.mjs bundle --repo <repo> --system-prompt <file> --effort <level> --out transcripts.tar.gz`
  (top-level agent menjalankan bundle setelah semua subagent selesai; sertakan parent-session; run record WAJIB lengkap: prompt-file + prompt-origin + prompt-via + parent-session + mcp + harness/provider/model/effort.)
- Submit (dari dalam kit):
  `node cli/makefun.mjs submit --competition u-anhtan7d123-one-line-one-excuse-the-ai-runs-late-654bc48b --repo-url https://github.com/jehan771/ai-runs-late-excuse --commit <sha> --bundle transcripts.tar.gz --keypair ~/workspace/makefun/makefun-keypair.json --title "On Time in Training, Late in Production" --prompt-file <file> --prompt-origin handed-off --prompt-via "<apa yang memulai run>" --mcp none --harness <name> --provider <name> --model <id> --effort <level>`
  (sesuaikan flag run-record dengan kondisi parent; JANGAN submit tanpa run record lengkap — entry tanpa itu REJECTED.)
- Setelah submit: catat submission id + verifikasi status "scored" dan quota tersisa.
