# **Chapter 01: Introduction to Algorithms**

## **Introduction**

Algoritma adalah sekumpulan instruksi untuk menyelesaikan suatu tugas tertentu, dalam pembelajaran kali ini algoritma yang digunakan adalah Simple Search & Binary Search

### **Binary Search**

Ketika disuruh untuk mencari kata dalam kamus, dan kata tersebut berawalan dengan huruf K, bisa saja mencari memulai mencari kata dari halaman awal dan terus membalikan halaman sampai mendapatkan kata berawalan K, tapi kemungkinan besar banyak yang akan mencari kata dengan awalan K itu dengan cara memulai dari halaman tengah, karena diketahui bahwa K itu berada di tengah-tengah halaman kamus.

Kasus pencarian kata ini, bisa disebut sebagai _search problem_. Salah satu solusinya adalah _binary search_. Binary search ini adalah suatu algoritma yang menerima input berupa suatu list yang berisi sejumlah elemen yang terurut. Untuk kasus kali ini berupa kata-kata yang terurut secara alfabet. Nah, ketika binary search menemukan kata-kata tersebut maka binary search akan mengembalikan posisi dimana kata-kata tersebut, kalau tidak maka akan mengembalikan NULL.

**Simpe Search Way**

Simple search adalah proses pencarian yang dilakukan dengan cara melakukan pemrosesan dari awal hingga batas akhir. Salah satu contohnya adalah ketika disuruh untuk menebak angka dari 1 sampai 100, ia akan memulai dari angka 1 dan terus menuju angka 100. Apabila angkanya adalah 99, maka ini membutuhkan penebakkan sebanyak 99 kali

**Binary Performance**

