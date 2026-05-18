Nama: Nisriina Wakhdah Haris<br>
NPM: 2406360445<br>
Kelas: A<br>

<details>
<Summary><b>Reflection</b></Summary>

### 1.2 Understanding how it works
![Gambar output 1.2](/images/output%201.2.png)

Gambar tersebut merupakan output ketika fungsi `main` dijalankan dan urutannya terlihat tidak sama dengan yang dideklarasikan pada fungsi tersebut. Hal ini dikarenakan, `spawn(async{})` tidak lansung menjalankan async block, tempat tulisan "howdy!" dan "Done!" berada. `spawn()` hanya memasukkan async task ke queue executor dan tidak langsung menjalankannya karena asynchronous programming pada Rust bersifat inert (lazy). Karena async task belum dijalankan, maka output pertama adalah `Nina's Computer: hey hey`. Setelah itu, program akan menjalankan kode `executor.run()`, di sinilah executor akan mengambil async task dari queue dan menjalankannya, sehingga muncul output `Nina's Computer: howdy!`. Kemudian, program akan menjalankan kode `TimerFuture::new(Duration::new(2,0)).await;` sehingga async task dihentikan sementara (di pause) dan executor akan menunggu selama 2 detik jika tidak ada task lain. Setelah 2 detik, timer akan selesai dan executor akan menjalankan task setelah kode `.await` sehingga muncul output `Nina's Computer: Done!` pada layar

### 1.3 Multiple Spawn and removing drop
- Gambar output awal
![Gambar output 1.3 w/ drop](/images/output%201.3%20-%20with%20drop.png)

- Gambar output ketika statement `drop(spawner)` dihapus
![Gambar output 1.3 w/o drop](/images/output%201.3%20-%20without%20drop.png)

Gambar tersebut menunjukkan perbedaan output yang ditampilkan ketika `drop(spawner)` ada dan ketika ia dihapus, perbedaan ini terletak pada kapan channerl task dianggap selesai oleh executor. 
Saat `drop(spawner)` dipanggil, artinya sender pada channel ditutup sehingga executor mengetahui bahwa tidak akan ada task baru lagi. Ketika semua task selesai dijalankan dan queue kosong, operasi `recv()` pada executor akan mengembalikan kondisi channel tertutup, sehingga loop executor akan berhenti dan program selesai. Namun, ketika `drop(spawner)` dihapus, channel masih tetap hidup meskipun sudah tidak ada task lagi dan queue kosong. Akibatnya, executor menganggap kemungkinan masih ada task baru yang akan dikirim, sehingga `recv()` akan terus menunggu task baru.
</details>