**Langkah - langkah  Membuat Buku Alamat dengan Menggunakan Angular CLI**

**A. Melakukan Instalasi Angular terlebih dahulu.**

**B. Memulai Angular**
   
   1. Membuat projek baru Angular dengan menggunkan perintah "ng new buku-alamat1".
   2. Memasang template, pada projek ini menggunkan material desain sebagai framework UI. Untuk mengintegrasikan MD
      dalam projek angular dengan menggunakan perintaj "ng add @angular/material"

      ![a](https://user-images.githubusercontent.com/62318886/78952424-a8796a80-7aff-11ea-8723-3941bf65494f.PNG)

**C. Menerapkan Template dalam Aplikasi**

   1. Memasukan modul komponen material kedalam modul app.module.ts. 

      ![b](https://user-images.githubusercontent.com/62318886/78952427-ab745b00-7aff-11ea-9e4f-f674637e18fb.PNG)

   2. Memasukan komponen desain pada app.component.html.

      ![c](https://user-images.githubusercontent.com/62318886/78952431-add6b500-7aff-11ea-855c-3e9e09b6de0e.PNG)

**D. Membuat Toolbar**
   
   1. Menambahkan CSS pada file app.component.css seperti gambar berikut ini.

      ![d](https://user-images.githubusercontent.com/62318886/78952434-b29b6900-7aff-11ea-9b0e-3cd915a3eb35.PNG)

   2. Gambar dibawah ini merupakan hasil dari source code diatas.

      ![e](https://user-images.githubusercontent.com/62318886/78952438-b5965980-7aff-11ea-86d9-3bc742d10666.PNG)

**E. Membuat Card Daftar Alamat**

   1. Memasukan komponen card, list dan icon kedalam app.module.ts

      ![f](https://user-images.githubusercontent.com/62318886/78959276-aa015d80-7b14-11ea-9382-062a793a1d60.PNG)

   2. Kemudian membuat desain card pada app.component.html.

      ![g](https://user-images.githubusercontent.com/62318886/78952637-787e9700-7b00-11ea-89e4-d9dfaff17c55.PNG)

   3. Setelah itu menambahkan source code dibawah ini kedalam app.component.html.

      ![h](https://user-images.githubusercontent.com/62318886/78952644-7d434b00-7b00-11ea-8edd-7ebb3ade5278.PNG)

   4. Gambar dibawah ini tampilan pada daftar alamat
.
      ![i](https://user-images.githubusercontent.com/62318886/78952891-3a35a780-7b01-11ea-83bb-ec63bb373028.PNG)

**F. Membuat List Menu.**
 
   1. Menambahkan kode dibawah ini pada app.module.ts.

      ![j](https://user-images.githubusercontent.com/62318886/78952894-3d309800-7b01-11ea-9c7f-f3cc56fd797f.PNG)

   2. Kemudian menambahkan juga kode dibawah ini kedalam app.component.html.

      ![k](https://user-images.githubusercontent.com/62318886/78952897-402b8880-7b01-11ea-92b5-28ab3c435a64.PNG)

   3. Dan gambar dibawah ini merupakan hasil dari list menu.

      ![l](https://user-images.githubusercontent.com/62318886/78952900-4457a600-7b01-11ea-9051-3749108a01b5.PNG)

**G. Membuat Penambah Alamat**

   1. Mengimport module MatDialog, dan MatInput pada app.module.ts.

      ![m](https://user-images.githubusercontent.com/62318886/78953033-bd56fd80-7b01-11ea-9fe8-cd42f67d880c.PNG)
  
   2. Kemudian membuat komponen tambah alamat dengan menggunkan perintah "ng g c tambah-alamat1".

      ![n](https://user-images.githubusercontent.com/62318886/78959357-e46afa80-7b14-11ea-9546-53c247c18c6d.PNG)

   3. Saat komponen tambah-alamat dibuat maka pada sistem angular otimatis akan muncul code import dari tambah-alamat1 dan 
      pada declaration akan muncul TambahAlamat1Component
   4. Memasukan kode entryComponent dibawah ini pada @ngModule.

      ![o](https://user-images.githubusercontent.com/62318886/78959442-25630f00-7b15-11ea-93cb-f46e543832f8.PNG)

   5. Kemudian menambahkan kode dibawah ini kedalam tambah-alamat.html.

      ![p](https://user-images.githubusercontent.com/62318886/78959362-ea60db80-7b14-11ea-8929-c3744f135cf0.PNG)

   6. Mengimport MatDialog dan kode buatAlamat().

      ![q](https://user-images.githubusercontent.com/62318886/78953054-ccd64680-7b01-11ea-83a3-0205cf84af8e.PNG)

   7. Memanggil fungsi tambahAlamat() menggunakan perintah (click)="tambahAlamat()" pada file app.component.html.

      ![r](https://user-images.githubusercontent.com/62318886/78953064-d2339100-7b01-11ea-9a7e-ba8e63c936a8.PNG)

   8. Dan ini hasil dari Tambah Alamat.

      ![s](https://user-images.githubusercontent.com/62318886/78953068-d52e8180-7b01-11ea-932b-44e996d52ef6.PNG)

**H. Membuat Detail Alamat**

   1. Membuat komponen detail-alamat dengan menggunkan perintah "ng g c detail-alamat1".

      ![t](https://user-images.githubusercontent.com/62318886/78960015-ea61db00-7b16-11ea-996f-34392f9f0e33.PNG)

   2. Menambahkan kode dibawah ini dalam detail-alamat1.component.html.

      ![u](https://user-images.githubusercontent.com/62318886/78959859-6d366600-7b16-11ea-920a-7fe2858cb0b1.PNG)

   3. Mengimport DetailAlamat1 dan menbahkan kode detailAlamat().

      ![v](https://user-images.githubusercontent.com/62318886/78960019-ef268f00-7b16-11ea-93bf-b236a257e940.PNG)

   4. Memanggil fungsi detailAlamat() pada file app.component.html.

      ![w](https://user-images.githubusercontent.com/62318886/78960026-f2ba1600-7b16-11ea-910a-8188cd091632.PNG)

   5. Gambar dibawah ini merupakan hasil dari Detail Alamat.

      ![x](https://user-images.githubusercontent.com/62318886/78960031-f5b50680-7b16-11ea-83a9-70914aa6de21.PNG)

**I. Membuat Dialog Konfirmasi Hapus Data**
  
   1. Membuat komponen dialog-konfirmasi dengan menggunakan perintah "ng g c dialog-konfirmasi".

      ![y](https://user-images.githubusercontent.com/62318886/78960437-4842f280-7b18-11ea-8747-57c1554c4e19.PNG)

   2. Mengimport DialogKonfirmasi dan menambahkan kode konfirmasiHapus().

      ![z](https://user-images.githubusercontent.com/62318886/78960589-bedff000-7b18-11ea-9223-16e84669268d.PNG)

   3. Menambahkan kode dibawah ini dalam dialog-konfirmasi1.component.html.

      ![z1](https://user-images.githubusercontent.com/62318886/78960604-c7d0c180-7b18-11ea-9ab3-158f64151002.PNG)

   4. Memasukkan fungsi konfirmasiHapus() kedalam dialog-konfirmasi1.ts seperti gambar dibawah ini.

      ![z2](https://user-images.githubusercontent.com/62318886/78960448-5133c400-7b18-11ea-9350-f340039327d7.PNG)

   5. Memanggil fungsi konfirmasiHapus().

      ![z3](https://user-images.githubusercontent.com/62318886/78960452-55f87800-7b18-11ea-9f07-578c42e3dbcf.PNG)

   6. Dan ini merupakan hasil dari konfirmasi hapus.

      ![z4](https://user-images.githubusercontent.com/62318886/78960614-cacbb200-7b18-11ea-987b-cab5a48c2772.PNG)

**J. Membuat API menggunakan Codeigniter.**

   1. Melakukan instalisai codeigniter, langkah pertama mengunduh file dari repositori github https://github.com
      /faridsurya/restapi_codeigniter. Kemudian mengekstrak file tersebut dan dipindah di c:xampp/htdocs dan mengubah nama 
      folder menjadi rest-api.

      ![1 1](https://user-images.githubusercontent.com/62318886/78961104-73c6dc80-7b1a-11ea-8cb4-a7ada50e4059.PNG)
      
      Ini merupakan isi dari folder rest-api tersebut.

      ![1 2](https://user-images.githubusercontent.com/62318886/78961106-76c1cd00-7b1a-11ea-961e-07e64669524c.PNG)

**K. Mengatur koneksi HTTP Angular.**

   1. Mengimport modul HTTP pada app.module.ts seperti gambar dibawah ini.

      ![1](https://user-images.githubusercontent.com/62318886/78962694-213bef00-7b1f-11ea-9bc4-92f13e90bc1f.PNG)

   2. Membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal. Dari menjalankan perintah tersebut
      menghasilkan dua file yaitu api.service.ts dan api.service.spec.ts.

      ![2](https://user-images.githubusercontent.com/62318886/78962504-762b3580-7b1e-11ea-976e-eb4e6cca6990.PNG)

   3. Menambahkan kode berikut ini kedalam file api.service.ts

      ![3](https://user-images.githubusercontent.com/62318886/78961121-893c0680-7b1a-11ea-9666-3ba22169b41a.PNG)

   4. Kemudian mengimport ApiServie dan menambahkan kode getData() pada file app.component.ts.

      ![4](https://user-images.githubusercontent.com/62318886/78962690-1e40fe80-7b1f-11ea-9fe0-ebe9fa8d2aea.PNG)

   5. Menjalankan aplikasi Angular dan memeriksa halaman console pada browser dan fokus pada bagian network.

      ![5](https://user-images.githubusercontent.com/62318886/78962513-7f1c0700-7b1e-11ea-9370-5f5c9b5728b7.PNG)

**L. Menampilkan Data Server**

   1. Menyediakan data pada API, langkah pertama membuat MySql databae menggunakan phpmyadmin melalui browser alamat
      localhost/phpmyadmin, dan membuat database dengan nama-alamat1 yang didalamnya terdapat tabel alamat.

      ![6](https://user-images.githubusercontent.com/62318886/78964666-2d2aaf80-7b25-11ea-9cbd-6861878fd797.PNG)

   2. Kemudiaan memasukan data kedalam tabel, maka hasilnya akan seperti ini:

      ![7](https://user-images.githubusercontent.com/62318886/78964672-30be3680-7b25-11ea-8847-e38adc88a9c2.PNG)

   3. Membuka file rest-api/application/config/database.php dan mengisikan buku-alamat1 pada atribut database.

      ![8](https://user-images.githubusercontent.com/62318886/78964675-33b92700-7b25-11ea-8527-b4e0ec2c5b31.PNG)

   4. Beriknya membuka file rest-api/application/api.php dan samakan dengan kode berikut.

      ![9](https://user-images.githubusercontent.com/62318886/78964678-36b41780-7b25-11ea-9139-f5d9f5ce1677.PNG)

   5. Menampilkan data aplikasi angular, membuka file api.service.ts dan update file sehingga menjadi seperti kode
      berikut.

      ![10](https://user-images.githubusercontent.com/62318886/78964695-3e73bc00-7b25-11ea-9cc9-7e425a79ed06.PNG)

   6. Mengganti getData() menjadi kode dibawah ini pada file app.component.ts

      ![11](https://user-images.githubusercontent.com/62318886/78964704-40d61600-7b25-11ea-8f95-350766cc6f1a.PNG)

   7. Selanjutnya menjalankan aplikasi angular dan memeriksa apakah data alamat tadi sidah tersedia dengan memeriksa 
      Network pada browser.

      ![12](https://user-images.githubusercontent.com/62318886/78964711-459aca00-7b25-11ea-8e7f-724ec1886cae.PNG)

   8. Mengupdate file app.component.html sehingga seperti kode berikut ini.

      ![13](https://user-images.githubusercontent.com/62318886/78965148-66afea80-7b26-11ea-8b69-d7846c4c624e.PNG)

   9. Gambar dibawah ini merupakan contoh tampilan data yang diambil dari server dan yang sudah diperbarui optimis.

      ![14](https://user-images.githubusercontent.com/62318886/78965240-ad054980-7b26-11ea-9e7b-81180b2d4539.PNG)

**M. Menampilkan Data**

   1. Menyesuaikan trigger pada tombol yang membuka tombol dialog detail data pada app.component.html.

      ![20](https://user-images.githubusercontent.com/62318886/79034308-2bbdbd80-7bdf-11ea-8362-deac820f2373.PNG)

   2. Membuka file app.component.ts dan menyesuaikan kode berikut ini:

      ![21](https://user-images.githubusercontent.com/62318886/79034309-2f514480-7bdf-11ea-91c9-a77cbae56d6f.PNG)

   3. Memperbarui kode pada file detail-alamat1.ts seperti gambar berikut ini:

      ![22](https://user-images.githubusercontent.com/62318886/79034313-32e4cb80-7bdf-11ea-9361-826d550631ca.PNG)

   4. Menyesuaikan kode berikut pada file detail-alamat1.component.html

      ![23](https://user-images.githubusercontent.com/62318886/79034315-35472580-7bdf-11ea-99be-db7a146e23f4.PNG)

   5. Gambar dibawah ini merupakan hasil dari menampilkan data.

      ![24](https://user-images.githubusercontent.com/62318886/79034318-38421600-7bdf-11ea-9c94-9e6ebb4d3b27.PNG)

**N. Memperbarui Data**
   
   1. Langkah pertama, membuka fime app.component.html dan menambahkan kode berikut ini.

      ![25](https://user-images.githubusercontent.com/62318886/79034358-83f4bf80-7bdf-11ea-9662-cd393ab61c7e.PNG)

   2. Menambahkan kode pada bagian editAlamat(data) di file app.component.ts.

      ![26](https://user-images.githubusercontent.com/62318886/79034360-86571980-7bdf-11ea-9d9f-b49436ee5c3b.PNG)

   3. Menyesuaikan kode berikut ini pada bagian file tambah-alamat.component.ts.

      ![27](https://user-images.githubusercontent.com/62318886/79034362-89eaa080-7bdf-11ea-9e2a-94c24c61ff64.PNG)

   4. Menyesuaikan kode berikut ini pada file app.component.ts.

      ![28](https://user-images.githubusercontent.com/62318886/79034364-8bb46400-7bdf-11ea-85e6-3cc0c1bd8ce3.PNG)

   5. Ini merupakan hasil dari memperbarui data yang akan muncul secara otomatis.

      ![31](https://user-images.githubusercontent.com/62318886/79034367-8f47eb00-7bdf-11ea-8c0c-23c1cf986188.PNG)

**O. Menghapus Data**
  
   1. Menambahkan fungsi penghapus data pada app.component.ts menyesuaikan gambar berikut ini.

      ![29](https://user-images.githubusercontent.com/62318886/79034409-df26b200-7bdf-11ea-8ae5-1ca010a92b25.PNG)

   2. Kemudian menambahkan perintah hapus pada tombol yang sudah dilengkapi dengan parameter id data.

      ![30](https://user-images.githubusercontent.com/62318886/79034410-e1890c00-7bdf-11ea-894a-12192540214d.PNG)

   3. Gambar dibawah ini merupakan hasil dari konfirmasi hapus. 
      ![32](https://user-images.githubusercontent.com/62318886/79034415-e64dc000-7bdf-11ea-902d-b9d24a42a963.PNG)