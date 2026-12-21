# droneDiy

Projek drone mini berasaskan ESP32 yang boleh dibina sendiri, dengan sasaran bajet bawah RM100. Repo ni simpan model 3D dan perbandingan empat design yang sedang dipertimbangkan.

## Isi repo

- `public/index.html`: model 3D interaktif (three.js) untuk empat design, dengan butang tukar design, label part, paparan "exploded" dan kipas berpusing.
- `perbandingan.md`: jadual perbandingan kos, solder dan kelebihan setiap design.

## Empat design

| Design | Projek asal | Pautan terus model 3D |
|---|---|---|
| Build modul gaya Flix (ESP32 + GY-91 + motor 8520 + MOSFET) | [okalachev/flix](https://github.com/okalachev/flix) | `public/index.html#modul` |
| LiteWing (PCB jadi frame) | [LiteWing, Circuit Digest](https://circuitdigest.com/litewing) | `public/index.html#lite` |
| Kit ESP-FLY (Seeed, XIAO ESP32-S3) | [ESP-FLY](https://www.cnx-software.com/2026/05/01/esp-fly-diy-kit-tiny-esp32-s3-based-diy-micro-drone-kit/) | `public/index.html#fly` |
| Kit E1 | [E1, ZeusDIY](https://zeusdiy.com/product/e1-esp32-open-source-drone-nano-diy-kit/) | `public/index.html#e1` |

Semua kredit design asal milik pembuat projek masing-masing. Model 3D di sini cuma gambaran untuk perbandingan, bukan fail CAD rasmi.

## Cara buka model 3D

1. Download repo ni (butang **Code**, kemudian **Download ZIP**) atau `git clone`.
2. Buka `public/index.html` dalam browser (Chrome, Edge atau Firefox).
3. Perlu internet, sebab three.js dimuat dari cdnjs.
4. Seret untuk pusing, scroll atau pinch untuk zoom, tekan part untuk lihat nama.

## Nota ketepatan

- Bentuk dan warna LiteWing dan E1 dianggarkan dari gambar, jadi saiz motor, kipas dan susun atur part mungkin tak tepat.
- ESP-FLY ikut ukuran 67 x 67 x 31 mm dari spesifikasi Seeed, tapi bentuk frame dan warnanya dianggarkan.
- Harga dalam `perbandingan.md` ialah anggaran pada Disember 2026 dan belum disemak dengan kedai.

## Deploy ke Cloudflare Workers

Laman ni dihoskan sebagai Worker static assets (`wrangler.jsonc`) di `tpgpelita.my` dan `www.tpgpelita.my`.

1. Tambah `tpgpelita.my` sebagai site di Cloudflare (pelan Free), kemudian tukar nameserver di Exabytes kepada dua nameserver yang Cloudflare beri:
   - `brianna.ns.cloudflare.com`
   - `howard.ns.cloudflare.com`
2. Tunggu status zone jadi **Active** di Cloudflare.
3. Deploy, sama ada:
   - Cloudflare dashboard → Workers & Pages → Create → Import a repository → pilih repo ni (auto deploy setiap push ke `main`), atau
   - dari komputer: `npx wrangler login` lepas tu `npx wrangler deploy`.

Custom domain dalam `wrangler.jsonc` akan cipta rekod DNS dan sijil SSL secara automatik.
