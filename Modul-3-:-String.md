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
1. String(byte[] bytes): Membuat sebuah objek String dari sebuah array byte dengan pengkodean karakter default.
2. String(byte[] bytes, Charset charset): Membuat sebuah objek String dari sebuah array byte dengan pengkodean karakter yang ditentukan oleh objek Charset.
3. String(byte[] bytes, int offset, int length): Membuat sebuah objek String dari sebagian array byte dengan panjang tertentu, dengan pengkodean karakter default.
4. String(byte[] bytes, int offset, int length, Charset charset): Membuat sebuah objek String dari sebagian array byte dengan panjang tertentu, dengan pengkodean karakter yang ditentukan oleh objek Charset.
5. String(char[] value): Membuat sebuah objek String dari sebuah array karakter.
6. String(char[] value, int offset, int count): Membuat sebuah objek String dari sebagian array karakter dengan panjang tertentu.
7. String(int[] codePoints, int offset, int count): Membuat sebuah objek String dari sebagian array titik kode dengan panjang tertentu.
8. String(String original): Membuat sebuah objek String yang merupakan salinan dari sebuah String yang ada.
9. String(StringBuffer buffer): Membuat sebuah objek String dari sebuah objek StringBuffer.
10. String(StringBuilder builder): Membuat sebuah objek String dari sebuah objek StringBuilder
11. String(): Membuat sebuah objek String kosong.

Tenang saja, kita tidak akan membahas seluruh constructor di atas karena saya juga malas hehe🤤🤞Mari kita coba bahas 2 saja pada kode program di bawah ini:
```Java
// Cara 1 
String str = "Hallo World";
// Cara 2
char chars[ ] = { 's', 'c', 'i', 'e', 'n', 'c', 'e' }; 
String str2 = new String(chars); 
```
Cara pertama akan memanggil constructor pada nomor 8 dan cara kedua akan memanggil constructor nomor 5 dan hasilnya akan sama aja yaitu sebuah objek string.

# String Buffer

