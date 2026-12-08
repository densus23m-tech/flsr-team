# FLSR Team Kit

SOP riset konten tim dengan metode **FLSR** (Finding → Listing → Sorting → Recreating) dan uji **Winning Content**.

Tujuan: berhenti menebak. Setiap konten yang kita produksi berasal dari formula yang sudah terbukti views-nya, lalu diuji dan dievaluasi.

> Prinsip: **Topik ±60–80% performa**, lalu hook, lalu editing. Jam posting, hashtag, dan caption bukan tuas utama.

## Isi repo

| Path | Untuk apa |
|---|---|
| `skill/riset-olah-konten/SKILL.md` | Panduan lengkap metode (juga skill Claude) |
| `skill/riset-olah-konten/templates/flsr-sheet.csv` | Sheet Listing + Sorting + Formula Breakdown |
| `skill/riset-olah-konten/templates/editorial-plan.csv` | Editorial plan bulanan |
| `skill/riset-olah-konten/templates/winning-content-tracker.csv` | Evaluasi & uji hipotesis |
| `skill/riset-olah-konten/references/` | Catatan kelas, webinar, 23 sesi bedah akun (bahan rujukan) |

Import ketiga CSV ke Google Sheets (File → Import → Upload), satu tab per file, lalu share ke tim.

## Setup Claude (opsional, disarankan)

Skill ini membuat Claude mengikuti SOP yang sama untuk semua anggota tim.

- **Claude Code / desktop app**: salin folder `skill/riset-olah-konten` ke `~/.claude/skills/` (Windows: `C:\Users\<nama>\.claude\skills\`).
- **Claude.ai**: zip folder `riset-olah-konten`, upload di Settings → Capabilities → Skills.

Lalu cukup minta: *"riset konten FLSR untuk niche X"*, *"bedah konten ini"*, *"kenapa konten ini sepi"*.

## Pembagian peran

| Peran | Tanggung jawab | Output |
|---|---|---|
| **Researcher** | Finding, Listing, Sorting | `flsr-sheet` terisi 25–30 konten referensi |
| **Strategist / Lead** | Recreating, pilih ide yang diuji, tulis hipotesis | Ide recreate + hipotesis mingguan |
| **Scriptwriter** | Script Hook → Tension → Solution → Call to Value | Script tabel detik \| visual \| teks layar \| audio |
| **Content Producer / Editor** | Produksi sesuai style referensi | Konten siap posting |
| **Analyst** | Isi tracker, baca retention, putuskan terbukti/tidak | `winning-content-tracker` + report |

Tim kecil boleh rangkap peran. Yang penting setiap tahap punya pemilik.

## Alur kerja (SOP)

### 1. Finding — cari 5–10 akun referensi
- Satu niche, spesifik. Utamakan akun **global** (keyword bahasa Inggris), lalu lokal.
- Cari di platform utama kita (IG/TikTok search = search engine).

### 2. Listing — catat di `flsr-sheet`
- Kolom: akun, platform, scope, followers, catatan angle.

### 3. Sorting — ambil konten terbaik berdasarkan **VIEWS**
- Rentang 3–6 bulan / 100 konten terakhir per akun.
- Ambil 5–10 konten views tertinggi per akun (outlier di atas rata-rata akun).
- **Buang yang dicurigai ads**: views tinggi, engagement jomplang (mis. 200rb views, 15 likes).
- Target: 25–30 konten = bank ide ±1 bulan.

### 4. Recreating — bedah lalu buat versi kita
Isi Formula Breakdown per konten: topik, hook angle (Fear/Desire/Kontroversi), hook 3–5 detik (visual + teks + audio), tension (konflik/kontras/cliffhanger), solution, CTA, style editing, views & tanggal.

**Pertahankan** topik, struktur hook, style editing. **Ganti** isinya: perspektif, data, pengalaman, contoh milik kita.

> ⚠️ Ambil formula/struktur, **jangan** menyalin kalimat, footage, atau aset orang lain.

### 5. Script
Format **Hook → Build Tension → Reveal Solution → Call to Value**.
- Teks di layar wajib di detik pertama (±50–75% orang nonton tanpa suara).
- Mini-hook (perubahan visual/SFX) tiap 2–4 detik. Tanpa intro, tanpa sapaan, tanpa logo di awal.
- Call to Value: satu ajakan berimbalan ("Komen FLSR, aku kirim template-nya").

### 6. Produksi & Editorial Plan
- Monthly plan dibuat ±tanggal 10 bulan sebelumnya; riset & brief tanggal 12–15.
- Isi `editorial-plan`: tanggal, platform, pilar, topik, format, link brief, talent, editor, status.

### 7. Evaluasi — cari Winning Content
1. Bandingkan konten dengan format sama.
2. Cek variabel: **Hook, Durasi, Gaya editing, Setup/lokasi, Topik**. Coret yang tidak menjelaskan selisih views.
3. Tulis hipotesis. **Uji SATU variabel per kali** (prioritas topik → hook → editing), beberapa konten per hipotesis.
4. Winning = ±5–10× rata-rata akun **dan** bisa diulang. Sekali naik baru *potential winning*.
5. Sudah winning → 70% eksploitasi, 30% testing. Views turun bertahap = audiens mulai bosan, siapkan winning berikutnya lewat FLSR lagi.

Aturan saat masih testing: jangan boost, jangan collab konten uji (traffic jadi tidak murni), jangan berhenti sebelum ±20–30 konten uji.

## Ritme mingguan (contoh)

| Hari | Kegiatan |
|---|---|
| Senin | Review tracker minggu lalu → tetapkan hipotesis minggu ini |
| Selasa | FLSR: tambah referensi, recreate ide |
| Rabu | Tulis script (batching) |
| Kamis | Shooting (batching) |
| Jumat | Editing + jadwal posting |
| Harian | Analyst update tracker 24 jam & 7 hari setelah posting |

## Metrik yang dipakai

- **Retention** = avg watch time ÷ durasi
- **ER** = (like + komen + share + save) ÷ views
- **Visiting rate** = profile visit ÷ impression
- **Following rate** = follow ÷ profile visit
- **Link rate** = link tap ÷ profile visit
- Benchmark = bulan lalu akun sendiri, bukan akun orang lain.

## Definition of Done per konten

- [ ] Ada link referensi di `flsr-sheet` (bukan ide tebakan)
- [ ] Hipotesis/variabel yang diuji tertulis
- [ ] Hook 3 lapis (visual + teks + audio) di 3 detik awal
- [ ] Satu message, satu CTA
- [ ] Tidak ada kalimat/footage hasil salin dari referensi
- [ ] Dicatat di `winning-content-tracker` setelah posting
