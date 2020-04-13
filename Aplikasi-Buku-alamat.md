# Membuat Aplikasi Buku Alamat
> Pemasangan Template, pembuatan Desain UI, pembuatan Dialog (detail data, tambah data, edit data dan hapus data)
### Langkah pertama:
1. Ketik perintah : `ng new buku-alamat`

2. Lalu akan muncul output “Would you like to add Angular routing? (y/N)”. Ketik y untuk membuat Angular Routing yang 
   berfungsi untuk mengatur navigasi halaman.

3. Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat 
   pengaturan style desain menggunakan CSS.

![image](https://user-images.githubusercontent.com/62321699/79060668-ed450300-7cb1-11ea-9a2c-4cf896627fb2.png)

4. Lalu ketik perintah cd kemudian cd buku-alamat 

5. Lalu ketikan perintah ng serve

![image](https://user-images.githubusercontent.com/62321699/79060761-3cd7fe80-7cb3-11ea-80ef-86158a6272fc.png) 

6. jika sudah Compiled successfully artinya sudah berhasil dibuat. Buka browser arahkan ke alamat localhost:4200.

![image](https://user-images.githubusercontent.com/62321699/79060778-7e68a980-7cb3-11ea-9408-24d2ea10b976.png)

### Langkah kedua:

1. Untuk mengintegrasikan MD kedalam project Angular tulis perintah `ng add @angular/mterial`

![image](https://user-images.githubusercontent.com/62321699/79060937-e79cec80-7cb4-11ea-9039-beff66149d0e.png)

2. Buka folder yang sudah dibuat menggunakan Sublime Text

   Berikut adalah hasil akhir setiap codingan
**app.module.ts**
![image](https://user-images.githubusercontent.com/62321699/79087934-255c4c80-7d6b-11ea-8bff-ff52311bcbad.png)
**app component.ts**
![image](https://user-images.githubusercontent.com/62321699/79087949-373def80-7d6b-11ea-83b0-70730e18477f.png)
**app.component.html**
![image](https://user-images.githubusercontent.com/62321699/79088019-85eb8980-7d6b-11ea-88cb-a51e1dfc4c03.png)
**app.component.css**
![image](https://user-images.githubusercontent.com/62321699/79088040-98fe5980-7d6b-11ea-9f30-21201a8b4b4a.png)
**tambah-alamat.component.ts**
![image](https://user-images.githubusercontent.com/62321699/79088102-c519da80-7d6b-11ea-8746-defa8484c640.png)
**tambah-alamat.component.html**
![image](https://user-images.githubusercontent.com/62321699/79088124-dd89f500-7d6b-11ea-8404-a1ec5aba1edb.png)
**dialog-konfirmasi.component.ts**
![image](https://user-images.githubusercontent.com/62321699/79088189-0f02c080-7d6c-11ea-86b5-a5ad7f65d258.png)
**dialog-konfirmasi.component.html**
![image](https://user-images.githubusercontent.com/62321699/79088218-2f327f80-7d6c-11ea-871f-a871804115c1.png)
**detail-alamat.component.ts**
![image](https://user-images.githubusercontent.com/62321699/79088254-48d3c700-7d6c-11ea-9c09-7c0eee67ef4a.png)
**detail-alamat.component.html**
![image](https://user-images.githubusercontent.com/62321699/79088325-76207500-7d6c-11ea-9911-671b962794cd.png)
**api.service.spec.ts**
![image](https://user-images.githubusercontent.com/62321699/79088409-b7b12000-7d6c-11ea-9cae-cd96afbe4842.png)
**api.service.ts**
![image](https://user-images.githubusercontent.com/62321699/79088434-d0213a80-7d6c-11ea-9405-e937b28b559b.png)
### Langkah tiga (Menyediakan Data pada API)
1. Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi 
   Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. 
2. Buatlah database baru dengan nama buku_alamat.
![image](https://user-images.githubusercontent.com/62321699/79069220-cc52d100-7cf6-11ea-8de7-80287291725f.png)
![image](https://user-images.githubusercontent.com/62321699/79089369-1a57eb00-7d70-11ea-91e2-98ce28f02e8b.png)
3. Isikan Query nya
![image](https://user-images.githubusercontent.com/62321699/79071814-e8ab3980-7d07-11ea-9be7-3a2dbd522a0d.png)
4. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database 
   yang sudah kita buat pada langkah pertama.
![image](https://user-images.githubusercontent.com/62321699/79070488-6a976480-7d00-11ea-802b-36279d4aa9e1.png)

![image](https://user-images.githubusercontent.com/62321699/79070604-2b1d4800-7d01-11ea-8b6b-7658153d448a.png)
### Langkah terakhir: (Mendistribusikan Aplikasi ke Website)
1. Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar 
   dapat dijalankan pada browser. Jalankan perintah `ng build --base-href ./`
2. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat
![image](https://user-images.githubusercontent.com/62321699/79089778-96066780-7d71-11ea-91e4-a78fc6034272.png)
3. Akses melalui browser dengan alamat localhost/buku-alamat
![image](https://user-images.githubusercontent.com/62321699/79089872-f5647780-7d71-11ea-92e3-f5c08615271b.png)
Selesai.










