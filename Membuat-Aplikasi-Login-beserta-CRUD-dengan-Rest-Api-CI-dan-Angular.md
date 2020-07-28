## Disini untuk membuatnya kita membutuhkan :
1. Instalasi Angular
2. Memasang Template Login dan CRUD
3. Instalasi CodeIgniter
4. Membuat rest-api
## Pertama kita buat buku-alamat yang nantinya digunakan sebagai Angular. Berikut langkah-langkahnya
1. Langkah pertama Instalasi Angular terlebih dahulu caranya klik ng new buku-alamat pada cmd NodeJs , pilihlah CSS agar style desainnya menggunakan CSS

![image](https://user-images.githubusercontent.com/62319882/88668828-53448180-d10d-11ea-9bc1-3f6ef918d30d.png)

2. Setelah selesai akan ada folder baru bernama buku-alamat pada localdisk C . Masuk folder dengan cmd dengan beri perintah cd buku-alamat

3. Selanjutnya memasang untuk UI yaitu component bku-alamat. detail-lamat, dialog-konfirmasi, login, dan tambah-alamat, caranya 

4. Setelah itu lakukan ng serve, pastikan folder kalian akan menjadi seperti ini

5. Selanjutnya buat folder material, dan didalamnya buat file material.ts

6. Selanjutnya kita buka file app.module.ts dan import material design seperti ini

7. Lalu pada bagian material.ts kita importkan material berikut

8. Selanjutnya kita setting buku-alamat.component.css, buat koding seperti ini

9. Lalu kita setting buku-alamat.component.ts, disini sekalian buat fungsi pemanggilan komponen agar bisa melaukan CRUD seperti ini

10. Lalu setting bagian detail-alamat, langsung bagian detail-alamat.component.html seperti ini

11. Lalu setting dialong-konfirmasi di bagian dialog-konfirmasi.component.html, seperti ini

12. Selanjutnya setting dialog-konfirmasi.component.ts seperti ini

13. Selanjutnya mulai setting bagian login, dimulai login.component.css, buat seperti ini

14. Selanjutnya kita mulai setting login.component.html seperti ini

15. Kemudian setting bagian login.component.html buat validasi dan alert untuk masuk buat seperti ini

16. Selanjutnya setting bagian tambah-alamat, mulai dari tambah-alamat.component.html seperti ini

17. Selanjutnya setting bagian tambah-alamat, mulai dari tambah-alamat.component.ts seperti ini

18. Kemudian buat file api.service.ts seperti ini

19. Selanjutnya setting app-routing.module.ts seperti ini

20. Apabila kita run dengan cara ng serve, lalu tuliskan localhost:4200 pada browser maka hasilnya seperti ini

21. Apabila kita tulis username yang salah maka login form akan tetap diam pada tampilan login

22. Apabila kita login username dan password "admin" maka akan masuk ke tampilan Daftar Data Karyawan seperti ini

## Selanjutnya kita membuat RestApi dengan CI3 
Lalu apa saja yang dibutuhkan?
1. CodeIgniter
2. Database
Langkahnya:
1. Disini kita menggunakan database di phpMyAdmin, janganlupa nyalakan xampp. Buat database seperti ini

2. Selanjutnya kita akan buat rest-api dengan CI3, sebelumnya kita download CodeIgniter 3 di https://codeigniter.com/download

3. Setelah itu pindah ke folder htdoc lalu rename menjadi rest-api

4. Setelah itu buka VS Code ubah database.php menjadi seperti ini

5. Selanjutnya buat file api.php di controller, disni kita buat api untuk menghubungkan angular buku-alamat kita ke database agar bisa melakukan perintah CRUD

6. Setelah rest api selesai dibuat , coba search localhost/admin-apl maka akan muncul hasil seperti ini


