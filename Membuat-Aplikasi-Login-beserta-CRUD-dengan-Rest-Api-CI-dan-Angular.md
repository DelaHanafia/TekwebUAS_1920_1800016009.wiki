## Disini untuk membuatnya kita membutuhkan :
1. Instalasi Angular
2. Memasang Template Login dan CRUD
3. Instalasi CodeIgniter
4. Membuat rest-api
## Pertama kita buat buku-alamat yang nantinya digunakan sebagai Angular. Berikut langkah-langkahnya
1. Langkah pertama Instalasi Angular terlebih dahulu caranya klik ng new buku-alamat pada cmd NodeJs , pilihlah CSS agar style desainnya menggunakan CSS

![image](https://user-images.githubusercontent.com/62319882/88668828-53448180-d10d-11ea-9bc1-3f6ef918d30d.png)

2. Setelah selesai akan ada folder baru bernama buku-alamat pada localdisk C . Masuk folder dengan cmd dengan beri perintah cd buku-alamat

![image](https://user-images.githubusercontent.com/62319882/88674745-6444c100-d114-11ea-8e1e-38a0ad81539d.png)

3. Selanjutnya memasang untuk UI yaitu component buku-alamat. detail-lamat, dialog-konfirmasi, login, dan tambah-alamat, caranya 

![image](https://user-images.githubusercontent.com/62319882/88675291-fcdb4100-d114-11ea-97e4-2638c228f420.png)

4. Setelah itu lakukan ng serve di cmd
5. Selanjutnya buat folder material, dan didalamnya buat file material.ts

![image](https://user-images.githubusercontent.com/62319882/88675690-61969b80-d115-11ea-97ef-d3a34f72e38d.png)

6. Selanjutnya kita buka file app.module.ts dan import material design seperti ini

![image](https://user-images.githubusercontent.com/62319882/88676182-f7322b00-d115-11ea-91fc-d2441534af21.png)

![image](https://user-images.githubusercontent.com/62319882/88676219-04e7b080-d116-11ea-8db2-61bfcce090fc.png)

7. Lalu pada bagian material.ts kita importkan material berikut

![image](https://user-images.githubusercontent.com/62319882/88676388-306a9b00-d116-11ea-9c49-935ec4535d66.png)

8. Selanjutnya kita setting buku-alamat.component.css, buat koding seperti ini

![image](https://user-images.githubusercontent.com/62319882/88676473-4e380000-d116-11ea-8ff5-2e864631f0a6.png)

9. Lalu kita setting buku-alamat.component.ts, disini sekalian buat fungsi pemanggilan komponen agar bisa melaukan CRUD seperti ini

![image](https://user-images.githubusercontent.com/62319882/88676531-5db74900-d116-11ea-97cb-c60c2183189d.png)

![image](https://user-images.githubusercontent.com/62319882/88676567-6c9dfb80-d116-11ea-8614-ba82791b317d.png)

![image](https://user-images.githubusercontent.com/62319882/88676715-9e16c700-d116-11ea-8952-d89d6cccb6bb.png)

10. Lalu setting bagian detail-alamat, langsung bagian detail-alamat.component.html seperti ini

![image](https://user-images.githubusercontent.com/62319882/88676999-f6e65f80-d116-11ea-906b-4135c8096856.png)

11. Lalu setting dialong-konfirmasi di bagian dialog-konfirmasi.component.html, seperti ini

![image](https://user-images.githubusercontent.com/62319882/88677210-32812980-d117-11ea-87a1-05648c5f5e31.png)

12. Selanjutnya setting dialog-konfirmasi.component.ts seperti ini

![image](https://user-images.githubusercontent.com/62319882/88677273-475dbd00-d117-11ea-898d-bd73cbf23400.png)

13. Selanjutnya mulai setting bagian login, dimulai login.component.css, buat seperti ini

![image](https://user-images.githubusercontent.com/62319882/88677398-6c523000-d117-11ea-981a-dddf49416fe4.png)

14. Selanjutnya kita mulai setting login.component.html seperti ini

![image](https://user-images.githubusercontent.com/62319882/88677471-87bd3b00-d117-11ea-89df-2b28801c8dc5.png)

15. Kemudian setting bagian login.component.ts buat validasi dan alert untuk masuk buat seperti ini

![image](https://user-images.githubusercontent.com/62319882/88677656-c3f09b80-d117-11ea-9b2d-e02f4abe4bc4.png)

16. Selanjutnya setting bagian tambah-alamat, mulai dari tambah-alamat.component.html seperti ini

![image](https://user-images.githubusercontent.com/62319882/88677809-ef738600-d117-11ea-9a4c-ebd3a99ab0eb.png)

![image](https://user-images.githubusercontent.com/62319882/88677842-f9958480-d117-11ea-92f5-914a5514520c.png)

17. Selanjutnya setting bagian tambah-alamat, mulai dari tambah-alamat.component.ts seperti ini

![image](https://user-images.githubusercontent.com/62319882/88677931-1762e980-d118-11ea-8148-55503742278c.png)

![image](https://user-images.githubusercontent.com/62319882/88677950-1df16100-d118-11ea-9cdf-51f56052f7ab.png)

18. Kemudian buat file api.service.ts seperti ini

![image](https://user-images.githubusercontent.com/62319882/88678034-3792a880-d118-11ea-897a-e40eddbedf8d.png)

19. Selanjutnya setting app-routing.module.ts seperti ini

![image](https://user-images.githubusercontent.com/62319882/88678118-509b5980-d118-11ea-9cb8-85ccf78323b4.png)

![image](https://user-images.githubusercontent.com/62319882/88678152-57c26780-d118-11ea-826f-e6aa587106df.png)

20. Apabila kita run dengan cara ng serve, lalu tuliskan localhost:4200 pada browser maka hasilnya seperti ini

![image](https://user-images.githubusercontent.com/62319882/88678341-8d675080-d118-11ea-8c7e-c2115aff43ed.png)

21. Apabila kita login username dan password "admin" maka akan masuk ke tampilan Daftar Data Karyawan seperti ini

![image](https://user-images.githubusercontent.com/62319882/88678485-b687e100-d118-11ea-8dbf-f1471b33ab35.png)

![image](https://user-images.githubusercontent.com/62319882/88678517-be478580-d118-11ea-93c1-bc58d87894ec.png)

22. Apabila kita tulis username yang salah atau tidak terisi maka login form akan tetap diam atau jika tidak terisi akan muncul alert

![image](https://user-images.githubusercontent.com/62319882/88678750-f949b900-d118-11ea-960a-e8464ca5aa03.png)

## Selanjutnya kita membuat RestApi dengan CI3 
Lalu apa saja yang dibutuhkan?
1. CodeIgniter
2. Database
Langkahnya:
1. Disini kita menggunakan database di phpMyAdmin, janganlupa nyalakan xampp. Buat database seperti ini

![image](https://user-images.githubusercontent.com/62319882/88680031-467a5a80-d11a-11ea-97af-7bac28edc855.png)

2. Selanjutnya kita akan buat rest-api dengan CI3, sebelumnya kita download CodeIgniter 3 di https://codeigniter.com/download
3. Setelah itu pindah ke folder htdoc lalu rename menjadi rest-api

![image](https://user-images.githubusercontent.com/62319882/88681027-55add800-d11b-11ea-8188-5b8a0d2ccc0a.png)

4. Setelah itu buka VS Code ubah database.php menjadi seperti ini

![image](https://user-images.githubusercontent.com/62319882/88681897-3ebbb580-d11c-11ea-87eb-2dbb81193700.png)

5. Selanjutnya buat file api.php di controller, disni kita buat api untuk menghubungkan angular buku-alamat kita ke database agar bisa melakukan perintah CRUD

![image](https://user-images.githubusercontent.com/62319882/88682229-a40fa680-d11c-11ea-9cff-7bf018137931.png)

![image](https://user-images.githubusercontent.com/62319882/88682557-fea90280-d11c-11ea-8d67-3ab68a405b7a.png)

![image](https://user-images.githubusercontent.com/62319882/88682671-2009ee80-d11d-11ea-979c-0fda49b7407b.png)

6. Setelah rest api selesai dibuat , coba search localhost/admin-apl maka akan muncul hasil seperti ini

Tampilan halaman utama

![image](https://user-images.githubusercontent.com/62319882/88682790-4af44280-d11d-11ea-9cba-663e220bfcf1.png)

![image](https://user-images.githubusercontent.com/62319882/88682903-69f2d480-d11d-11ea-89d1-92aac06f72eb.png)

Tampilan tambah data alamat

![image](https://user-images.githubusercontent.com/62319882/88682840-59425e80-d11d-11ea-8a0f-de5b1f9e1ea9.png)

Tampilan detail data alamat

![image](https://user-images.githubusercontent.com/62319882/88682928-7119e280-d11d-11ea-9a9a-394f12c587d6.png)

Tampilan edit data alamat

![image](https://user-images.githubusercontent.com/62319882/88682961-7b3be100-d11d-11ea-98eb-beb78747cf17.png)

Tampilan hapus data alamat

![image](https://user-images.githubusercontent.com/62319882/88682989-84c54900-d11d-11ea-81a5-934da9cadc1f.png)

## Eror yang dialami saat pembuatan aplikasi

![WhatsApp Image 2020-07-28 at 22 03 10](https://user-images.githubusercontent.com/62319882/88683890-80e5f680-d11e-11ea-98d7-d1d1170690e8.jpeg)

![WhatsApp Image 2020-07-28 at 22 03 10 (1)](https://user-images.githubusercontent.com/62319882/88683905-86434100-d11e-11ea-97fb-f5ffe3421393.jpeg)

![WhatsApp Image 2020-07-28 at 22 03 10 (2)](https://user-images.githubusercontent.com/62319882/88683922-8a6f5e80-d11e-11ea-9708-e9e7a580247a.jpeg)