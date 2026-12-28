# Warung Kebut

Game masak co-op untuk 1–4 orang, masing-masing di HP sendiri. Cukup dibuka di browser, tanpa instal dan tanpa akun.

**Main:** https://romeoarp.github.io/Masak-masak/

## Main berdua
1. Pemain pertama membuka link, mengisi nama, lalu menekan **Buka dapur baru**.
2. Tekan **Kirim link undangan** dan kirim ke teman, atau sebutkan kode 4 hurufnya.
3. Teman membuka link di HP-nya, mengisi nama, lalu menekan **Gabung**.
4. Pemain pertama memilih dapur dan menekan **Mulai masak**.

Pembuka dapur harus tetap membuka halamannya selama bermain.

## Memasang di GitHub Pages
Settings → Pages → Source: **Deploy from a branch** → Branch: **main**, folder **/(root)** → Save. Tunggu 1–2 menit.

## Pembaruan otomatis
Setiap perubahan `index.html` di branch `main` diterbitkan ulang oleh GitHub Pages. Halaman yang sedang terbuka di menu memeriksa versi baru tiap menit dan memuat ulang sendiri. Permainan yang sedang berjalan tidak diganggu.

## Sambungan
HP tersambung langsung lewat WebRTC ([PeerJS](https://peerjs.com), lisensi MIT). Kalau jaringan memblokirnya, game pindah ke relai MQTT publik (EMQX, HiveMQ). Yang dikirim hanya nama panggilan dan keadaan permainan, dan relainya tidak privat, jadi jangan memakai data pribadi sebagai nama.
