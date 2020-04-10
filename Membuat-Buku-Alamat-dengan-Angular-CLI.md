Langkah - langkah  Membuat Buku Alamat dengan Menggunakan Angular CLI

A. Melakukan Instalasi Angular terlebih dahulu.

B. Memulai Angular
   
   1. Membuat projek baru Angular dengan menggunkan perintah "ng new buku-alamat1".
   2. Memasang template, pada projek ini menggunkan material desain sebagai framework UI. Untuk mengintegrasikan MD
      dalam projek angular dengan menggunakan perintaj "ng add @angular/material"

      ![a](https://user-images.githubusercontent.com/62318886/78952424-a8796a80-7aff-11ea-8723-3941bf65494f.PNG)

C. Menerapkan Template dalam Aplikasi

   1. Memasukan modul komponen material kedalam modul app.module.ts. 

      ![b](https://user-images.githubusercontent.com/62318886/78952427-ab745b00-7aff-11ea-9e4f-f674637e18fb.PNG)

   2. Memasukan komponen desain pada app.component.html.

      ![c](https://user-images.githubusercontent.com/62318886/78952431-add6b500-7aff-11ea-855c-3e9e09b6de0e.PNG)

D. Membuat Toolbar
   
   1. Menambahkan CSS pada file app.component.css seperti gambar berikut ini.

      ![d](https://user-images.githubusercontent.com/62318886/78952434-b29b6900-7aff-11ea-9b0e-3cd915a3eb35.PNG)

   2. Gambar dibawah ini merupakan hasil dari source code diatas.

      ![e](https://user-images.githubusercontent.com/62318886/78952438-b5965980-7aff-11ea-86d9-3bc742d10666.PNG)

E. Membuat Card Daftar Alamat

   1. Memasukan komponen card, list dan icon kedalam app.module.ts

     ![f](https://user-images.githubusercontent.com/62318886/78952631-7288b600-7b00-11ea-8747-61c83411cc99.PNG)

   2. Kemudian membuat desain card pada app.component.html.

      ![g](https://user-images.githubusercontent.com/62318886/78952637-787e9700-7b00-11ea-89e4-d9dfaff17c55.PNG)

   3. Setelah itu menambahkan source code dibawah ini kedalam app.component.html.

      ![h](https://user-images.githubusercontent.com/62318886/78952644-7d434b00-7b00-11ea-8edd-7ebb3ade5278.PNG)

   4. Gambar dibawah ini tampilan pada daftar alamat.

     ![i](https://user-images.githubusercontent.com/62318886/78952652-80d6d200-7b00-11ea-9c3f-0e37005e0c69.PNG)

F. Membuat List Menu.
 
   1. Menambahkan kode dibawah ini pada app.module.ts.

    ![j](https://user-images.githubusercontent.com/62318886/78952655-83d1c280-7b00-11ea-971c-d4a6a3f1368f.PNG)

   2. Kemudian menambahkan juga kode dibawah ini kedalam app.component.html.

     ![k](https://user-images.githubusercontent.com/62318886/78952660-86ccb300-7b00-11ea-8d1f-4f8a920c08c9.PNG)

   3. Dan gambar dibawah ini merupakan hasil dari list menu.

     ![l](https://user-images.githubusercontent.com/62318886/78952662-8a603a00-7b00-11ea-860e-5e65c947bcfa.PNG)

G. Membuat Penambah Alamat

   1. Mengimport module MatDialog, dan MatInput pada app.module.ts.
   2. Kemudian membuat komponen tambah alamat dengan menggunkan perintah "ng g c tambah-alamat1".
   3. Saat komponen tambah-alamat dibuat maka pada sistem angular otimatis akan muncul code import dari tambah-alamat1 dan 
      pada declaration akan muncul TambahAlamat1Component.
   4. Memasukan kode entryComponent dibawah ini pada @ngModule.
   5. Kemudian menambahkan kode dibawah ini kedalam tambah-alamat.html.
   6. Mengimport MatDialog dan kode buatAlamat().
   7. Memanggil fungsi tambahAlamat() menggunakan perintah (click)="tambahAlamat()" pada file app.component.html.
   8. Dan ini hasil dari Tambah Alamat.