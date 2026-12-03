# Portfolio — Muhammad Novel

Website portofolio dan basis pengetahuan keamanan siber milik **Muhammad Novel** — Security Engineer, Penetration Tester & Security Analyst.
Dibangun dengan **Next.js 16 (App Router)**, **Tailwind CSS v4**, dan **MDX**, lalu di-*ship* sebagai image Docker (build multi-stage) yang dipublikasikan ke Docker Hub.

- 🌐 Live: <https://novelwardah.com>
- 🐳 Image: `mnovel78/portofolio:latest`

## Fitur

- **Landing page** dengan ringkasan profil, domain keahlian, studi kasus unggulan, dan kanal kontak.
- **About** — pendidikan, pengalaman kerja (RSUD dr. R. Soedarsono Kota Pasuruan, CSIRT UMM), dan kepemimpinan organisasi.
- **Projects** — implementasi nyata di infrastruktur IT rumah sakit (SIMRS), SIEM/IDS, dan keamanan aplikasi web.
- **Certifications** — galeri sertifikasi (EC-Council CND/ECIH, Cisco CCNA/CyberOps, Oracle Academy, Google Cloud, Dicoding).
- **Blog**, **CTF Writeups**, **Resources** — artikel MDX yang di-render dari folder `content/`.
- **SEO & PWA** — metadata, sitemap, robots, `llms.txt`, `manifest.webmanifest`, ikon, redirect email-protection.
- **Security headers** — HSTS, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` (lihat `next.config.ts`).

## Stack

| Bagian | Teknologi |
| --- | --- |
| Framework | Next.js 16.4 (App Router, Turbopack, `output: 'standalone'`) |
| UI | React 19, Tailwind CSS v4, lucide-react |
| Konten | MDX (`next-mdx-remote` + `gray-matter`) |
| Bahasa | TypeScript 5 |
| Runtime | Node.js 22 Alpine (container non-root) |
| Distribusi | Docker multi-stage → Docker Hub → `docker compose pull` di server |

## Struktur proyek

```
content/               # artikel: blog/, ctf-writeups/, resources/ (MDX + frontmatter)
public/                # aset statis, ikon, llms.txt, profile.json
src/app/               # route App Router (page.tsx, layout.tsx, sitemap.ts, robots.ts, manifest.ts)
src/components/        # layout/, sections/, ui/, certificates/, resources/
src/data/              # portfolio.ts, projects.ts (data profil & proyek)
src/lib/               # mdx.ts (loader konten), utils.ts
Dockerfile             # multi-stage: deps → builder → runner
docker-compose.yml     # runtime server: pull image dari Docker Hub
.dockerignore          # konteks build bersih (tanpa node_modules, .next, .git)
```

## Menjalankan lokal

Butuh Node.js 22+.

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # build produksi (standalone)
npm run start    # jalankan hasil build
npm run lint     # ESLint
```

## Menulis konten

Tambahkan file `.mdx` di salah satu folder `content/`:

```mdx
---
title: "Judul Artikel"
date: "2026-12-03"
summary: "Ringkasan singkat yang tampil di kartu daftar artikel."
tags: ["IncidentResponse", "BlueTeam"]
category: "Blue Team & IR"        # khusus resources
difficulty: "Medium"              # khusus ctf-writeups: Easy | Medium | Hard | Insane
platform: "TryHackMe"             # khusus ctf-writeups
---

Isi artikel (Markdown/MDX).
```

Field dibaca oleh `src/lib/mdx.ts`; nama file menjadi `slug` pada URL (`/blog/<slug>`, `/ctf-writeups/<slug>`, `/resources/<slug>`).

## Docker

Build Node.js dijalankan **di dalam Docker** (tidak perlu `.next` lokal). Tahap `deps` menjalankan `npm ci`, `builder` menjalankan `npm run build`, dan `runner` hanya membawa `public`, `.next/standalone`, serta `.next/static` di atas `node:22-alpine` dengan user non-root `nextjs`.

### Otomatis via GitHub Actions

Workflow `.github/workflows/docker-publish.yml` membangun image multi-arch (`linux/amd64,linux/arm64`) dan push ke Docker Hub setiap ada push ke `main` (bisa juga dijalankan manual lewat *Run workflow*). Tag yang dihasilkan: `latest`, `<git-sha>` singkat, dan `main`.

Butuh dua repository secret di GitHub (**Settings → Secrets and variables → Actions**):

| Secret | Isi |
| --- | --- |
| `DOCKERHUB_USERNAME` | `mnovel78` |
| `DOCKERHUB_TOKEN` | Docker Hub personal access token dengan akses read/write |

### Build & push manual (opsional)

Server rumah (`homeserver`) berarsitektur **arm64**, sedangkan mesin pengembangan umumnya amd64 — karena itu image dibangun multi-arch dan langsung di-push:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t mnovel78/portofolio:latest \
  -t mnovel78/portofolio:$(git rev-parse --short HEAD) \
  --push .
```

Cek manifest multi-arch:

```bash
docker buildx imagetools inspect mnovel78/portofolio:latest
```

### Deploy di server

Di `/var/www/html/porto` (server `rootkit@192.168.100.205`):

```bash
docker compose pull
docker compose up -d
```

Folder server tidak menyimpan source maupun `.git` — hanya `docker-compose.yml`. Kalau file itu berubah, salin ulang file tersebut; image tetap diambil dari Docker Hub.

`docker-compose.yml` tidak membangun image dari source; ia menarik `mnovel78/portofolio:latest` (bisa dioverride lewat variabel `IMAGE`, misal `IMAGE=mnovel78/portofolio:8867642`).

Konfigurasi runtime container:

- Publish hanya ke loopback: `127.0.0.1:3000` (reverse proxy di host yang meneruskan trafik publik).
- `read_only: true` + `tmpfs /tmp`.
- `cap_drop: ALL`, `no-new-privileges:true`, user non-root.
- `restart: unless-stopped`, `NODE_ENV=production`.

### Alur singkat

```
push ke main → GitHub Actions: buildx multi-arch + push ke Docker Hub
Docker Hub: mnovel78/portofolio:latest  (manifest amd64 + arm64)
server: docker compose pull && docker compose up -d
```

## Catatan

- Artefak build (`.next/`, `node_modules/`, `*.tsbuildinfo`) tidak lagi di-commit; semuanya dibuat ulang oleh Docker.
- Konten, teks, dan data profil adalah milik pribadi pemilik repo.
