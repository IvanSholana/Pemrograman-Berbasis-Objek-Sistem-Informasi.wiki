# Inheritence
`Intheritence` atau pewarisan merupakan konsep menurunkan sifat dari induk ke anaknya. Dalam OOP, penurunan/pewarisan sifat tersebut dilakukan dalam hal menurunkan isi dari suatu class seperti atribute dan method. Tujuan dari konsep inheritence ini adalah untuk mengurangi redudansi dalam penulisan atribut dan method jika suatu class memiliki atribut dan method yang sama dengan class lain. Dalam `inheritence` class yang menurunkan sifatnya disebut `Parent Class/SuperClass` sedangkan yang menerima pewarisan disebut `Child Class/SubClass`.

Contoh dari pewarisan adalah:
1. Class mobil merupakan turunan dari class kendaraan.
2. Class ikan merupakan turunan dari class hewan.
3. Class manajer merupakan turunan dari class pegawai.

Untuk mengimplementasikan konsep turunan tersebut dapat dilakukan dengan menggunakan sintaks berikut:
```Java
class ParentClass { statement };
class ChildClass extends ParentClass { statement };
```
Selain mewariskan sifat dari induk ke turunannya, di dalam inheritence juga dapat melakukan modifikasi terdapat struktur turunannya sehingga turunannya dapat memiliki struktur tambahan atau struktur induk yang dimodifikasi yang hal tersebut disebut dengan `overidding` seperti contoh ilustrasi di bawah ini:

![image](https://github.com/IvanSholana/Pemrograman-Berbasis-Objek-Sistem-Informasi/assets/94579033/9a4e52f7-8f22-4462-9442-e26702360245)

Pada gambar di atas terdapat class dengan nama Animal, isi dari class tersebut kemudian diwariskan kepada class lain yaitu `Dog` dan `Lion` yang mana Dog dan Lion merupakan bentuk perluasan dari animal dalam hal spesiesnya. Kemudian dapat dilihat pada class Dog dan Lion juga terdapat atributdan method yang tidak dimiliki oleh class Animal, hal tersebut merupakan bentuk perluasan dari class animal yang mana perluasan tersebut menyesuaikan dengan kebutuhan sub classnya.

Berikut merupakan penerapan inheritence : 
``````Java
package PackageSatu;

class Animal {
    String Species;
    Animal(String Species){
        this.Species = Species;
    }
}

class Goat extends Animal{
    Goat(String Species){
        super(Species);
    }
    void EatVegetable(){
        System.out.println(Species + "Eat Vegetable");
    }
}

class Lion extends Animal{
    Lion(String Species){
        super(Species);
    }
    void EatMeat(){
        System.out.println(Species + "Eat Meat");
    }
}
``````
Untuk menerapkan inheritence perlu dituliskan : 
``````Java
class subClass extends superClass{
      Statement;
}
``````
Dengan menggunakan kode program di atas, maka seluruh isi dari superClass juga akan menjadi milik subClass. Kemudian juga terdapat perluasan pad method, yang mana pada class goat terdapat perluasan method dengan nama **EatVagatable** dan pada class lion berupa **EatMeat**. Kedua method tersebut tidak dimiliki oleh superclassnya.

Selain itu pada kode program di atas, juga terdapat keyword `super`. Keyword `super` digunakan ketika melakukan overidding terhadap suatu method, tetapi masih ingin menggunakan bentuk dari method milik parentnya sehingga pada prosess overidding tidak diperlukan penulisan ulang di dalam method subclassnya. 
``````Java
class Lion extends Animal{
    Lion(String Species){
        super(Species);
    }
    void EatMeat(){
        System.out.println(Species + "Eat Meat");
    }
}
``````
Pada kode program di atas terdapat `super(Species)` maksud hal tersebut adalah subclass ingin menjalankan kode program yang sama dengan superclassnya. Pada kode program di atas, `super(Species)` merujuk pada 
``````Java
class Animal {
    String Species;
    Animal(String Species){
        this.Species = Species;
    }
}
``````