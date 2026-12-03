# mnovel78/portofolio

[![Docker Pulls](https://img.shields.io/docker/pulls/mnovel78/portofolio)](https://hub.docker.com/r/mnovel78/portofolio)
[![Image Size](https://img.shields.io/docker/image-size/mnovel78/portofolio/latest)](https://hub.docker.com/r/mnovel78/portofolio/tags)

Image produksi untuk **portofolio & security knowledge base Muhammad Novel** — <https://novelwardah.com>
Kode sumber: <https://github.com/mnovel/Portofolio>

Next.js 16 (App Router, `output: 'standalone'`) yang dijalankan `node server.js` di atas `node:22-alpine`, sebagai user non-root. Seluruh halaman di-prerender saat build, jadi image ini tidak butuh database, API key, atau environment wajib.

## Kenapa image ini

- **Build di dalam image** — `npm ci` + `next build` terjadi di tahap `builder`, bukan saat container jalan.
- **Multi-arch** — satu manifest list untuk `linux/amd64` dan `linux/arm64` (aman untuk server x86 maupun Raspberry Pi/ARM).
- **Kecil** — hanya `public`, `.next/standalone`, dan `.next/static` yang masuk ke image akhir (± 98 MB per arsitektur).
- **Aman dijalankan ketat** — non-root (UID/GID 1001), tanpa capability, kompatibel dengan `read_only: true`.

## Tag

| Tag | Keterangan |
| --- | --- |
| `latest` | build terbaru dari branch `main` |
| `main` | build terakhir dari branch `main` |
| `<git-sha>` | build dari commit tertentu, mis. `209956b` |

## Menjalankan

```bash
docker run -d \
  --name novel-portfolio \
  --restart unless-stopped \
  -p 127.0.0.1:3000:3000 \
  mnovel78/portofolio:latest
```

Buka <http://localhost:3000>. Container hanya listen di loopback; untuk akses publik letakkan di belakang reverse proxy (Nginx/Caddy/Traefik).

### Docker Compose

```yaml
services:
  novel-portfolio:
    image: mnovel78/portofolio:latest
    pull_policy: always
    container_name: novel-portfolio
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid
    environment:
      - NODE_ENV=production
```

## Detail

| Item | Nilai |
| --- | --- |
| Port | `3000` (container listen di `0.0.0.0:3000`) |
| Arsitektur | `linux/amd64`, `linux/arm64` |
| User | `nextjs` (UID/GID 1001) |
| Base image | `node:22-alpine` |
| Ukuran pull | ± 98 MB per arsitektur |
| Environment | opsional: `PORT`, `HOSTNAME`, `NODE_ENV=production` |
| Filesystem | aman dengan `read_only: true`; sediakan `tmpfs` untuk `/tmp` |

Tidak ada secret, volume, atau dependency eksternal yang diperlukan.

## Pembaruan image

Image dibangun otomatis oleh GitHub Actions pada setiap push ke branch `main`, lalu tersedia di Docker Hub. Untuk memakai versi terbaru:

```bash
docker compose pull && docker compose up -d
```

## Lisensi

Konten (artikel, tulisan, dan aset visual) adalah © Muhammad Novel. Kode sumber tersedia di GitHub untuk dibaca dan dipakai sebagai referensi.
