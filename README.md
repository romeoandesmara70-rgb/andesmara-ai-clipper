# Andesmara AI Clipper — starter MVP

## Yang sudah tersedia
- Antarmuka responsif untuk HP/laptop.
- Input URL YouTube/Facebook dan preview embed YouTube jika diizinkan.
- Upload video lokal untuk preview di browser.
- Form transkrip + endpoint Netlify Function yang menganalisis transkrip memakai OpenAI.
- Hasil kandidat momen: skor potensi, alasan, inti pembahasan, hook, dan tag.

## Batasan tahap awal
- Upload video belum otomatis diekstrak audionya/transkripnya.
- Link YouTube/Facebook belum otomatis diunduh atau ditranskrip. Akses unduh bergantung izin, platform, dan kebijakan hak cipta.
- Timestamp hanya akurat jika transkrip yang dimasukkan memuat timestamp. AI tidak boleh menebak waktu.
- Pemotongan/export video otomatis dan subtitle masih tahap integrasi berikutnya.

## Deploy ke Netlify
1. Upload folder proyek ini ke GitHub, lalu hubungkan repository ke Netlify (atau deploy folder melalui metode yang didukung Netlify).
2. Pastikan build publish directory adalah `.` dan functions directory `netlify/functions`.
3. Di Netlify: Site configuration → Environment variables, tambahkan `OPENAI_API_KEY`.
4. Redeploy site.
5. Buka aplikasi, masukkan transkrip yang cukup lengkap, lalu klik Analisis dengan AI.

Jangan pernah menaruh API key di file HTML atau membagikannya di browser.
