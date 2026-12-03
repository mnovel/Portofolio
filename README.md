# Muhammad Novel — Portfolio & Security Knowledge Base

[![Build & Push Docker Image](https://github.com/mnovel/Portofolio/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/mnovel/Portofolio/actions/workflows/docker-publish.yml)
[![Docker Pulls](https://img.shields.io/docker/pulls/mnovel78/portofolio)](https://hub.docker.com/r/mnovel78/portofolio)
[![Image Size](https://img.shields.io/docker/image-size/mnovel78/portofolio/latest)](https://hub.docker.com/r/mnovel78/portofolio/tags)

Website portofolio sekaligus basis pengetahuan keamanan siber milik **Muhammad Novel** — Security Engineer, Penetration Tester & Security Analyst.
Dibangun dengan **Next.js 16 (App Router)**, **Tailwind CSS v4**, dan **MDX**, lalu didistribusikan sebagai image Docker multi-arch.

| | |
| --- | --- |
| 🌐 Live | <https://novelwardah.com> |
| 🐳 Image | `mnovel78/portofolio:latest` (<https://hub.docker.com/r/mnovel78/portofolio>) |
| 📄 Lisensi konten | © Muhammad Novel — lihat [Lisensi & penggunaan](#lisensi--penggunaan) |

## Daftar isi

- [Tentang proyek](#tentang-proyek)
- [Fitur](#fitur)
- [Stack](#stack)
- [Struktur proyek](#struktur-proyek)
- [Menjalankan lokal](#menjalankan-lokal)
- [Menulis konten](#menulis-konten)
- [Docker](#docker)
- [CI/CD](#cicd)
- [Hardening container](#hardening-container)
- [Lisensi & penggunaan](#lisensi--penggunaan)
- [Kontak](#kontak)

## Tentang proyek

Repo ini berisi seluruh kode, konten, dan konfigurasi deploy untuk situs portofolio pribadi: profil profesional, studi kasus, sertifikasi, artikel teknis, CTF writeup, serta kumpulan cheat sheet keamanan.

Situs sepenuhnya **static prerender** (tanpa database, tanpa API key, tanpa server-side secret), sehingga image-nya bisa dijalankan di mana saja dan di-*scale* sesuka hati.

## Fitur

- **Landing page** — ringkasan profil, domain keahlian, studi kasus unggulan, dan kanal kontak.
- **About** — latar pendidikan, pengalaman kerja, dan kepemimpinan organisasi.
- **Projects** — implementasi nyata di infrastruktur IT, SIEM/IDS, dan keamanan aplikasi web.
- **Certifications** — galeri sertifikasi profesional dan pelatihan.
- **Blog, CTF Writeups, Resources** — artikel MDX dari folder `content/` dengan daftar yang bisa difilter.
- **SEO & PWA** — metadata, `sitemap.xml`, `robots.txt`, `llms.txt`, `manifest.webmanifest`, dan ikon.
- **Security headers** — HSTS, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` (lihat `next.config.ts`).

## Stack

| Bagian | Teknologi |
| --- | --- |
| Framework | Next.js 16.4 (App Router, Turbopack, `output: 'standalone'`) |
| UI | React 19, Tailwind CSS v4, lucide-react |
| Konten | MDX (`next-mdx-remote` + `gray-matter`) |
| Bahasa | TypeScript 5 |
| Runtime | Node.js 22 Alpine, container non-root |
| Distribusi | Docker multi-stage → Docker Hub → `docker compose pull` |

## Struktur proyek

```
content/               # artikel: blog/, ctf-writeups/, resources/ (MDX + frontmatter)
public/                # aset statis, ikon, llms.txt, profile.json
src/app/               # route App Router (page.tsx, layout.tsx, sitemap.ts, robots.ts, manifest.ts)
src/components/        # layout/, sections/, ui/, certificates/, resources/
src/data/              # portfolio.ts, projects.ts (data profil & proyek)
src/lib/               # mdx.ts (loader konten), utils.ts
.github/workflows/     # docker-publish.yml (build multi-arch + push ke Docker Hub)
Dockerfile             # multi-stage: deps → builder → runner
docker/docker-compose.yml  # runtime: pull image dari Docker Hub
.dockerignore          # konteks build bersih (tanpa node_modules, .next, .git)
```

## Menjalankan lokal

Butuh **Node.js 22+**.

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

Build Node.js dijalankan **di dalam Docker**, jadi tidak perlu `.next` lokal. Tahap `deps` menjalankan `npm ci`, `builder` menjalankan `npm run build`, dan `runner` hanya membawa `public`, `.next/standalone`, serta `.next/static` di atas `node:22-alpine` dengan user non-root `nextjs`.

### Menjalankan image

```bash
docker run -d --name novel-portfolio --restart unless-stopped \
  -p 127.0.0.1:3000:3000 \
  mnovel78/portofolio:latest
```

Atau dengan compose file di `docker/`:

```bash
docker compose -f docker/docker-compose.yml pull
docker compose -f docker/docker-compose.yml up -d
```

Container hanya listen di `127.0.0.1:3000`; taruh di belakang reverse proxy (Nginx, Caddy, Traefik) bila perlu diakses publik. Detail image (tag, variabel, ukuran) ada di [Docker Hub](https://hub.docker.com/r/mnovel78/portofolio) dan [`DOCKERHUB.md`](DOCKERHUB.md).

### Build sendiri

```bash
# single-arch, hasil langsung tersedia di lokal
docker build -t mnovel78/portofolio:latest .

# multi-arch, langsung push ke registry
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t mnovel78/portofolio:latest \
  -t mnovel78/portofolio:$(git rev-parse --short HEAD) \
  --push .
```

Periksa manifest multi-arch:

```bash
docker buildx imagetools inspect mnovel78/portofolio:latest
```

## CI/CD

[`.github/workflows/docker-publish.yml`](.github/workflows/docker-publish.yml) membangun image `linux/amd64` + `linux/arm64` (QEMU) dan push ke Docker Hub pada setiap push ke `main`, atau manual lewat **Actions → Run workflow**. Tag yang dihasilkan: `latest`, `<git-sha>` singkat, dan `main`. Layer cache dipakai lewat GitHub Actions cache.

Agar workflow berjalan di fork/akun lain, tambahkan repository secret (**Settings → Secrets and variables → Actions**):

| Secret | Isi |
| --- | --- |
| `DOCKERHUB_USERNAME` | username Docker Hub |
| `DOCKERHUB_TOKEN` | Docker Hub personal access token (read/write) |

Alur deploy:

```
push ke main → GitHub Actions (build multi-arch) → Docker Hub
                                                    ↓
                             docker compose pull && docker compose up -d
```

## Hardening container

`docker/docker-compose.yml` sudah memakai konfigurasi minimal-privilege:

| Setting | Nilai | Efek |
| --- | --- | --- |
| `read_only` | `true` | filesystem container read-only |
| `tmpfs` | `/tmp:rw,noexec,nosuid` | satu-satunya area tulis, tanpa eksekusi |
| `cap_drop` | `ALL` | tanpa Linux capability |
| `security_opt` | `no-new-privileges:true` | tidak bisa naik privilege |
| `user` | `nextjs` (UID 1001) | berjalan sebagai non-root |
| `ports` | `127.0.0.1:3000` | hanya bisa diakses dari host |

## Lisensi & penggunaan

- **Kode sumber** boleh dibaca dan dipakai sebagai referensi pembelajaran.
- **Konten** (artikel, tulisan, writeup, sertifikasi, dan aset visual) adalah © Muhammad Novel — mohon jangan dipublikasikan ulang tanpa izin.
- Logo, nama, dan identitas pihak ketiga di dalam repo milik pemegang hak masing-masing.

## Kontak

- Website: <https://novelwardah.com>
- Email: <mnovel78@gmail.com>
- LinkedIn: <https://www.linkedin.com/in/muhammad-novel>
