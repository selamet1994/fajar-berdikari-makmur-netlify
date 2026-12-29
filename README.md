# Website PT Fajar Berdikari Makmur — versi admin Netlify

Versi lokal untuk direview. **Belum dideploy.** Website live GitHub Pages yang
sudah dikirim ke pemilik PT tidak diubah oleh folder ini.

## Isi folder

- `index.html` — website industrial yang sama, membaca teks/galeri/kontak dari `content.json`
- `content.json` — konten yang bisa diedit admin (hero, tentang, 4 layanan, galeri foto, kontak, alamat)
- `images/` — logo, foto hero, gambar teknis pagar, 5 foto contoh pekerjaan
- `images/uploads/` — tempat foto baru hasil upload admin tersimpan di repo
- `admin/index.html` + `admin/config.yml` — halaman admin Decap CMS
- `netlify.toml` — pengaturan publish Netlify

Footer hak cipta tidak ikut diedit admin, tetap:
© 2026 Selamet Efendi. Seluruh hak cipta web dilindungi oleh Selamet Efendi.

## Cara deploy ke Netlify (setelah disetujui)

1. Push isi folder ini ke repo GitHub (branch `main`), misalnya repo baru
   `fajar-berdikari-makmur-netlify` atau repo yang sama dengan website live.
   **Perhatian:** bila memakai repo yang sama dengan GitHub Pages, struktur
   root repo berubah. Lebih aman repo terpisah dulu untuk uji.
2. Di netlify.com: **Add new site → Import an existing project → GitHub**,
   pilih repo itu. Build command dikosongkan, publish directory `.`
   (sudah diatur di `netlify.toml`).
3. Di dashboard site Netlify: **Site configuration → Identity → Enable Identity**.
4. Masih di Identity: **Registration → Invite only** (supaya orang luar tidak bisa daftar).
5. **Identity → Services → Git Gateway → Enable Git Gateway.**
   Ini yang membuat hasil edit admin tersimpan ke repo GitHub.
6. **Identity → Invite users**: undang email pemilik PT (dan email Selamet Efendi).
   Pemilik membuat kata sandinya sendiri lewat email undangan.
7. Pemilik membuka `https://<nama-site>.netlify.app/admin/`, login, edit teks
   atau upload foto, klik **Publish**. Perubahan tersimpan ke GitHub dan
   Netlify menerbitkan ulang website otomatis (biasanya 1–2 menit).

## Batas yang masih perlu akun pemilik

- Login admin belum bisa dipakai sebelum ada akun Netlify dan Identity +
  Git Gateway diaktifkan di dashboard Netlify. Tidak ada kredensial di folder ini.
- Undangan admin dikirim ke email pemilik; kata sandi dibuat sendiri oleh pemilik.
- Domain sendiri (mis. nama perusahaan) bisa dipasang di Netlify sesudahnya;
  pembelian domain adalah keputusan dan biaya pemilik PT.

## Uji lokal

Jalankan server statis dari folder ini, misalnya `python3 -m http.server`,
lalu buka halaman utama dan `/admin/`. Di lokal, halaman admin terbuka tetapi
login/simpan baru berfungsi setelah deploy Netlify + Identity aktif.
