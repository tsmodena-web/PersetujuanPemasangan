# Form Persetujuan Pemasangan pada Kondisi Berisiko

Form web statis MODENA Technical Support. `index.html` dibangun dari config JSON dan disajikan GitHub Pages.

## Peta repo
| Path | Isi |
| --- | --- |
| `config/form.json` | Judul, teks panduan, teks persetujuan konsumen |
| `config/products.json` | Produk + prioritas area |
| `config/areas.json` | Area risiko: indikasi, cek, larangan, mitigasi, edukasi |
| `config/decisions.json` | Pilihan keputusan akhir |
| `config/reference.json` | Alat, peran penanda tangan, glosarium, jenis bangunan |
| `src/index.template.html` | Kode aplikasi |
| `tools/core.mjs` | Validasi + render (dipakai build dan Checklist Config Manager) |
| `tools/build.mjs`, `tools/lib.mjs` | Build `index.html` |
| `tools/mcp-server.mjs` | MCP server `persetujuan-config` (lihat bawah) |
| `index.html` | HASIL build. Jangan diedit manual |

## Cara kerja
- Ubah `config/`, lalu `npm run build` (tidak butuh `npm install`).
- MCP: `npm install` sekali. `.mcp.json` di root mendaftarkan server `persetujuan-config`. Panggil tool `overview` dulu. `publish_git` langsung push ke `main`, jadi pakai hanya kalau memang mau live.
- Id indikasi (`l1`, `a3`, ...) dipakai di draft: teks boleh diubah, id jangan.

## Aturan
- Push ke `main` = langsung live di GitHub Pages. Kerja di branch dari `main` terbaru, buka PR ke `main`. Jangan buat branch dari branch PR lain.
- Repo publik: jangan commit data konsumen, nomor HP, password, atau key.
