# Perbandingan design drone mini ESP32 (bawah RM100)

**Cadangan:** build guna modul (gaya Flix), sebab semua part saiz besar tanpa solder SMD dan boleh muat bawah RM100. Kalau sanggup lebih bajet, kit ESP-FLY paling kurang risiko hardware.

Harga USD ditukar pada anggaran RM4.2 se-USD. Harga Shopee dan Lazada belum disemak, jadi angka RM untuk build modul ialah anggaran.

| Design | Anggaran kos | Solder yang perlu | Kenapa mudah | Kenapa susah |
|---|---|---|---|---|
| [Build modul gaya Flix](https://github.com/okalachev/flix) | RM60 hingga RM90 (anggaran) | Through-hole sahaja: wayar modul, MOSFET, motor | Part besar dari Shopee, firmware Arduino ringkas, kawal guna phone atau gamepad | Wayar paling banyak, berat mesti dijaga, frame perlu 3D print atau buat sendiri |
| [LiteWing](https://circuitdigest.com/litewing) (PCB jadi frame) | Part sekitar USD12 (RM50), tapi perlu solder SMD atau bayar kilang pasang PCB | SMD halus kalau pasang sendiri | Tiada wayar berselirat, PCB tu sendiri frame | Solder SMD susah untuk pemula; versi siap USD49 (RM205) habis stok di Elecrow |
| [Kit ESP-FLY](https://www.cnx-software.com/2026/05/01/esp-fly-diy-kit-tiny-esp32-s3-based-diy-micro-drone-kit/) (Seeed) | USD59.99 (RM250) campur pos | Sikit: pin XIAO dan wayar motor | Board IMU dan driver motor dah siap pasang, frame dan bateri ada dalam kit | Lebih dua kali bajet RM100 |
| [Kit E1](https://zeusdiy.com/product/e1-esp32-open-source-drone-nano-diy-kit/) | USD25.80 (RM110) dengan bateri dan charger | SMD, kit bagi part spare | Murah, lengkap, ada part ganti | Kena solder SMD sendiri |

LiteWing dan ESP-FLY guna firmware ESP-Drone dan app phone Espressif. Flix guna firmware Arduino sendiri dan berhubung melalui MAVLink, jadi boleh kawal guna app QGroundControl atau gamepad USB.

Pembuat Flix sendiri tulis projek tu tak mudah dipasang, dan pembuat projek lain dapati prototaip guna dev board yang terlalu berat tak boleh terbang. Jadi berat dan pilihan part (motor 3.7V, MOSFET yang betul, bateri sekurang-kurangnya 25C) penting.
