# Deploy Daily Routine Green Maroon

Project ini sudah deploy-ready untuk Render + Aiven MySQL.

## 1. Upload ke GitHub

```bash
git init
git add .
git commit -m "deploy daily routine"
git branch -M main
git remote add origin https://github.com/USERNAME/green-maroon-routine.git
git push -u origin main
```

Jangan upload `.env`. File `.gitignore` sudah disiapkan.

## 2. Buat database online

Buat Aiven MySQL Free. Setelah service aktif, copy koneksi:

- Host
- Port
- User
- Password
- Database name

Buka DBeaver, connect ke Aiven MySQL, pilih database-nya, lalu execute `schema.hosting.sql`.

## 3. Deploy ke Render

Render > New > Web Service > Connect repo GitHub.

Build command:

```bash
npm install
```

Start command:

```bash
npm start
```

Environment variables:

```env
DB_HOST=isi_host_aiven
DB_PORT=isi_port_aiven
DB_USER=isi_user_aiven
DB_PASSWORD=isi_password_aiven
DB_NAME=isi_database_aiven
DB_SSL=true
DB_SSL_REJECT_UNAUTHORIZED=false
```

`PORT` tidak perlu diisi di Render.

## 4. Test

Buka:

```text
https://nama-app.onrender.com/api/health
```

Harus muncul:

```json
{ "ok": true, "storage": "MariaDB aktif" }
```

## Catatan music upload

Versi ini menyimpan upload audio ke database (`music_tracks.audio_data`), bukan ke folder lokal. Jadi upload lagu tetap kebaca setelah redeploy/restart hosting.

Batas upload di backend: 10 MB per audio.
