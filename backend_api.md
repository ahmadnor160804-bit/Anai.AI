# Kontrak API backend (rancangan)

Base URL: `https://api.example.com/v1` (placeholder; ganti dengan domain backend Anda)

## POST /auth/session
Autentikasi pengguna pribadi. Backend mengeluarkan token akses singkat.

## POST /chat
Request:
```json
{
  "message": "Buat konsep iklan depo air minum",
  "conversation_id": "optional-id"
}
```
Response:
```json
{
  "conversation_id": "conversation-id",
  "reply": "Tentu, berikut konsep iklannya..."
}
```

## POST /projects
Membuat proyek. Simpan judul, brief, status, dan pemilik.

## GET /projects
Mengambil proyek milik pengguna yang sedang login.

## POST /media/jobs
Membuat pekerjaan generasi gambar/audio/video secara asynchronous. Kembalikan job_id dan status.

## GET /media/jobs/{job_id}
Memeriksa status pekerjaan dan URL hasil yang memiliki akses privat/bertanda tangan.

Penting:
- API key penyedia AI hanya berada di server.
- Semua endpoint privat wajib memeriksa autentikasi dan kepemilikan data.
- Terapkan batas ukuran file, tipe MIME, rate limit, dan logging yang tidak menyimpan rahasia.
