Nama: Nisriina Wakhdah Haris<br>
NPM: 2406360445<br>
Kelas: A<br>

<details>
<Summary><b>Reflection</b></Summary>

### 1.2 Understanding how it works
![Gambar output 1.2](/images/output%201.2.png)

Gambar tersebut merupakan output ketika fungsi `main` dijalankan dan urutannya terlihat tidak sama dengan yang dideklarasikan pada fungsi tersebut. Hal ini dikarenakan, `spawn(async{})` tidak lansung menjalankan async block, tempat tulisan "howdy!" dan "Done!" berada. `spawn()` hanya memasukkan async task ke queue executor dan tidak langsung menjalankannya karena asynchronous programming pada Rust bersifat inert (lazy). Karena async task belum dijalankan, maka output pertama adalah `Nina's Computer: hey hey`. Setelah itu, program akan menjalankan kode `executor.run()`, di sinilah executor akan mengambil async task dari queue dan menjalankannya, sehingga muncul output `Nina's Computer: howdy!`. Kemudian, program akan menjalankan kode `TimerFuture::new(Duration::new(2,0)).await;` sehingga async task dihentikan sementara (di pause) dan executor akan menunggu selama 2 detik jika tidak ada task lain. Setelah 2 detik, timer akan selesai dan executor akan menjalankan task setelah kode `.await` sehingga muncul output `Nina's Computer: Done!` pada layar

</details>