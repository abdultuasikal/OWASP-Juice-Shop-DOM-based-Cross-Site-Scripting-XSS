# OWASP-Juice-Shop-DOM-based-Cross-Site-Scripting-XSS

Dokumentasi pengujian kerentanan **DOM-based Cross-Site Scripting (DOM XSS)** pada aplikasi **OWASP Juice Shop** (`http://192.168.1.20:3000`) menggunakan peramban **Firefox** dan **Burp Suite Professional**.

DOM-based XSS adalah kerentanan di sisi klien (*client-side*) yang terjadi ketika aplikasi web memproses data tidak tepercaya di dalam *Document Object Model* (DOM) peramban tanpa validasi atau sanitasi yang memadai. Berbeda dengan *Reflected* atau *Stored XSS* yang dirender oleh server, DOM XSS memanfaatkan kode JavaScript sisi klien (*Single Page Application*) yang secara dinamis menulis data dari sumber seperti parameter URL atau fragmen *hash* (`#/search?q=`) ke dalam DOM, sehingga memicu eksekusi JavaScript arbitrer dalam konteks sesi korban.

---

## Ringkasan Temuan

| Parameter | Detail Temuan |
| :--- | :--- |
| **Jenis Kerentanan** | *DOM-based Cross-Site Scripting* (DOM XSS) |
| **Klasifikasi Standar** | [CWE-79](https://cwe.mitre.org/data/definitions/79.html) (*Improper Neutralization of Input During Web Page Generation*) / [OWASP Top 10 A03:2021](https://owasp.org/Top10/A03_2021-Injection/) |
| **Tingkat Keparahan** | **Medium** |
| **Aplikasi Target** | OWASP Juice Shop (`http://192.168.1.20:3000`) |
| **Rute & Parameter** | Rute sisi klien `/#/search?q=` (parameter query `q`) |
| **Payload Bukti Konsep (PoC)** | `<iframe src="javascript:alert(`xss`)">` *(bungkus dengan backtick agar tampil utuh di Markdown)* |
| **Perilaku yang Diamati** | Pengiriman *payload* melalui parameter `q` pada rute pencarian sisi klien diproses langsung di dalam DOM peramban dan memicu eksekusi JavaScript berupa kotak dialog *pop-up* `alert` bertuliskan `xss`. |

---

## Penilaian Tingkat Keparahan (*Severity Rating*)

| Tingkat | Definisi Kriteria |
| :--- | :--- |
| **Critical** | Kerentanan yang memungkinkan pengambilalihan sistem secara penuh atau dampak luas tanpa interaksi pengguna yang kompleks, seperti *Remote Code Execution* (RCE) langsung pada server atau akses data sensitif skala besar. |
| **High** | Kerentanan yang berdampak besar terhadap kerahasiaan, integritas, atau ketersediaan akun/data secara luas, seperti *authentication bypass* kritis atau XSS berdampak tinggi yang langsung menargetkan sesi administrator. |
| **Medium** *(Temuan Ini)* | Kerentanan dengan dampak moderat atau memerlukan interaksi pengguna tertentu (seperti mengarahkan korban membuka tautan berisi *payload* XSS) dengan dampak yang bergantung pada konteks sesi dan kontrol keamanan peramban. |
| **Low** | Kerentanan dengan dampak minimal, bersifat informasional, atau kelemahan minor yang sulit dimanfaatkan secara mandiri tanpa kerentanan pendukung lain. |

> **Kesimpulan Tingkat Keparahan:** Bug DOM-based Cross-Site Scripting (DOM XSS) pada rute `/#/search?q=` diklasifikasikan sebagai **Medium** karena eksekusi kode JavaScript terjadi di sisi klien dan memerlukan rekayasa sosial agar korban membuka tautan yang telah dimodifikasi.

---

## Catatan Teknis & Metodologi Pengujian

* **Perilaku Rute Sisi Klien (SPA):** Fragmen *hash* (`/#/search?q=...`) ditangani sepenuhnya oleh JavaScript sisi klien di peramban Firefox dan merender *payload* secara langsung ke dalam DOM. Sebaliknya, permintaan HTTP langsung ke jalur dasar `/` melalui **Burp Repeater** hanya mengembalikan kerangka dokumen HTML dasar *Single Page Application* (SPA) beserta *header* respons `Access-Control-Allow-Origin: *` dan `X-Recruiting: /#/jobs`.
* **Pengamatan Lalu Lintas HTTP (Burp Logger):** Modul *Logger* merekam seluruh permintaan dan respons `HTTP 200 OK` terhadap *host* `192.168.1.20:3000` selama pengujian berlangsung dari *Repeater* maupun *Intruder*.
* **Fuzzing Payload (Burp Intruder):** Pengujian otomatis menggunakan *Intruder* (*Simple list* berisi `13` variasi *payload* XSS) dilakukan untuk mengevaluasi berbagai vektor tag HTML, atribut *event handler*, serta skema URI `javascript:`.

---

## Dampak (*Impact*)

* **Eksekusi JavaScript Arbitrer dalam Konteks Peramban:** Penyerang dapat menyusun tautan berbahaya pada parameter `q` (`/#/search?q=<payload>`) dan mengirimkannya kepada korban untuk mengeksekusi skrip arbitrer di dalam sesi peramban korban.
* **Risiko Paparan Sesi & Penyimpanan Lokal:** Skrip berbahaya yang berjalan di dalam asal (*origin*) aplikasi berpotensi membaca data sisi klien yang tidak terproteksi (seperti `localStorage`, `sessionStorage`, atau token autentikasi yang dapat diakses oleh JavaScript) maupun melakukan aksi tidak sah atas nama pengguna.
* **Phishing & Manipulasi Antarmuka (DOM Defacement):** Penyerang dapat memodifikasi elemen halaman secara dinamis atau menyuntikkan formulir login palsu di dalam halaman resmi untuk mencuri kredensial korban.



## Log Bukti Visual

*(Sesuaikan path folder jika tangkapan layar disimpan di dalam subdirektori seperti `screenshots/`)*

* [`Screenshot_2026-12-04_08_48_39_2.png`](Screenshot_2026-12-04_08_48_39_2.png) — Tampilan pencarian awal pada OWASP Juice Shop (`http://192.168.1.20:3000/#/search?q=xss`) di peramban Firefox.
* [`Screenshot_2026-12-04_08_48_46_2.png`](Screenshot_2026-12-04_08_48_46_2.png) — Tab *Logger* pada Burp Suite Professional yang mencatat permintaan dan respons `HTTP 200` terhadap `192.168.1.20` beserta *header* `Access-Control-Allow-Origin` dan `X-Recruiting`.
* [`Screenshot_2026-12-04_08_48_55_2.png`](Screenshot_2026-12-04_08_48_55_2.png) — Tab *Repeater* pada Burp Suite Professional yang menampilkan permintaan dan respons `HTTP 200` dengan dokumen HTML dasar OWASP Juice Shop.
* [`Screenshot_2026-12-04_08_49_02_2.png`](Screenshot_2026-12-04_08_49_02_2.png) — Konfigurasi posisi *payload* pada tab *Intruder* Burp Suite Professional dengan target `http://192.168.1.20:3000`.
* [`Screenshot_2026-12-04_08_49_21_2.png`](Screenshot_2026-12-04_08_49_21_2.png) — Tab *Payloads* pada *Intruder* Burp Suite Professional yang dikonfigurasi dengan daftar `13` *payload* XSS.
* [`Screenshot_2026-12-04_08_49_27_2.png`](Screenshot_2026-12-04_08_49_27_2.png) — Hasil eksekusi serangan *Intruder* yang menampilkan seluruh *payload* mendapatkan respons `HTTP 200`.
* [`Screenshot_2026-12-04_08_49_35_2.png`](Screenshot_2026-12-04_08_49_35_2.png) — Dialog *Show response in browser* pada hasil *Intruder* untuk pengujian *payload* XSS (`<iframe src="javascript:alert(`xss`)">`).
* [`Screenshot_2026-12-04_08_49_48_2.png`](Screenshot_2026-12-04_08_49_48_2.png) — Tampilan peramban Firefox yang merender *payload* XSS pada `http://192.168.1.20:3000/#/search?q=` dan memicu kemunculan dialog *pop-up* `alert` bertuliskan `xss`.

---

## Referensi

* **Status CVE:** Tidak Berlaku (*OWASP Juice Shop merupakan aplikasi simulasi pelatihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke standar klasifikasi kelemahan perangkat lunak CWE/OWASP*).
* [CWE-79: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')](https://cwe.mitre.org/data/definitions/79.html)
* [OWASP DOM Based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
* [OWASP Web Security Testing Guide — Testing for DOM-based Cross Site Scripting](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/11-Client-side_Testing/01-Testing_for_DOM-based_Cross_Site_Scripting)
* [OWASP Top 10:2021 — A03:2021 Injection](https://owasp.org/Top10/A03_2021-Injection/)
* [Dokumentasi Resmi OWASP Juice Shop](https://pwning.owasp-juice.shop/)
