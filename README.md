# ⚡ PaymentG — ShopeePay QRIS Payment Gateway (Showcase)

> 🔒 **Private Source Code — Public Showcase Only**  
> Source code untuk proyek ini disimpan di **private repository**. Repo publik ini hanya berisi ringkasan arsitektur dan fitur sebagai portofolio sehingga kode inti tidak dapat dilihat atau di-clone secara publik.

![Status](https://img.shields.io/badge/Repository-Private%20Source%20Code-red?style=flat)
![Go](https://img.shields.io/badge/Go-1.25-00ADD8?style=flat&logo=go)
![Framework](https://img.shields.io/badge/Framework-Gin-00ADD8?style=flat&logo=go)
![Database](https://img.shields.io/badge/Database-SQLite%20(Pure%20Go)-003B57?style=flat&logo=sqlite)

**PaymentG** adalah *self-hosted payment gateway* mandiri berkinerja tinggi (**Go + Gin + Pure-Go SQLite**). Sistem ini mengonversi QRIS statis merchant menjadi QRIS dinamis ber-nominal unik secara real-time, mendeteksi mutasi masuk secara otomatis, dan mengirim notifikasi Webhook instan ke toko online.

---

## 🌟 Fitur Utama

- **Zero-Dependency Single Binary**: Dikompilasi dengan Go murni tanpa CGO (`modernc.org/sqlite`), footprint RAM ringan (< 30 MB), startup instan.
- **Dynamic QRIS Injection**: TLV EMVCo parser bawaan yang menyuntikkan nominal tagihan ke QRIS statis serta merender gambar QR secara dinamis.
- **Unique Code Matcher**: Alokasi 3-digit kode unik otomatis untuk pencocokan transaksi akurat tanpa bentrok.
- **Isolated Sandbox Environment (`/sandbox`)**: Pengujian pembayaran dengan database fisik terpisah dan simulator bayar 1-klik tanpa menyentuh data produksi.
- **Live Dashboard (`/dashboard`) & Token Sync**: Pemantauan transaksi real-time dilengkapi ekstensi sinkronisasi token & alert Telegram.
- **Direct JSON Webhook**: Notifikasi pembayaran otomatis dikirim ke webhook merchant.

---

## 🛠️ Tech Stack

| Komponen | Teknologi |
| :--- | :--- |
| **Language** | Go 1.25 |
| **Web Framework** | Gin (`github.com/gin-gonic/gin`) |
| **Database** | SQLite (`modernc.org/sqlite`) |
| **QR Generator** | `go-qrcode` + TLV EMVCo Injection |
| **Dashboard UI** | Web UI (`/dashboard` & `/sandbox`) |

---

## 📌 Status Akses Source Code

- Repository ini **hanya berisi dokumentasi showcase**.
- Source code lengkap disimpan di private repository dan tidak tersedia untuk `git clone`.
