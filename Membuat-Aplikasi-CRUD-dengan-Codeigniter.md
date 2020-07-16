![codeigniter](https://user-images.githubusercontent.com/62318181/87681561-fbbb2300-c7a8-11ea-99f8-e24e755dc921.png)

Pada sebelumnya kita telah membuat form login dengan menggunakan CI4 , sekarang kita akan lanjutkan membuat halaman user yang memuat CRUD(Create, Read , Update, Delete). Pada kali ini kita akan menggunakan database sebelumnya.

Adapun Langkah – langkah membuat Aplikasi CRUD sebagai berikut :

1.	Pada kali ini saya mengupdate database yang saya gunakan kemarin menjadi seperti dibawah ini :

![1](https://user-images.githubusercontent.com/62318181/87681915-6c623f80-c7a9-11ea-9d58-642e9b6c4aa8.JPG)

2.	Kemudian kita membuat fungsi untuk menampilkan data , kali ini saya membuat file model baru yang saya beri nama update_M.php dalam folder Models. Lalu kita tambahkan fungsi get_user seperti berikut ini :

![2](https://user-images.githubusercontent.com/62318181/87682042-94ea3980-c7a9-11ea-8159-ad385f8bb6e4.JPG)

3.	Setelah itu kita buat controller untuk  menampilkan view nya , dengan nama user.php, lalu tambahkan kode berikut ini :

![3](https://user-images.githubusercontent.com/62318181/87682267-d975d500-c7a9-11ea-86a3-fc65b122077e.JPG)

4.	Lalu membuat halaman user view pada folder views , pada kali ini saya beri nama user_view lalu buat kode seperti berikut :

![4a](https://user-images.githubusercontent.com/62318181/87682448-0924dd00-c7aa-11ea-8bfd-733a6b6ab5c3.JPG)

![4b](https://user-images.githubusercontent.com/62318181/87682509-19d55300-c7aa-11ea-9704-ab90b3dad712.JPG)

Dalam kode diatas terdapat tombol button tambah data , edit, delete dan juga logout, dimana pada setiap button telah diarahkan pada Controller user yang bila di klik  akan memanggil fungsi dari setiap button.

5.	Kemudian membuat halaman tambah data pada folder views, kali ini saya beri nama tambah.php kemudian masukkan kode seperti dibawah ini :