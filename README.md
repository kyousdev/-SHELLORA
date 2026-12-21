# SHELLORA — website + panel admin

## Isi dan fitur
- Website responsif (HTML, CSS, JavaScript).
- Produk tunggal: Pupuk Cair SHELLORA 100 ml, Rp15.000/botol.
- Penukaran cangkang menjadi uang: Rp6.000/kg.
- Login username/password dan opsi Google OAuth.
- Riwayat transaksi pelanggan.
- **Panel Admin** untuk melihat semua pembelian/penukaran, ringkasan jumlah transaksi, dan memperbarui status.
- Chatbot pertanian melalui Vercel Function.
- Google Sheets sebagai penyimpanan data.

## 1. Buat Google Sheets + backend
1. Buat Google Spreadsheet baru. Salin ID di URL antara `/d/` dan `/edit`.
2. Buka Extensions → Apps Script.
3. Tempel seluruh isi `google-apps-script/Code.gs` ke `Code.gs`.
4. Ganti `SPREADSHEET_ID` dengan ID spreadsheet.
5. Klik Save.
6. Buat admin awal: pada fungsi `createOrPromoteAdmin`, ubah `ADMIN_PASSWORD` menjadi password kuat minimal 12 karakter. Username admin default `shellora_admin`.
7. Pilih fungsi `createOrPromoteAdmin` dari dropdown editor Apps Script, lalu klik Run dan berikan izin. Fungsi ini membuat/memperbarui akun admin di sheet Users. Jangan membagikan password admin.
8. Deploy → New deployment → Web app. Execute as: Me. Who has access: Anyone (agar website dapat memanggil API). Deploy, berikan izin, lalu salin URL berakhiran `/exec`.
9. Setiap kali mengubah backend, pilih Deploy → Manage deployments → Edit → New version → Deploy.

Sheets `Users`, `Orders`, dan `Exchanges` dibuat otomatis saat pertama kali dipakai.

## 2. Isi config.js
Ubah `config.js` menjadi seperti ini:

```js
window.SHELLORA_CONFIG = {
  API_URL: "https://script.google.com/macros/s/ID_DEPLOYMENT/exec",
  GOOGLE_CLIENT_ID: ""
};
```

Jika belum mengaktifkan Google OAuth, biarkan `GOOGLE_CLIENT_ID` kosong. Login username/password tetap berfungsi.

## 3. Deploy ke Vercel + chatbot
1. Upload folder proyek ke repository GitHub.
2. Di Vercel pilih Add New → Project → import repository.
3. Framework preset: Other. Build command dan output directory boleh kosong.
4. Project Settings → Environment Variables, tambahkan:
   - `OPENAI_API_KEY` = API key rahasia OpenAI.
   - `OPENAI_MODEL` = opsional, misalnya `gpt-4o-mini`.
5. Deploy / Redeploy.

Jangan pernah menaruh `OPENAI_API_KEY` di `config.js`, HTML, atau JavaScript frontend.

## 4. Opsional: Google Login
1. Buat OAuth Client ID tipe Web application di Google Cloud Console.
2. Tambahkan domain Vercel ke Authorized JavaScript origins.
3. Isi Client ID yang sama di `config.js` dan konstanta `GOOGLE_CLIENT_ID` pada `Code.gs`.
4. Simpan dan deploy ulang Apps Script sebagai New version.

## 5. Cara menggunakan panel admin
1. Buka website dan login memakai akun `shellora_admin` yang dibuat melalui `createOrPromoteAdmin`.
2. Menu **Admin** hanya muncul untuk akun dengan role admin.
3. Tab **Pembelian** menampilkan ID pesanan, pelanggan, jumlah, total, metode pembayaran, status, dan pilihan perubahan status.
4. Tab **Penukaran** menampilkan pemohon, berat kerang, estimasi uang, metode/akun pencairan, status, dan pilihan perubahan status.
5. Status yang diubah admin tersimpan langsung di Google Sheets.

Keamanan: pemeriksaan role admin dilakukan di server Apps Script, bukan hanya menyembunyikan menu. Jangan memberikan akses editor spreadsheet atau kredensial admin kepada pembeli.

## Catatan transaksi dan pembayaran
Website mencatat pesanan dan pengajuan penukaran. Ini **belum** terhubung ke payment gateway, QRIS dinamis, atau verifikasi pembayaran otomatis. Admin tetap perlu menghubungi pelanggan, memverifikasi pembayaran, memeriksa berat cangkang, lalu mengubah status di panel admin.

Ongkir backend default Rp12.000 dan gratis untuk subtotal minimal Rp150.000; ubah nilai `ship` di fungsi `order_` pada Code.gs bila kebijakan berbeda.

## Pemeriksaan setelah deploy
- Daftarkan akun pelanggan dan buat satu pesanan uji.
- Buat pengajuan penukaran uji minimal 1 kg.
- Login admin dan pastikan kedua transaksi muncul.
- Ubah status transaksi dan pastikan kolom status di sheet ikut berubah.
- Uji chatbot setelah `OPENAI_API_KEY` terpasang.
