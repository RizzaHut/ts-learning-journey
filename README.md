# TypeScript Learning Journey

[Bahasa Indonesia](#bahasa-indonesia) | [English](#english)

---

## Bahasa Indonesia

### Tentang

Catatan dan laporan pembelajaran **TypeScript** saya. Repositori ini adalah **induk** setara dengan [`js-learning-journey`](https://github.com/RizzaHut/js-learning-journey), sekaligus **pusat** bagi semua repositori turunannya: HTTP Client, mini project, HTTP Server, dan File Server.

### Peta Repositori

| Tahap | Repositori | Fokus | Status |
|:---:|---|---|:---:|
| 1 | [`js-learning-journey`](https://github.com/RizzaHut/js-learning-journey) | JavaScript | Selesai |
| 2 | [`ts-learning-journey`](https://github.com/RizzaHut/ts-learning-journey) (repositori ini) | TypeScript | Selesai |
| 3 | [`ts-http-client-learning-journey`](https://github.com/RizzaHut/ts-http-client-learning-journey) | HTTP Client dengan TypeScript | Selesai |
| 3.1 | Mini Project Web Scraper (TypeScript) | Proyek | Sedang dikerjakan |
| 4 | HTTP Server (TypeScript) | Server | Segera hadir |
| 4.1 | Mini Project Blog Aggregator (TypeScript) | Proyek | Segera hadir |
| 5 | File Server dan CDN: S3 dan CloudFront (TypeScript) | Infrastruktur | Segera hadir |

```mermaid
flowchart LR
    JS["JavaScript"] --> TS["TypeScript (repositori ini)"]
    TS --> HC["3. HTTP Client"]
    HC --> P1["3.1 Web Scraper"]
    TS --> HS["4. HTTP Server"]
    HS --> P2["4.1 Blog Aggregator"]
    TS --> FS["5. File Server dan CDN"]
```

### Roadmap TypeScript

- [x] [arrays](./arrays)
- [x] [tuples](./tuples)
- [x] [objects](./objects)
- [x] [interface](./interface)
- [x] [enums](./enums)
- [x] [unions](./unions)
- [x] [intersection](./intersection)
- [x] [type-narrowing](./type-narrowing)
- [x] [functions](./functions)
- [x] [classes](./classes)
- [x] [generics](./generics)
- [x] [utility-types](./utility-types)
- [x] [conditional-types](./conditional-types)

### Laporan Pembelajaran

| Topik | Pelajaran | Ringkasan |
|---|:---:|---|
| [arrays](./arrays) | 4 | Array dengan tipe |
| [tuples](./tuples) | 5 | Tuple: array dengan panjang dan tipe tetap |
| [objects](./objects) | 14 | Tipe untuk object |
| [interface](./interface) | 4 | Mendefinisikan bentuk object dengan interface |
| [enums](./enums) | 4 | Kumpulan konstanta bernama |
| [unions](./unions) | 5 | Tipe gabungan (union) |
| [intersection](./intersection) | 5 | Tipe irisan (intersection) |
| [type-narrowing](./type-narrowing) | 9 | Mempersempit tipe di dalam kode |
| [functions](./functions) | 4 | Fungsi dengan tipe |
| [classes](./classes) | 7 | Class dengan tipe |
| [generics](./generics) | 6 | Tipe yang bisa dipakai ulang (generics) |
| [utility-types](./utility-types) | 6 | Utility type bawaan TypeScript |
| [conditional-types](./conditional-types) | 5 | Tipe kondisional |

### Struktur Folder

```text
<topik>/
└── L<n>/      # level pelajaran dan soal
```

---

## English

### About

My **TypeScript** learning notes and reports. This repository is a **parent** equal in rank to [`js-learning-journey`](https://github.com/RizzaHut/js-learning-journey), and also the **hub** for all of its child repositories: HTTP Client, mini projects, HTTP Server, and File Server.

### Repository Map

| Stage | Repository | Focus | Status |
|:---:|---|---|:---:|
| 1 | [`js-learning-journey`](https://github.com/RizzaHut/js-learning-journey) | JavaScript | Done |
| 2 | [`ts-learning-journey`](https://github.com/RizzaHut/ts-learning-journey) (this repository) | TypeScript | Done |
| 3 | [`ts-http-client-learning-journey`](https://github.com/RizzaHut/ts-http-client-learning-journey) | HTTP Client with TypeScript | Done |
| 3.1 | Web Scraper Mini Project (TypeScript) | Project | In progress |
| 4 | HTTP Server (TypeScript) | Server | Coming soon |
| 4.1 | Blog Aggregator Mini Project (TypeScript) | Project | Coming soon |
| 5 | File Server and CDN: S3 and CloudFront (TypeScript) | Infrastructure | Coming soon |

### TypeScript Roadmap

- [x] [arrays](./arrays)
- [x] [tuples](./tuples)
- [x] [objects](./objects)
- [x] [interface](./interface)
- [x] [enums](./enums)
- [x] [unions](./unions)
- [x] [intersection](./intersection)
- [x] [type-narrowing](./type-narrowing)
- [x] [functions](./functions)
- [x] [classes](./classes)
- [x] [generics](./generics)
- [x] [utility-types](./utility-types)
- [x] [conditional-types](./conditional-types)

### Learning Report

| Topic | Lessons | Summary |
|---|:---:|---|
| [arrays](./arrays) | 4 | Typed arrays |
| [tuples](./tuples) | 5 | Tuples: arrays with fixed length and types |
| [objects](./objects) | 14 | Types for objects |
| [interface](./interface) | 4 | Defining object shapes with interfaces |
| [enums](./enums) | 4 | Named sets of constants |
| [unions](./unions) | 5 | Union types |
| [intersection](./intersection) | 5 | Intersection types |
| [type-narrowing](./type-narrowing) | 9 | Narrowing types inside code |
| [functions](./functions) | 4 | Typed functions |
| [classes](./classes) | 7 | Typed classes |
| [generics](./generics) | 6 | Reusable types (generics) |
| [utility-types](./utility-types) | 6 | Built-in TypeScript utility types |
| [conditional-types](./conditional-types) | 5 | Conditional types |

### Folder Structure

```text
<topic>/
└── L<n>/      # lesson and exercise level
```
