# UNO EXTREME: JOKER PROTOCOL

Game kartu UNO santai untuk 1 pemain (lawan 2 bot), 2 pemain di satu perangkat (Pass & Play), atau **1v1 online (mabar)** langsung dari browser. Tidak perlu install, tidak perlu server sendiri — cukup buka `index.html`.

## Cara menang

Habiskan semua kartu di tanganmu duluan! Tidak ada target skor, ante, atau batas giliran.

- **Solo (`EXTREME` / `CLASSIC`)**: lawan 2 bot. Setiap kali kamu menghabiskan kartu, kamu dapat hadiah ronde, lalu bisa belanja Joker/Mod opsional di Toko Armory sebelum lanjut ke ronde berikutnya. Kalau bot menghabiskan kartunya duluan, permainan selesai.
- **Pass & Play**: 2 pemain bergantian di satu perangkat. Siapa cepat habis kartunya, dia menang.
- **Online 1v1**: host membuat room, teman masuk pakai kode. Siapa cepat habis kartunya, dia menang.

Mode kartu:

- **EXTREME**: angka 1–9, Discard All (buang semua kartu sewarna), Hit 2, Wild Hit 4, Wild All Hit, dan Launcher Extreme (0–5 kartu acak).
- **CLASSIC UNO**: angka 0–9, Skip, Reverse, Draw Two (+2), Wild, Wild +4, dan Draw-to-Play.

Tombol **UNO!** harus ditekan saat sisa 1 kartu (boleh ditekan sejak sisa 2 kartu) sebelum giliran selesai. Kalau lupa, kena hukuman +2 kartu.

## Main lokal

Cara paling gampang: klik dua kali `index.html`.

Atau jalankan server lokal:

```powershell
python -m http.server 8123
```

lalu buka `http://localhost:8123/`.

## Mabar online (1v1)

Kedua pemain harus membuka **alamat yang sama** (misalnya URL GitHub Pages di bawah) dan terhubung ke internet.

1. **Host**: klik **ONLINE MABAR** → **BUAT ROOM** → bagikan kode room (contoh `UNO-6046`) ke teman.
2. **Teman (Tamu)**: klik **ONLINE MABAR** → masukkan kode → **JOIN ROOM**.
3. Permainan langsung mulai. Giliran Host (P1) jalan duluan.
4. Setelah selesai, Host bisa tekan **REMATCH**, Tamu bisa tekan **MINTA REMATCH**.
5. Kalau koneksi putus / lawan keluar, game otomatis kembali ke menu dengan pesan.

Teknis: Host bersifat otoritatif (menghitung semua aksi), Tamu mengirim aksi dan menerima sinkronisasi state. Koneksi memakai **PeerJS Cloud** untuk pertukaran kode dan **WebRTC DataChannel** untuk data permainan. PeerJS sudah disertakan lokal di `peerjs.min.js` (fallback ke CDN kalau file itu tidak ada).

## Deploy ke GitHub Pages (gratis, HTTPS)

Repo ini sudah siap jadi situs statis GitHub Pages: `index.html` + `peerjs.min.js`, tanpa build, tanpa path absolut.

### Opsi A — lewat Git

1. Buat repository **public** baru di GitHub (misalnya `card-game`), jangan centang "Add a README" (biar tidak konflik).
2. Di folder proyek ini:

   ```powershell
   git remote add origin https://github.com/USERNAME/card-game.git
   git push -u origin main
   ```

   (Ganti `USERNAME` dengan username GitHub-mu. Kalau diminta login, ikuti prompt Git Credential Manager / browser.)
3. Buka repo di GitHub → **Settings** → **Pages** → **Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)` → **Save**
4. Tunggu ±1–2 menit. URL game: `https://USERNAME.github.io/card-game/`

### Opsi B — upload lewat web GitHub

1. Buat repo public baru.
2. Klik **Add file** → **Upload files**, unggah `index.html` dan `peerjs.min.js`, lalu **Commit changes**.
3. Aktifkan Pages seperti langkah 3 di atas.

Bagikan URL GitHub Pages itu ke temanmu — kalian berdua tinggal buka URL yang sama untuk mabar.

## Catatan & troubleshooting online

- **Butuh HTTPS**: GitHub Pages sudah HTTPS, jadi aman. PeerJS Cloud (`wss://`) dan Google STUN juga lewat HTTPS.
- **"Room tidak ditemukan"**: pastikan kode benar, Host masih membuka room, dan belum keluar dari halaman.
- **"Tidak bisa terhubung ke server PeerJS"**: cek internet; server sinyal publik PeerJS kadang lambat, coba lagi sebentar.
- **"WebRTC gagal di jaringan ini"**: sebagian jaringan kampus/kantor/NAT ketat memblokir koneksi P2P langsung. Coba pindah ke hotspot HP / jaringan lain. Untuk solusi permanen, tambahkan **TURN server** (mis. dari Metered/Twilio) di array `iceServers` pada `peerOptions()` di dalam `index.html`:
  ```js
  { urls: 'turn:turn.example.com:3478', username: 'USER', credential: 'PASS' }
  ```
- **Halaman harus tetap terbuka** selama bermain. Kalau Host menutup tab / keluar, match berakhir untuk Tamu.
- PeerJS memakai server sinyal publik gratis; untuk pemakaian ramai/komersial sebaiknya pakai server PeerJS/TURN sendiri.

## File penting

| File | Fungsi |
| --- | --- |
| `index.html` | Seluruh game (HTML + CSS + JS). |
| `peerjs.min.js` | Library PeerJS 1.5.4 (MIT) untuk mabar. |
| `.nojekyll` | Supaya GitHub Pages menyajikan file apa adanya. |
