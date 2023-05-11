# Deskripsi Array
`Array` merupakan salah satu struktur data yang terdapat di banyak bahasa pemrograman. Penggunaan dari array sendiri sama dengan variabel yaitu menyimpan suatu data tetapi perbedaan antara array dengan variabel biasa adalah pada array **mampu menyimpan sekumpulan data atau lebih dari satu data.** Hal ini bertujuan untuk menyimpan banyak data tanpa harus mendeklarasikan banyak variabel sehingga didapatkan efesiensi kepenulisan syntax/kode programnya. Untuk lebih jelas mengenai perbedaan penggunaan array dengan tidak perhatikan kode program di bawah ini:
```Java
// TANPA MENGGUNAKAN ARRAY
   int a = 1;
   int b = 2;
   int c = 3;
   int d = 4;
   int e = 5;
        
// MENGGUNAKAN ARRAY
   int[] myArray = {1,2,3,4,5};
``` 
Pada cara pertama dapat dilihat untuk menyimpan 5 buah nilai diperlukan 5 buah variabel tetapi pada cara kedua untuk menyimpan 5 nilai hanya diperlukan 1 buah array saja. Hal ini memungkinkan karena sebenarnya ketika kita mendeklarasikan sebuah array dengan ukuran 5 akan dialokasikan 1 baris memori berisikan 5 blok memori yang saling bersebelahan. Untuk membuktikan bahwa 5 nilai tersebut tersimpan maka dapat kita tampilkan nilainya. 

![](https://i0.wp.com/studyalgorithms.com/wp-content/uploads/2020/12/Screenshot-2020-10-28-230925.png?resize=512%2C149&ssl=1)

# Pengaksesan Nilai Array
Adapun untuk menampilkan nilai pada array kita perlu berkenalan dengan istilah index. Index atau indeks adalah nomer yang dimiliki oleh setiap nilai pada array dan digunakan untuk mengakses nilai yang tersimpan di dalam array tersebut. Ibaratnya indeks adalah sebuah alamat untuk setiap blok memori yang dialokasikan. Sebenarnya fungsi dari indeks bukan cuma sekedar alamat dari blok memori tetapi untuk melakukan operasi penjumlahan alamat memori sehingga sehingga memindahkan pengaksesan memori yang sedang berlangsung, hal tersebut juga yang membuat kenapa indeks dimulai dari nilai 0. Namun, kita tidak akan membahas sejauh itu.

Adapun untuk melakukan pengaksesan nilai pada array dapat dilakukan seperti kode di program di bawah ini:
```Java
int[] myArray = {1,2,3,4,5};
System.out.println(myArray[0]);
System.out.println(myArray[1]);
System.out.println(myArray[2]);
System.out.println(myArray[3]);
System.out.println(myArray[4]);
```
Output:
```
1
2
3
4
5
```
Dapat dilihat ketika kita menuliskan `namaArray[nomor_index]` dan akan tampil nilai yang tersimpan pada index tersebut dan dapat dilihat pula bahwa indeks yang dimiliki sesuai dengan urutan pendeklarasian nilai pada arraynya yaitu `{1,2,3,4,5}`.