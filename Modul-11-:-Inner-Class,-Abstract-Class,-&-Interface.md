# Inner Class
`Inner Class` merupakan sebuah class yang dideklarasikan di dalam class lain. Mirip dengan inheritence class inner akan mendapatkan akses terhadap class outernya atau class tempat inner class tersebut dideklarasikan termasuk atribute - atribute yang memiliki modifier private. Selain itu, dengan menggunakan inner class kita dapat menggunakan modifier `private` terhadap inner class yang mana hal ini tidak memungkinkan jika dilakukan pada outer class. Adapun untuk mendeklarasikan sebuah inner class dapat dilakukan dengan cukup sederhana yaitu seperti contoh berikut ini:

```Java
class induk{
    private int angka;
    public String Nama;

    private class anak{
        public String sekolah;
    }
}
```

Dapat dilihat pada contoh di atas kita mencoba mendeklarasikan inner clas dengan nama
