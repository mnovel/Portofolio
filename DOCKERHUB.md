# mnovel78/portofolio

Image produksi untuk **portofolio & security knowledge base Muhammad Novel** — <https://novelwardah.com>

Next.js 16 (App Router, `output: 'standalone'`) yang di-serve oleh `node server.js` di atas `node:22-alpine`, berjalan sebagai user non-root (`nextjs`, UID 1001). Image dibangun dengan build multi-stage, jadi Node.js dan Next.js build terjadi saat pembuatan image — bukan di dalam container runtime.

## Tag

| Tag | Keterangan |
| --- | --- |
| `latest` | build terbaru dari branch `main` (manifest `linux/amd64` + `linux/arm64`) |
| `<git-sha>` | build dari commit tertentu, mis. `8867642` |

## Menjalankan

```bash
docker run -d \
  --name novel-portfolio \
  --restart unless-stopped \
  -p 127.0.0.1:3000:3000 \
  -e NODE_ENV=production \
  mnovel78/portofolio:latest
```

Atau dengan Compose:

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

- **Port:** `3000` (di dalam container). Image mengikat `HOSTNAME=0.0.0.0` sehingga bisa dipetakan ke port host.
- **Arsitektur:** `linux/amd64`, `linux/arm64` (single manifest list).
- **User:** non-root `nextjs` (UID/GID 1001).
- **Filesystem:** aman dijalankan dengan `read_only: true`; gunakan `tmpfs` untuk `/tmp`.
- **Ukuran pull:** ± 98 MB per arsitektur (base Alpine + output standalone).
- **Tanpa secret/environment wajib** — seluruh halaman di-prerender saat build; tidak butuh database atau API key.

## Sumber

Kode sumber, panduan build, dan alur deploy: <https://github.com/mnovel/Portofolio>

Image ini di-build otomatis oleh GitHub Actions (`.github/workflows/docker-publish.yml`) pada setiap push ke branch `main` — build multi-arch `linux/amd64` + `linux/arm64` langsung di-push ke Docker Hub.
