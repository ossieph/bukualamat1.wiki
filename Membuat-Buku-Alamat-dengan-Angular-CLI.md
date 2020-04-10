Langkah - langkah  Membuat Buku Alamat dengan Menggunakan Angular CLI

A. Melakukan Instalasi Angular terlebih dahulu.

B. Memulai Angular
   
   1. Membuat projek baru Angular dengan menggunkan perintah "ng new buku-alamat1".
   2. Memasang template, pada projek ini menggunkan material desain sebagai framework UI. Untuk mengintegrasikan MD
      dalam projek angular dengan menggunakan perintaj "ng add @angular/material"

C. Menerapkan Template dalam Aplikasi

   1. Memasukan modul komponen material kedalam modul app.module.ts.
   2. Memasukan komponen desain pada app.component.html.

D. Membuat Toolbar
   
   1. Menambahkan CSS pada file app.component.css seperti gambar berikut ini.
   2. Gambar dibawah ini merupakan hasil dari source code diatas.

E. Membuat Card Daftar Alamat

   1. Memasukan komponen card, list dan icon kedalam app.module.ts
   2. Kemudian membuat desain card pada app.component.html.
   3. Setelah itu menambahkan source code dibawah ini kedalam app.component.html.
   4. Gambar dibawah ini tampilan pada daftar alamat.

F. Membuat List Menu.
 
   1. Menambahkan kode dibawah ini pada app.module.ts.
   2. Kemudian menambahkan juga kode dibawah ini kedalam app.component.html.
   3. Dan gambar dibawah ini merupakan hasil dari list menu.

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