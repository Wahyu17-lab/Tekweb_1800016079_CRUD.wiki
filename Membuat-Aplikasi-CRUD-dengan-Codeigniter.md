![codeigniter](https://user-images.githubusercontent.com/62318181/87681561-fbbb2300-c7a8-11ea-99f8-e24e755dc921.png)

Pada sebelumnya kita telah membuat form login dengan menggunakan CI4 , sekarang kita akan lanjutkan membuat halaman user yang memuat CRUD(Create, Read , Update, Delete). Pada kali ini kita akan menggunakan database sebelumnya.

Adapun Langkah – langkah membuat Aplikasi CRUD sebagai berikut :

1.	Pada kali ini saya mengupdate database yang saya gunakan kemarin menjadi seperti dibawah ini :

![1](https://user-images.githubusercontent.com/62318181/87681915-6c623f80-c7a9-11ea-9d58-642e9b6c4aa8.JPG)

2.	Kemudian kita membuat fungsi untuk menampilkan data , kali ini saya membuat file model baru yang saya beri nama update_M.php dalam folder Models. Lalu kita tambahkan fungsi get_user seperti berikut ini :

![2](https://user-images.githubusercontent.com/62318181/87682042-94ea3980-c7a9-11ea-8159-ad385f8bb6e4.JPG)

3.	Setelah itu kita buat controller untuk  menampilkan view nya , dengan nama user.php, lalu tambahkan kode berikut ini :