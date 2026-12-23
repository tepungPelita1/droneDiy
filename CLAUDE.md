# CLAUDE.md

Nota untuk Claude (dan untuk aku sendiri) tentang repo ni.

## Apa repo ni

Laman static model 3D drone DIY (`public/index.html`, three.js dari cdnjs). Tiada build step, tiada `package.json`.

## Hosting

- Cloudflare Worker bernama `dronediy` (static assets sahaja, config dalam `wrangler.jsonc`).
- Domain: `drone.tpgpelita.my` sahaja (custom domain Worker, SSL automatik). `tpgpelita.my` dan `www` dikosongkan untuk kegunaan lain.
- Domain didaftar di **Exabytes**. Nameserver dah ditukar ke Cloudflare:
  `brianna.ns.cloudflare.com` dan `howard.ns.cloudflare.com`. DNS diurus di Cloudflare, bukan Exabytes.

## CI/CD (auto deploy)

Guna **Cloudflare Workers Builds**, disambung terus ke repo GitHub `tepungPelita1/droneDiy`.

- **Setiap push ke `main` akan auto deploy** ke `drone.tpgpelita.my`. Branch lain tak deploy.
- Build command: kosong (tiada build).
- Deploy command: `npx wrangler deploy` (baca `wrangler.jsonc`).
- Root directory: `/`.
- Build token: "consultschedule build token" (token yang sama dikongsi dengan Worker `consultschedule`). Kalau token tu dipadam atau tamat, deploy `dronediy` akan gagal juga.
- Tiada GitHub Actions. Jangan tambah workflow deploy lain, nanti deploy dua kali.

Nak semak status atau log build: Cloudflare dashboard → Workers & Pages → `dronediy` → Deployments / Builds.

Kalau perlu deploy manual dari komputer:

```bash
npx wrangler login
npx wrangler deploy
```

## Peraturan bila ubah

- Fail yang di-serve hanya dalam `public/`. Fail lain (README, md) tak naik ke laman.
- Jangan tukar `name` dalam `wrangler.jsonc` (`dronediy`), sebab sambungan Workers Builds dan custom domain terikat pada Worker tu.
- Laman perlu internet untuk three.js (cdnjs).

## Design laman (cutting mat)

- Setiap design duduk atas "cutting mat" warna sendiri. Semua warna datang dari `INKS` (mat, nombor, kertas, highlight) dan `TINT` (warna part) dalam `public/index.html`. Tukar di situ sahaja, CSS ikut sendiri.
- Grid mat ialah 10 mm sebenar. Saiz mat ikut `MAT` (separuh sisi, dalam mm).
- Font: Anybody (tajuk dan nombor besar, lebarnya ikut bentuk skrin) dan B612 (teks lain).
- Saiz skrin: telefon tegak (≤ 700px), telefon melintang (tinggi ≤ 500px), selebihnya desktop. `measure()` kira ruang kosong supaya drone tak tertutup panel.
