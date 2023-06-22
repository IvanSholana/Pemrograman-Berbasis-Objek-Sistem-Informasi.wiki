# Definisi Polymorphism
Polymorphism adalah sebuah konsep di dalam pemrograman berbasis objek yang berasal dari dua kata yaitu _poly_ yang berarti `banyak` dan _morphism_ yang berarti `bentuk`. Jika kita definisikan dari dua kata tersebut maka polymorphism merupakan sebuah konsep mengenai fleksibelitas dari bentuk atau tipe object. Fleksibelitas disini adalah kemampuan object class turunan untuk menjadi atau dianggap menjadi class parentnya. 

![image](https://github.com/IvanSholana/Pemrograman-Berbasis-Objek-Sistem-Informasi/assets/94579033/312391a1-2850-4b42-9350-80690f051dda)

`Polymorphism` sangat berkaitan dengan overloading dan overidding yang telah dijelaskan pada pertemuan sebelumnya.

Masih bingung?

![calculating-puzzled](https://github.com/IvanSholana/Pemrograman-Berbasis-Objek-Sistem-Informasi/assets/94579033/6f6780bb-3683-40ed-ad28-4ffe3ab72d20)

Jika masih bingung maka mari kita perhatikan kode program di bawah ini:

```Java
class animal{
    public void suara(){
        System.out.println("brrrrr");
    }
}

class ayam extends animal{
    public void suara(){
        System.out.println("kukuruyuk");
    }
}

class buaya extends animal{
    public void suara(){
        System.out.println("aku kalau ngechat kamu ada yang marah ga?");
    }
}

public class Polymorphsm {
    public static void main(String[] args) {

        ayam ayam_1 = new ayam();
        buaya buaya_1 = new buaya();

        animal[] kandang = {ayam_1,buaya_1};
        kandang[0].suara();
        kandang[1].suara();
    }
}

```
Pada contoh di atas dapat dilihat terdapat sebuah class parent dengan dua buah class childnya. Kemudian pada bagian main terdapat sebuah array dengan tipe data animal yang menampung object dari class ayam dan buaya. 

Sebagaimana kita ketahui sebuah array hanya dapat menyimpan data dengan tipe data yang sama saja tetapi kenapa pada kasus di atas array dengan tipe data animal dapat menyimpan data dengan tipe data ayam dan data dengan tipe data buaya sekaligus? Nah, hal tersebutlah yang disebut dengan polymorphism. Dengan polymorphism sebuah object terurama object dari class turunan atau child memiliki beberapa bentuk sekaligus. Pada contoh di atas object ayam_1 selain dia memiliki bentuk ayam dia juga memiliki bentuk animal, begitu pula dengan buaya_1 sehingga kemampuan tersebut yang disebut dengan polymorphism atau banyak bentuk.

![mind-blow-galaxy](https://github.com/IvanSholana/Pemrograman-Berbasis-Objek-Sistem-Informasi/assets/94579033/c79b537a-09f5-45d1-955f-80209947006d)

# Jenis - Jenis Polymorphism

