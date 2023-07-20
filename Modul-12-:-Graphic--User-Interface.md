# Graphic User Interface
GUI (Graphical User Interface) di Java adalah antarmuka pengguna yang interaktif dan berbasis grafis untuk aplikasi Java. GUI memungkinkan pengguna untuk berinteraksi dengan aplikasi melalui elemen-elemen visual seperti tombol, label, gambar, kotak teks, daftar, tabel, dan lainnya. Java menyediakan dukungan penuh untuk pembuatan GUI melalui `Java Swing`.

`Java Swing` sendiri merupakan sebuah library untuk pembuatan antarmuka pengguna (Graphical User Interface/GUI) dalam aplikasi Java. Java Swing menyediakan berbagai komponen GUI yang kaya dan beragam, seperti JFrame, JButton, JLabel, JCheckBox, JTextField, JTable, JList, dan banyak lagi.

# Membuat Frame dengan Jframe
`JFrame` adalah sebuah kelas dalam Java yang termasuk dalam paket `javax.swing`. Lebih tepatnya, JFrame adalah kelas utama untuk membuat jendela (window) dalam pembuatan aplikasi GUI menggunakan Java Swing. Adapun sebagai class Jframe artinya dapat dideklarasikan objeknya serta memiliki method dan atribute untuk membentuk objek `frame/window/jendela` yang kita inginkan. Adapun untuk menyusun atribute - atribute milik frame akan dilakukan melalui method setter dari `Jframe` seperti : setTitle, setDefaultCloseOperation, setResizable, setSize, setVisible. Perhatikan contoh berikut:

```Java
class Frame{
    JFrame frame = new JFrame(); // Deklarasi objek frame
    Frame(){
        frame.setTitle("Pertemuan Terakhir"); // Memberikan nama frame
        frame.setSize(500,500); // Mengatur ukuran frame
        frame.setResizable(false); // Mengatur ukuran frame dapat dirubah atau tidak
        frame.setLayout(null); // Mengatur frame (Default BorderLayout)
        frame.setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE); // Mengatur aksi ketika frame diexit
        frame.setVisible(true); // Mengatur apakah frame ditampilkan atau tidak
    }
}
```

Adapun hasil output dari kode di atas adalah sebagai berikut:

![image](https://github.com/IvanSholana/Pemrograman-Berbasis-Objek-Sistem-Informasi/assets/94579033/54ab604b-0874-4097-95ce-7f42e1a8c018)

# Membuat Container dengan JPanel
`JPanel` adalah kelas dalam `Java Swing` yang merupakan salah satu komponen GUI untuk membungkus atau mengelompokkan komponen-komponen GUI lainnya dalam satu area yang dapat diatur tampilannya. `JPanel` berfungsi sebagai wadah atau container untuk menampung dan mengatur komponen-komponen GUI seperti tombol, label, kotak teks, dan komponen lainnya.

```Java
class Panel{
    JPanel panel = new JPanel();
    Panel(){
        panel.setBackground(Color.RED); // Mengatur warna container
        panel.setBounds(0,0,250,250);   // Mengatur posisi x dan y container serta panjang dan lebar container
    }
}
```

Dalam kode di atas kita akan membuat sebuah container dengan warna, posisi, dan ukuran yang sudah dijelaskan di atas. Container tersebut nantinya akan diisikan konten - konten dari `Jlabel` aplikasi. Adapun untuk ditampilkan diframe maka Panel tersebut haruslah diinputkan ke dalam objek frame dengan cara sebagai berikut:

```Java
frame.add(panel);
```

Adapun hasil dari penggabungan panel dan frame akan seperti tampilan berikut ini:

![image](https://github.com/IvanSholana/Pemrograman-Berbasis-Objek-Sistem-Informasi/assets/94579033/87982f03-5a4f-49a6-aea0-28bcd2cc5629)

## Membuat Konten dengan JLabel
`JLabel` adalah salah satu komponen GUI (Graphical User Interface) dalam Java Swing yang digunakan untuk menampilkan teks atau gambar secara statis di dalam antarmuka pengguna. Komponen ini berfungsi sebagai label atau keterangan yang memberikan informasi tambahan tentang elemen-elemen lain dalam antarmuka pengguna. Adapun untuk membuat label dengan JLabel adalah sebagai berikut:

```Java
class Label{
    JLabel label = new JLabel();
    Label(){
        label.setText("Hi SI - 05 - 02"); // Melakukan pemberian text pada label
    }
}
```

Adapun untuk menampilkannya ke dalam aplikasi kita dapat meletakkannya di dalam panel atau framenya secara langsung dengan method `add`. Adapun jika kita meletakkan label di dalam panel di kode program sebelumnya hasilnya akan menjadi seperti berikut:

![image](https://github.com/IvanSholana/Pemrograman-Berbasis-Objek-Sistem-Informasi/assets/94579033/4e04512d-3ec5-410b-a346-f87f6fb5ad26)

