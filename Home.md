# **Tentang Data Science**

<img src = 'https://assets.kpmg/is/image/kpmg/blue-colored-data-science-illustration?scl=1' width = '400' height = '400' />

<br/>
<br/>

_Data science_ adalah sebuah bidang ilmu yang menggabungkan antara matematika dan statisika dengan ilmu komputer/pemrograman dengan tujuan yakni analisa data (data analysis) dari suatu himpunan data dari skala kecil hingga maupun besar dengan mengaplikasikan algoritma tertentu untuk tujuan menggali data (data mining) dan mendapatkan pola data serta dapat melakukan prediksi data (prediction) dengan cukup akurat yang dapat membantu dalam pengambilan keputusan dan dapat digunakan untuk membuat sistem yang cerdas (AI) yang dapat terus belajar dengan sendirinya (machine learning).

> Data science adalah bidang big data di mana bertujuan untuk memberikan data yang signifikan atas dasar ketersediaan data yang cukup banyak. Selain itu, data science pun ikut menghubungkan berbagai bidang pekerjaan dengan tujuan melakukan proses perhitungan yang bertujuan untuk menerjemahkan data untuk pengambilan, contoh dalam era industri 4.0 ini dapat digunakan pada bidang e-commerce, fraud detection dan dynamic pricing.

Dalam python data science umumnya digunakan beberapa library untuk mempermudah pekerjaan analisis dan operasi numerik atau aritmatika. Beberapa library python yang sering digunakan yaitu adalah : 
1. NumPy
2. Pandas
3. Matplotlib
4. Seaborn

Lalu untuk perbedaan dari segi fungsi diantara keempat library diatas bisa dilihat pada tabel dibawah ini.

<table>
        <thead>
            <td> Library </td>
            <td> Fungsi </td>
        <tr>
            <td> NumPy </td>
            <td> Operasi numerikal (array, trigonometri, dll) </td>
        </tr>
        <tr>
            <td> Pandas </td>
            <td> Pengolahan dan analisis data </td>
        </tr>
        <tr>
            <td> Matplotlib </td>
            <td> Penyajian dan visualisasi data </td>
        </tr>
        <tr>
            <td> Seaborn </td>
            <td> Penyajian dan visualisasi data </td>
        </tr>
    </table>

## NumPy

NumPy merupakan singkatan dari Numerical Python. NumPy merupakan salah satu library Python yang berfungsi untuk proses komputasi numerik. NumPy memiliki kemampuan untuk membuat objek N-dimensi array. Array merupakan sekumpulan variabel yang memiliki tipe data yang sama. Kelebihan dari NumPy Array adalah dapat memudahkan operasi komputasi pada data, cocok untuk melakukan akses secara acak, dan elemen array merupakan sebuah nilai yang independen sehingga penyimpanannya dianggap sangat efisien. Berikut ini adaalah beberapa fungsi dan operasi yang dapat dilakukan NumPy

Untuk cara instalasi NumPy dengan cara piping adalah sebagai berikut 

`pip install numpy`

Lalu untuk meng-import library tersebut cukup dengan menulis script seperti dibawah ini

`import numpy`

## Pandas

Pandas adalah sebuah librari berlisensi BSD dan open source yang menyediakan struktur data dan analisis data yang mudah digunakan dan berkinerja tinggi untuk bahasa pemrograman Python. Dengan kata lain, Pandas adalah library analisis data yang memiliki struktur data yang diperlukan untuk membersihkan data mentah ke dalam sebuah bentuk yang cocok untuk analisis (yaitu tabel). Pandas melakukan tugas penting seperti menyelaraskan data untuk perbandingan dan penggabungan set data, penanganan data yang hilang, dll, itu telah menjadi sebuah librari de facto untuk pemrosesan data tingkat tinggi dalam Python (yaitu statistik). Pandas pada mulanya didesain untuk menangani data finansial, dikarenakan altenatif umum adalah menggunakan spreadsheet (misalnya Microsoft Excel).

Struktur data dasar pandas dinamakan DataFrame, yaitu sebuah koleksi kolom berurutan dengan nama dan jenis, dengan demikian merupakan sebuah tabel yang tampak seperti database dimana sebuah baris tunggal mewakili sebuah contoh tunggal dan kolom mewakili atribut tertentu. Harus dicatat di sini bahwa elemen dalam berbagai kolom mungkin berapa jenis yang berbeda.

> Dengan adanya fitur dataframe memudahkan untuk membaca sebuah file dan menjadikannya table, kita juga dapat mengolah suatu data dengan menggunakan operasi seperti join, distinct, group by, agregasi, dan teknik lainnya yang terdapat pada SQL. Banyak format file yang dapat dibaca menggunakan Pandas, seperti file .txt, .csv, .tsv dan lainnya.

Untuk cara instalasi Pandas dengan cara piping adalah sebagai berikut 

`pip install pandas`

Lalu untuk meng-import library tersebut cukup dengan menulis script seperti dibawah ini

`import pandas`

## Matplotlib

Matplotlib adalah librari plotting 2D Python yang menghasilkan gambar publikasi bermutu di dalam berbagai format hardcopy dan lingkungan interaktif sepanjang platform. matplotlib dapat digunakan di dalam script Python, shell Python dan ipython, server aplikasi web, dan GUI toolkit. matplotlib mencoba untuk membuat hal mudah menjadi lebih mudah dan hal sulit menjadi mungkin. Kamu dapat membuat plot, histogram, power spectra, grafik batang, grafik error, scatterplot, dll, hanya dengan beberapa baris code.

Untuk cara instalasi Matplotlib dengan cara piping adalah sebagai berikut 

`pip install matplotlib`

Lalu untuk meng-import library tersebut cukup dengan menulis script seperti dibawah ini

`import matplotlib` atau jika hanya digunakan untuk plotting sederhana bisa dengan cara seperti ini `from matplotlib import pyplot`


## Seaborn

Seaborn merupakan pustaka visualisasi data pada lingkungan Python bersifat sumber terbuka yang berlisensi BSD dan dibangun di atas pustaka matplotlib. Seaborn akan mempermudah kita sebagai analis data untuk memproduksi visualisasi yang indah tanpa kostumisasi rumit seperti yang kita hadapi pada matplotlib.

> Plot - plot rumit yang sukar dikerjakan oleh para analis data pemula dalam matplotlib dapat dengan mudah dikerjakan dalam seaborn. Bahkan terkadang dapat ddikerjakan dengan menggunakan satu baris perintah saja

Untuk cara instalasi Seaborn dengan cara piping adalah sebagai berikut 

`pip install seaborn`

Lalu untuk meng-import library tersebut cukup dengan menulis script seperti dibawah ini

`import seaborn`


