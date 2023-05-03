# Deskripsi String
`String` merupakan salah satu class di dalam java yang mana class tersebut menyimpan, mengolah, dan merepresentasikan jenis data berupa kumpulan dari character. `String` tidak termasuk ke dalam tipe data primitive seperti integer dan char meskipun ketiganya digunakan untuk menentukkan jenis data yang akan disimpan. Perbedaan paling sederhana dapat dilihat ketika menggunakan`String`. Perhatikan kode di bawah ini:

```Java
String NamaString = "abcdefgh"; // menggunakan String (Class)
char NamaChar = 'a'; // menggunakan char (Tipe Data)
```

Dapat dilihat pada kode program di atas penulisan `String` diawali dengan huruf kapital **S** sedangkan char tidak, hal tersebut juga berlaku terhadap `Integer` dan `int`, keduanya sama sama mempresentasikan data numerik tetapi `Integer` adalah class sedangkan `int` adalah tipe data. Dikarenakan `String` bukanlah tipe data, maka `String NamaString` pada kode di atas merupakan `Objek` atau entitas yang dibuat dari sebuah class dengan `NamaString` merupakan variabel yang merujuk pada objek String.

Perbedaan lainnya yang dimiliki `String` sebagai sebuah class adalah strint memiliki `Atribute` (bersifat private) dan `Method`. Adapun hal tersebut dapat dibuktikan dengan menambahkan tanda titik `.` pada objek atau class string.

![image](https://user-images.githubusercontent.com/94579033/235849710-97f46ca1-7377-4afd-9080-8c39469894eb.png)

Dapat dilihat pada gambar di atas ketika diketikkan tanda titik maka akan muncul banyak suggestion method yang mana merupakan fungsi dan prosedur yang dimiliki dan dapat digunakan oleh class String. Sebenarnya ketika kita melakukan deklarasi objek String saat itu juga kita memanggil method di dalam class String yaitu method `constructor`. Method ini bertujuan untuk membentuk struktur objek string dengan melakukan assigment nilai nilai terhadap atribute yang dimiliki oleh class string seperti `value`, `ofset`, `count` dan `hash`. 

Begitupula ketika kita melakukan output terhadap nilai objek string, maka secara otomatis java akan memanggil method `to.String` milik class string.

String bersifat imutable atau tidak dapat dirubah nilainya ketika telah dideklarsikan tetapi jika kalian coba kode di bawah ini:

```Java
String str = "Hello, World!";
str = "Hello World 2";
str = "Hello World 3";
System.out.println(str);
```

Maka kode di atas tidaklah error dan nilai dari str berubah mengikuti assigment yang diberikan. Padahal pada penjelasan pertama dikatakan bahwa String bersifat imutable atau tidak dapat dirubah. Jawabannya adalah sesungguhnya perubahan nilai yang dilakukan bukanlah merubah nilai dari objek yang sebelumnya dideklarasikan tetapi Java membuat sebuah objek baru dengan nilai baru, belum percaya? mari kita buktikan dengan mencoba kode program di bawah ini.

```Java
String str1 = "Hello, World!";
String str2 = str1;

// membandingkan str1 dan str2
if (str1 == str2) {
    System.out.println("str1 dan str2 menunjuk ke objek yang sama");
} else {
    System.out.println("str1 dan str2 menunjuk ke objek yang berbeda");
}

str1 = "Hello World 2";

// membandingkan str1 dan str2 lagi setelah str1 berubah
if (str1 == str2) {
    System.out.println("str1 dan str2 menunjuk ke objek yang sama");
} else {
    System.out.println("str1 dan str2 menunjuk ke objek yang berbeda");
}

/*
Output:
str1 dan str2 menunjuk ke objek yang sama
str1 dan str2 menunjuk ke objek yang berbeda
*/
```

# Mendeklarasikan String
Untuk mendeklarasikan string maka kita dapat melakukan dengan berbagai macam cara, hal tersebut dikarenakan class string memiliki 11 constructor sehingga juga terdapat 11 cara untuk mendeklarasikan String. Adapun yang membedakannya adalah parameter yang dikirimkan kepada constructor seperi di bawah ini:
1. String(): constructor kosong yang membuat objek String kosong (tanpa karakter).
2. String(byte[]): constructor yang membuat objek String dari array byte.
3. String(byte[], Charset): constructor yang membuat objek String dari array byte dengan menggunakan set karakter tertentu.
4. String(byte[], int, int): constructor yang membuat objek String dari array byte dengan batasan indeks tertentu.
5. String(byte[], int, int, Charset): constructor yang membuat objek String dari array byte dengan batasan indeks tertentu dan menggunakan set karakter tertentu.
6. String(char[]): constructor yang membuat objek String dari array karakter.
7. String(char[], int, int): constructor yang membuat objek String dari array karakter dengan batasan indeks tertentu.
8. String(int[], int, int): constructor yang membuat objek String dari array integer.
9. String(String): constructor yang membuat objek String dari String yang sudah ada.
10. String(StringBuffer): constructor yang membuat objek String dari objek StringBuffer.
11. String(StringBuilder): constructor yang membuat objek String dari objek StringBuilder.
12. String(char[], boolean): constructor yang membuat objek String dari array karakter dengan opsi "mutable" (bisa diubah).
13. String(int[], int, int, int): constructor yang membuat objek String dari array integer dengan opsi "radix" (basis bilangan).

Tenang saja, kita tidak akan membahas seluruh constructor di atas karena saya juga malas hehe🤤🤞Mari kita coba bahas 2 saja pada kode program di bawah ini:
```Java
// Cara 1 
String str = "Hallo World";
// Cara 2
char chars[ ] = { 's', 'c', 'i', 'e', 'n', 'c', 'e' }; 
String str2 = new String(chars); 
```
Cara pertama akan memanggil constructor pada nomor 9 dan cara kedua akan memanggil constructor nomor 6 dan hasilnya akan sama aja yaitu sebuah objek string.

# String Buffer
String buffer juga merupakan salah satu class yang dimiliki oleh java yang digunakan untuk mempresentasikan serta mengoperasikan data berbentuk kumpulan character. Perbedaan antara string buffer dengan string biasa ialah string buffer tidak bersifat imutable sehingga dapat dilakukan manipulasi terhadap nilainya. Dikarenakan hal tersebut jugalah ketika kita melihat method yang digunakan terdapat method seperti `append()` dan `delete()` yang dapat digunakan untuk melakukan manipulasi nilai pada String Buffer. 

Terdapat perbedaan dalam mendeklarasikan string buffer dan string biasa. Hal tersebut dikarenakan jumlah constructor yang berbeda antara class string buffer dan string biasa, salah satu cara untuk mendeklarasikan string buffer yaitu:
```Java
StringBuffer str = new StringBuffer("Hallo World");
System.out.println(str);
```
Setelah dideklarasikan objek dari class string buffer maka kita dapat melakukan manipulasi nilai terhadap nilai string buffer tersebut dengan berbagai method yang tersedia seperti:
```Java
StringBuffer str = new StringBuffer("Hallo World");
System.out.println(str);

str.append("Apakabar?");

System.out.println(str);

str.delete(0,10);

System.out.println(str);
```
Output:
```
Hallo World
Hallo WorldApakabar?
dApakabar?
```

