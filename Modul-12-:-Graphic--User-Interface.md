# Graphic User Interface
GUI (Graphical User Interface) di Java adalah antarmuka pengguna yang interaktif dan berbasis grafis untuk aplikasi Java. GUI memungkinkan pengguna untuk berinteraksi dengan aplikasi melalui elemen-elemen visual seperti tombol, label, gambar, kotak teks, daftar, tabel, dan lainnya. Java menyediakan dukungan penuh untuk pembuatan GUI melalui `Java Swing`.

`Java Swing` sendiri merupakan sebuah library untuk pembuatan antarmuka pengguna (Graphical User Interface/GUI) dalam aplikasi Java. Java Swing menyediakan berbagai komponen GUI yang kaya dan beragam, seperti JFrame, JButton, JLabel, JCheckBox, JTextField, JTable, JList, dan banyak lagi.

# Membuat Frame dengan Jframe
`JFrame` adalah sebuah kelas dalam Java yang termasuk dalam paket `javax.swing`. Lebih tepatnya, JFrame adalah kelas utama untuk membuat jendela (window) dalam pembuatan aplikasi GUI menggunakan Java Swing. Adapun sebagai class Jframe artinya dapat dideklarasikan objeknya serta memiliki method dan atribute untuk membentuk objek `frame/window/jendela` yang kita inginkan. Adapun untuk menyusun atribute - atribute milik frame akan dilakukan melalui method setter dari `Jframe` seperti : setTitle, setDefaultCloseOperation, setResizable, setSize, setVisible. Perhatikan contoh berikut:

```Java
class frame{
    frame(){
        JFrame frame = new JFrame(); // Deklarasi objek frame (Window)
        frame.setTitle("Praktikum Terakhir"); // Memberikan nama window
        frame.setSize(500,500); // Mengatur nilai lebar dan tinggi Window
        frame.setResizable(false); // Mengatur apakah ukuran window dapat diubah atau tidak
        frame.setVisible(true); // Mengatur apakah window ditampilkan atau tidak
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE); // Mengatur aksi window setelah diclose
    }
}
```

Adapun hasil output dari kode di atas adalah sebagai berikut:

![image](https://github.com/IvanSholana/Pemrograman-Berbasis-Objek-Sistem-Informasi/assets/94579033/54ab604b-0874-4097-95ce-7f42e1a8c018)