![image](https://github.com/adisann/Rangkuman-Algoritma-Struktur-Data/assets/153612481/5b23b00a-5668-4e18-ad91-3359eb68322b)

Performa dari binary search ini terlihat ketika mencari kata dari ribuan kata lainnya, contohnya saja ketika melakukan pencarian di 240.000 kata, kalau menggunakan simple search, maka kondisi terburuknya ketika kata yang dicari berada di urutan 240.000 kita memerlukan 240.000 tahapan. Berbeda dengan binary search, dimana kita bisa terus menerus membagi 2 di setiap tahapannya, sehingga hanya membutuhkan 18 tahapan di kondisi terburuknya. Dimana artinya ketika menggunakan simple search membutuhkan n langkah, sedangkan ketika menggunakan binary search membutuhkan log2 n langkah ketika kondisi terburuknya.
 
### **Logaritma**

Logaritma adalah kebalikan dari perpangkatan

![image](https://github.com/adisann/Rangkuman-Algoritma-Struktur-Data/assets/153612481/466429ff-cffe-49c9-87c4-955c2c84f5bf)
 
Dimana bisa dilihat ketika 10 pangkat 2 sama dengan 100, kemudian log basis 10 dari 100 adalah 2. Nah, dalam Big O Notation, ketika menyebutkan log, yang dimaksud disini adalah log dengan basis 2. Jadi, bisa dikatakan ketika memiliki 8 nomor (n = 8), ketika menggunakan simple search membutuhkan 8 tahapan, sedangkan binary search membutuhkan 3 tahapan saya (log2 8). Catatan pentingnya adalah binary search bisa digunakan ketika list sudah berurutan
Binary Search in Python
Kode dalam python ini menggunakan list, dimana kita bisa menyimpan kumpulan elemen menggunakan tipe data list. List diberikan penomoran yang dimulai dari 0 (kotak pertama berposisi di 0, yang kedua berposisi di 1, yang ketiga di 2, dan seterusnya.
Fungsi binary_search membutuhkan parameter yaitu list yang sudah berurutan dan sebuah item. Ketika item-nya ada, ia akan mengembalikan posisi dari item tersebut. Setiap tahapan pencarian, perlu untuk memantau proses pencarian dari list-nya.
Index yang paling awal disebut low index, yang paling akhir disebut high index.
 
```python
lists = [1,2,3,4]

low = 0
high = len(lists)-1
```

![image](https://github.com/adisann/Rangkuman-Algoritma-Struktur-Data/assets/153612481/c2befcca-c012-4b3d-872a-82e7404a5663)

```python
mid = (low+high)/2
guess = list[mid]
```

Setelah mengetahui nilai awal, dan akhir, sekarang mendeklarasikan nilai tengah, dan menebak list dengan posisi di tengah. Kemudian, apabila guess bersifat terlalu rendah, kita perlu mengubah nilai low secara langsung:

```python
if guess < item:
 low = mid+1
```
Nah, apabila guess terlalu tinggi, maka kita akan menyetel high dengan tebakkan kita:

```python
if guess > item:
 high = mid-1
```

<img width="211" alt="image" src="https://github.com/adisann/Rangkuman-Algoritma-Struktur-Data/assets/153612481/3a5a237d-bccf-48f5-b460-4686f6792c5d">

Penerapan kodenya

```python
def binary_search(lists,item):
  low = 0
  high = len(lists)-1

  while low<=high:
    mid = int((low+high)/2)
    guess = lists[mid]

    if guess == item:
      return mid
    elif guess < item:
      low = mid+1
    else:
      high = mid-1
  return None

  my_list = [1,3,5,7,9]
  print(binary_search(my_list,3))

```
### Running Time
 Secara umum kita sering ingin memilih algoritma yang paling efisien, baik ketika ingin mengoptimalkan waktu maupun panjang dari kode. Nah, berapa banyak waktu sih yang bisa disimpan ketika pake binary search?

Sebelumnya perlu tau dulu beberapa istilah dalam running time. 

* Linear Time -> Ketika nomor maksimal menebak itu sama dengan ukuran dari list kita

* Logarithmic time -> Ketika nomor maksimal menebak itu perlu log n dari ukuran list kita

Nah, binary search ini berjalan di logarithmic time atau log time. Ini dia perbandingan dari berapa waktu yang dibutuhkan dari simple search dan binary search

<img width="328" alt="image" src="https://github.com/adisann/Rangkuman-Algoritma-Struktur-Data/assets/153612481/87e71cf0-bf36-4838-93af-21c49ad9a669">

**Big O Notation**

Big O Notation adalah sebuah notasi yang khusus untuk memberitahu seberapa cepat algoritma berjalan. Tujuan dari mengetahui hal ini adalah agar kita bisa membandingkan kode mana yang lebih efisien ketika membutuhkan referensi kode untuk bekerja.

**Algorithm running times grow at different rates**

Sebagai gambaran, ada seorang bernama Bob, ia ingin mencari tempat mendarat dengan cepat menggunakan kode, dan juga ingin agar kodenya aman. Ketika ada list dengan isi 100 elemen, binary search bisa menyelesaikannya hanya dengan 7 tahapan, sedangkan simple search menyelesaikannya dengan 100 tahapan. Terlihat binary search 15 kali lebih cepat daripada simple search. Apabila membutuhkan waktu 30ms, maka untuk simple search membutuhkan waktu 350ms. 

Ketika dihadapkan list dengan 1.000.000 elemen, ia tetap memilih menggunakan simple search dengan anggapan waktu yang dibutuhkannya tidak berbeda jauh. Ternyata pertumbuhan dari simple search itu tidak sebanding dengan binary search. Binary search, semakin tinggi datanya, ia juga tetap efisien, berbeda dengan simple search. Berikut ilustrasinya:

<img width="515" alt="image" src="https://github.com/adisann/Rangkuman-Algoritma-Struktur-Data/assets/153612481/a7a4a730-aa19-4de9-9e91-8b9de0e9b5e5">

Karena itulah kita membutuhkan pemahaman mengenai Big O Notation agar mengetahui kode mana yang sekiranya sesuai dengan kemauan kita.

**Big O Notation Explained**

Big O Notation memberikan infomari mengenai seberapa cepat sebuah algoritma. Namun, Big O Notation tidak memberitahu mengenai butuh berapa waktu, melainkan memberitahu seberapa cepat algoritma ini pertumbuh.

Contohnya binary search membutuhkan log n untuk mengecek sebuah list dengan ukuran n, jadi secara simbol dituliskan O(log n). Berikut penulisan Big O Notation secara umum:

<img width="293" alt="image" src="https://github.com/adisann/Rangkuman-Algoritma-Struktur-Data/assets/153612481/b248ef5a-a6bb-40af-9994-56840afb0013">

Seperti yang terlihat di atas, ini dikatakan Big O Notation karena diawali dengan "O" besar diawal nomor operasionya.

**Visualizing different Big O run times (another simple case study)**

Contohnya apabila kita diminta untuk menggambar sebuah kotak dengan ukuran 16, algoritma mana yang bisa digunakan?

**Algorithm 1**

Menggambar 16 kotak dengan cara satu persatu, yang artinya Big O notation-nya berupa O(n) karena harus menggambar kotak sebanyak jumlahnya secara satu persatu

<img width="521" alt="image" src="https://github.com/adisann/Rangkuman-Algoritma-Struktur-Data/assets/153612481/aafe64c5-8860-4b21-83ae-ab7351b5d405">

**Algorithm 2**

Melipat kertas, dengan satu kali lipatan berarti 1 operasi.

<img width="280" alt="image" src="https://github.com/adisann/Rangkuman-Algoritma-Struktur-Data/assets/153612481/c851fd7e-4768-4d93-afaf-fe7217f02c02">

Lipat kertas secara terus menerus, setelah melipat sebanyak 4 kali, maka akan mendapatkan grid yang dibutuhkan.

<img width="280" alt="image" src="https://github.com/adisann/Rangkuman-Algoritma-Struktur-Data/assets/153612481/074782ad-d6b9-4818-aafd-7424ccae4f6e">

Nah, dalam melipat kertas ini setiap melipat akan dua kali lipat dari jumlah kotak sebelumnya. Running times untuk algoritma ini adalah O(log n).


**Big O establishes a worst-case run time**

Misalnya mengimplementasikan pada buku telfon, diketahui simple search membutuhkan O(n) run time, dimana kasus terburuk kita perlu mengecek satu persatu halaman buku telfon. Namun, ternyata orang yang kita cari (misalnya Adit) itu berada di halaman pertama, jadi tidak perlu mengecek secara satu persatu lagi karena langsung ketemu diawal. Simple search untuk pencarian Adit ini tetap dinotasikan O(n) time, walaupun Adit ditemukan pada 1 kali. Nah, Big O notation ini adalah kasus terburuk ketika kode tersebut digunakan, jadi walaupun ia langsung menemukannya dalam sekali percobaan, Big O notation tidak akan berubah.

**Some common Big O run times**

Berikut 5 Big O yang sering ditemukan diurutkan dari tercepat ke terlambat:

*O(log n), yang disebut juga log time. Contoh: binary search

*O(n), yang disebut juga linear time. Contoh: simple search

*O(n*log n). Contoh: algoritma untuk menyortir dengan cepat, seperti quicksort

*O(n^2). Contohnya: algoritma menyortir dengan lambar, seperti selection sort

*O(n!). Contohnya: algoritma untuk menyortir dengan sangat lambat, seperti seorang penjual keliling.

Berikut perbandingan run times dari kelima Big O notationnya agar mengetahui gambaran sederhana dari Big O notation

<img width="641" alt="image" src="https://github.com/adisann/Rangkuman-Algoritma-Struktur-Data/assets/153612481/4ef387a4-c0fb-40ed-9293-597263b319bd">

**Big O Notation (recap)**

Kecepatan algoritma tidak diukur dari satuan detik, melainkan diukur dari pertumbuhan nomor dari operasinya (seberapa cepat peningkatan suatu algoritma). Run time dari algoritma dinotasikan dengan Big O notation, dengan O(log n) merupakan algoritma yang lebih cepat dari O(n), dan akan semakian cepat apabila list yang dimiliki semakin banyak!






