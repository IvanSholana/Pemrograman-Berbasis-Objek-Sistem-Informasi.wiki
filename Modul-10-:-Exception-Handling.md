# Definisi Exception Handling
Di dalam sebuah pemrograman terdapat beberapa macam error tetapi secara garis besar error tersebut terbagi menjadi dua yaitu error ketika `compile time` dan error ketika `run time`. Error ketika `compile time` sering terjadi karena kesalahan sintaksis sehingga menimbulkan error ketika dieksekusi tetapi error ketika `run time` adalah error yang terjadi ketika program telah berjalan. Error ini umumnya terjadi karena hasil pemrosesan input oleh user yang terjadi saat `run time` sehingga tidak diketahui ketika `compile time`. 

Error yang terjadi ketika `run time` dan berasal dari input user dapat kita cegah atau atasi menggunakan `Exception Handling`. Oleh karena itu secara definisi umum, `exception handling` adalah mekanisme dalam pemrograman untuk menangani kesalahan atau error yang terjadi saat program dijalankan. Ambil contoh adalah kode program di bawah ini:
```Java
import java.util.Scanner;

public class exception {
    public static void main(String[] args) {
        Scanner inputan = new Scanner(System.in);
        int x = inputan.nextInt();
        int y = inputan.nextInt();
        System.out.println(x / y);
    }
}
```
Kode program di atas akan menjalankan operasi pembagian dua buah angka tetapi coba ingat kembali, apakah diperbolehkan suatu angka dibagi dengan 0?  Yups, pembagian dengan 0 tidak diizinkan di dalam matematika. Namun, bagaimana jika user melakukan input ke dalam variabel y dengan nilai 0? apa yang terjadi pada program? Perhatikan output di bawah ini:
```
Exception in thread "main" java.lang.ArithmeticException: / by zero
	at exception.main(exception.java:8)
```
Output di atas merupakan output yang diberikan oleh program ketika nilai variabel y diinputkan dengan nilai 0. Bersamaan dengan output itu, program tersebut berhenti berjalan. Oleh karena itu, dengan menggunakan `exception handling` kita dapat mengatasi permasalahan tersebut sehingga program tidak berhenti saat bertemu dengan error yang demikian. 
## Try-Catch
Contoh error di atas tadi dapat kita atasi menggunakan `try-catch`. Dengan menggunakan `try-catch` maka error yang sebelumnya menyebabkan program berhenti. Contoh penggunannya adalah sebagai berikut:
```Java
import java.util.Scanner;

public class exception {
    public static void main(String[] args) throws ArithmeticException {
        try {
            System.out.println(1 / 0);
        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
        System.out.println("hello world");
    }
}
```
Dengan menggunakan kode di atas output yang akan dihasilkan sebagai berikut:
```
/ by zero
hello world
```
Dapat dilihat pada contoh di atas bahwa output `hello world` akan dioutputkan meskipun terjadi error pada bagian sebelumnya. Hal tersebut menandakan bahwa program tetap berjalan meskipun terjadi error. Hal tersebutlah yang disebut dengan `Exception Handling`. 
## Finally
`Finally` merupakan keyword yang dapat kita gunakan untuk menjalankan 