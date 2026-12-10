# Siapa Wapres Pilihanmu? — Layar Hasil Polling

Halaman 1920×1080 yang membaca data dari Google Sheet dan memperbaruinya otomatis tiap 20 detik.

```
polling-wapres/
├── index.html            ← halaman utama (semua kode ada di sini)
├── foto/
│   ├── amran.png
│   └── sugiono.png
└── template-sheet.xlsx   ← impor ke Google Sheets
```

## 1. Siapkan Google Sheet

1. Buka Google Drive → **New → File upload** → pilih `template-sheet.xlsx`, lalu buka dengan Google Sheets
   (atau *File → Save as Google Sheets*).
2. Klik **Share** → *General access* → **Anyone with the link** → **Viewer**.
3. Salin ID Sheet dari link-nya:
   `https://docs.google.com/spreadsheets/d/`**`1AbC...xyz`**`/edit`

**Tab `Kandidat`**

| kolom | isi |
|---|---|
| nama  | nama kandidat |
| suara | jumlah suara **atau** persen — halaman menghitung persennya sendiri (total selalu 100%) |
| foto  | nama file di folder `foto/`, atau URL gambar lengkap |
| warna | warna bar (hex). Kosongkan = otomatis |

Urutan baris = urutan tampil. Tambah baris = tambah kandidat.

**Tab `Info`** (opsional)

| kunci | nilai |
|---|---|
| keterangan | teks di kiri bawah. **Kosongkan** = otomatis "Data per [tanggal] pukul [jam] WIB" sesuai waktu update |
| label / judul1 / judul2 | ganti teks judul bila perlu |

> Jangan ganti nama tab atau nama kolom baris pertama. Kolom `suara` isi angka saja.

## 2. Masukkan ID Sheet

Buka `index.html`, cari bagian **PENGATURAN**, isi:

```js
SHEET_ID: "1AbC...xyz",
```

Atau tanpa edit file: tambahkan di link → `https://situsmu.vercel.app/?sheet=1AbC...xyz`

## 3. Online-kan

**Opsi A — GitHub Pages**
1. Buat repo baru di GitHub (Public), upload semua isi folder ini.
2. *Settings → Pages* → Source: **Deploy from a branch** → branch `main`, folder `/ (root)` → Save.
3. Tunggu ±1 menit, situs ada di `https://USERNAME.github.io/NAMA-REPO/`.

**Opsi B — Vercel**
1. Upload folder ke repo GitHub (seperti di atas).
2. Di vercel.com → **Add New → Project** → pilih repo → Framework: **Other** → **Deploy**.
   (Atau tanpa GitHub: `npx vercel` dari dalam folder ini.)

Setiap upload/commit baru ke GitHub otomatis ter-deploy ulang. Untuk sekadar ganti angka **tidak perlu deploy** — cukup edit Sheet.

## 4. Cara operator mengambil PNG (untuk TikTok)

1. Buka link situs di Chrome/Edge (laptop).
2. Klik tombol **⬇ Download PNG** di pojok kanan bawah.
3. Halaman otomatis menarik angka terbaru dari Sheet, menunggu animasi selesai,
   lalu menyimpan `polling-wapres-YYYYMMDD-HHMM.png` (1920×1080) ke folder Downloads.

Tombol tidak ikut masuk ke gambar. Kalau `keterangan` di tab Info dikosongkan,
jam di PNG otomatis sesuai saat tombol diklik.

> Tombol PNG hanya berfungsi dari situs yang sudah online (GitHub Pages/Vercel),
> bukan dari file `index.html` yang dibuka langsung dari folder komputer.

Kalau mau dipasang langsung sebagai layar di OBS / TikTok Live Studio:
*Sources → + → Browser* → URL situs + `?clean` (tombol disembunyikan), **Width 1920, Height 1080**.

## Opsi tambahan lewat URL

| parameter | fungsi |
|---|---|
| `?sheet=ID` | pakai Sheet tertentu |
| `&clean` | sembunyikan tombol Download PNG (untuk OBS) |
| `&status` | tampilkan jam update terakhir & pesan error di pojok kanan bawah (untuk cek, jangan dipakai saat siaran) |

## Catatan

- Perubahan di Sheet biasanya muncul dalam 20–60 detik. Interval bisa diubah di `REFRESH_DETIK`.
- Kalau Sheet gagal dibaca (internet putus, akses dicabut), layar **tetap menampilkan data terakhir** — tidak muncul pesan error di layar siaran.
- Kalau `SHEET_ID` kosong, halaman menampilkan data contoh 70% / 30%.
- Foto: rasio ideal 5:6 (mis. 500×600 px). Foto saat ini kecil (±180 px), cukup untuk layar ini; ganti dengan versi lebih besar untuk hasil lebih tajam.
