# Percabangan IF-Else

Dalam sebuah pemrograman terdapat sebuah kemampuan untuk mengatur jalannya sebuah pemrograman yang disebut dengan **Control Flow**. Salah satu dari **Control Flow** adalah mengatur jalannya sebuah program berdasarkan kondisi yang terjadi atau kondisi yang terpenuhi. Untuk melakukan Control Flow tersebut maka digunakan `If-Else`. 

![](https://static.javatpoint.com/cpages/images/elseifladder.png)

If-Else atau biasa disebut percabangan merupakan control flow yang terdapat di bahasa pemrograman termasuk Java. Dengan menggunakan If-Else maka alur program dapat diatur dan disesuaikan untuk melakukan sebuah statement berdasarkan kondisi yang terpenuhi sehingga jika tidak terdapat kondisi else, maka program tersebut tidak akan mengoutputkan apa - apa. Adapun untuk menggunakan If-Else pada Java sebenarnya tidak terlalu berbeda dengan If-Else pada python dengan syntax pada Java adalah sebagai berikut:
```Java
if (condition) {
  // Statement yang akan dieksekusi jika if bernilai true
} else {
  // Statement yang akan dieksekusi jika if bernilai false
}
```
Condition pada percabangan if berisi sebuah atau beberapa operasi dari kombinasi relational dan logical expression yang menghasilkan nilai boolean true atau false. Kemudian, else adalah flow yang akan dipilih ketika kondisi if tidak terpenuhi atau menghasilkan nilai false. 
Contoh Kode Program If-else pada Java:
```Java
import java.util.Scanner;

public class Percabangan {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.println("Masukkan angka : ");
        int a = input.nextInt();
        if(a == 0){
            System.out.println("ini angka 0");
        }else{
            System.out.println("ini angka bukan 0");
        }
    }
}
```
Pada contoh di atas condition yang ditetapkan untuk mengahasilkan nilai true adalah `a == 0`. Pada kondisi tersebut terdapat relational operator, yang mana terdiri dari:
|Relational Operator|Sifat|
|--------|-----|
| ==     | sama dengan |
| > | lebih dari |
| >= | lebih dari sama dengan |
| < | kurang dari |
| <= | kurang dari sama dengan  |

Kemudian condition pada if juga tidak terbatas hanya satu saja, kita dapat menambahkan sebanyak apapun kondisi yang diinginkan dengan mengkombinasikan setiap kondisi dengan logical operator yang terdiri dari:

1. `And (&&)`  : Bernilai true jika semua kondisi terpenuhi
2. `Or (||)`    : Bernilai true jika salah satu kondisi terpenuhi
3. `Not (!)`    : Membalikkan suatu nilai kondisi, jika true maka false dan sebaliknya 
Contoh kode program:
```Java
import java.util.Scanner;

public class Percabangan {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.println("Masukkan angka : ");
        int a = input.nextInt();
        if(a > 0 && a < 10){
            System.out.println("ini angka satuan");
        }else{
            System.out.println("ini bukan angka satuan);
        }
    }
}
```
Pada contoh di atas terdapat dua kondisi pada if yaitu `a > 0` dan `a < 10` yang mana keduanya harus bernilai true sehingga if akan bernilai true.
## Percabangan Else - If
Selain IF dan Else juga terdapat `Else - If`. Dengan menggunakan else if dimungkinkan terdapat lebih dari 2 percabangan dengan setiap percabangannya memiliki kondisinya masing masing. Untuk menggunakan else if dapat digunakan struktur sebagai berikut:
```Java
if (condition) {
  // Statement
}else if (condition) {
  // Statement 
}else {
  // Statement
}
```
Program akan melakukan pengecekan dari atas, jika if tidak terpenuhi maka akan dilanjutkan pengecekan terhadap else if dan jika else if bernilai true maka statement milik else if akan dieksekusi tetapi jika tidak maka else akan dieksekusi. Adapun contoh penerapannya adalah sebagai berikut:
```Java
import java.util.Scanner;

public class Percabangan {
    public static void main(String[] args) {
       Scanner input = new Scanner(System.in);
       int a = input.nextInt();
       if(a > 0 && a < 5){
           System.out.println("a kurang dari 5");
       }else if(a > 5 && a < 10){
           System.out.println("a lebih dari 5");
       }else{
           System.out.println("a kurang dari 0 atau lebih dari 10");
       }
    }
}
```
## Switch Case 