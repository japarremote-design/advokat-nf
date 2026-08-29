# Website Kantor Hukum Nurul Fariati, SH. and Partners

Isi folder ini:

| Berkas | Fungsi |
|---|---|
| `index.html` | Seluruh situs (HTML + CSS + JS + foto sudah menyatu di dalamnya) |
| `og.jpg` | Gambar pratinjau saat link dibagikan di WhatsApp/Facebook (1200×630) |
| `favicon.png`, `apple-touch-icon.png` | Ikon di tab browser dan layar utama HP |
| `robots.txt`, `sitemap.xml` | Supaya Google mudah mengindeks situs |

## 1. Domain

Berkas ini sudah disetel untuk `https://nfpartners.vercel.app`. Kalau nanti pindah ke
domain sendiri (mis. `https://nfpartners.co.id`), cari `https://nfpartners.vercel.app`
di `index.html`, `robots.txt`, dan `sitemap.xml`, lalu ganti semuanya.

Ini wajib: WhatsApp dan Facebook tidak bisa membaca alamat gambar yang relatif —
alamat `og:image` harus lengkap `https://...`.

## 2. Unggah

**Cara termudah — Vercel:**

1. Buka [vercel.com](https://vercel.com), masuk pakai akun Google.
2. Klik **Add New → Project → Deploy without Git** (atau seret folder ini ke halaman
   [vercel.com/new](https://vercel.com/new)).
3. Selesai. Situs langsung hidup di alamat `namaproyek.vercel.app`.
4. Untuk memasang domain sendiri: **Settings → Domains → Add**.

Alternatif yang sama gratisnya: [Netlify Drop](https://app.netlify.com/drop) —
cukup seret folder ini ke halaman itu.

## 3. Uji pratinjau WhatsApp

Setelah situs hidup, tempel alamatnya di
[Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) lalu klik
**Scrape Again**. Kalau gambar sudah muncul di sana, di WhatsApp juga akan muncul.

Catatan: WhatsApp menyimpan pratinjau lama selama beberapa jam. Kalau setelah
perubahan pratinjaunya belum berubah, tunggu sebentar atau uji dengan menambahkan
`?v=2` di belakang alamat.

## 4. Yang masih perlu disunting

- Nama **Partner** dan **Associate** di bagian "Advokat & Rekan" (masih contoh).
- Gelar lengkap Ibu Nurul Fariati bila ingin ditambah (mis. S.H., M.H.).
- Jam operasional kantor, bila berbeda.
- Kutipan di bawah foto ruang sidang.

Semua teks ada langsung di dalam `index.html` — cari kalimatnya, ganti, simpan.
