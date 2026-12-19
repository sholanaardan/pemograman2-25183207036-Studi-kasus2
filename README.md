# pemograman2-25183207036-Studi-kasus2

Nama  : Moch Sholana Ardan
NIM   : 25183207036
Kelas : PTI 3A

Deskripsi
Program memproses pembayaran kantin dengan dua metode (tunai dan e-wallet) memakai interface Pembayaran dan keyword implements.

Cara Menjalankan
1. Buka project di NetBeans.
2. Klik kanan file Main.java, pilih Run File.

Screenshot Output
<img width="1312" height="612" alt="Screenshot 2026-12-19 154344" src="https://github.com/user-attachments/assets/4df1e614-5e88-4d2b-b1b3-13921da23359" />


Jawaban Pertanyaan Analisis
1. Interface Pembayaran berfungsi sebagai aturan (kontrak) yang harus dipenuhi semua metode pembayaran, yaitu wajib punya method bayar(int jumlah). Dengan begitu Tunai dan EWallet bisa diperlakukan sebagai tipe Pembayaran di Main, dan metode pembayaran baru mudah ditambahkan tanpa mengubah cara pemanggilannya.
2. Jika class Tunai tidak membuat method bayar, program error saat dikompilasi karena class yang mengimplementasikan interface wajib menulis semua method interface-nya (pesan: Tunai is not abstract and does not override abstract method bayar(int) in Pembayaran). Satu-satunya jalan lain adalah menjadikan Tunai abstract.
