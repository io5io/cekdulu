# CekDulu

CekDulu adalah aplikasi evidence-first AI untuk membantu memeriksa pesan, tautan, klaim, promo, dan penawaran yang mencurigakan.

Aplikasi mencari sumber web terkini, memprioritaskan sumber yang lebih kredibel, lalu menyusun analisis berdasarkan bukti yang ditemukan.

## Fitur MVP

- Input berupa pesan, klaim, atau URL
- Pencarian sumber web secara langsung
- Prioritas sumber pemerintah, pendidikan, dan situs pihak pertama
- Deduplicasi domain sumber
- Analisis AI berbasis sumber yang ditemukan
- Verdict: AMAN, WASPADA, atau BERISIKO
- Risk level: LOW, MEDIUM, atau HIGH
- Bukti dengan tautan sumber
- Red flags, limitations, dan recommended action
- Tampilan responsif tanpa framework frontend

## Arsitektur

Static Web Interface
→ n8n Analyze API
→ SearXNG Web Search
→ Ollama AI Analysis

SearXNG dan Ollama dijalankan sebagai layanan self-hosted dan tidak diekspos langsung ke internet publik.

## Menjalankan Frontend

1. Clone repository ini.
2. Masuk ke folder cekdulu.
3. Jalankan: python3 -m http.server 8088
4. Buka: http://127.0.0.1:8088

## Keamanan

Jangan memasukkan password, OTP, nomor kartu, private key, API key, atau data pribadi sensitif.

Hasil CekDulu merupakan pemeriksaan awal berdasarkan sumber publik, bukan jaminan mutlak atau pengganti verifikasi melalui kanal resmi.

## Teknologi

- HTML, CSS, dan JavaScript
- n8n
- SearXNG
- Ollama
- Qwen3 4B Instruct
- Docker dan rootless Podman

## License

MIT
