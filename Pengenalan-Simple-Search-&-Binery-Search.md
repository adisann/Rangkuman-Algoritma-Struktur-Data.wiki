# **Chapter 01: Introduction to Algorithms**

## **Introduction**

Algoritma adalah sekumpulan instruksi untuk menyelesaikan suatu tugas tertentu, dalam pembelajaran kali ini algoritma yang digunakan adalah Simple Search & Binary Search

**Binary Search**

Ketika disuruh untuk mencari kata dalam kamus, dan kata tersebut berawalan dengan huruf K, bisa saja mencari memulai mencari kata dari halaman awal dan terus membalikan halaman sampai mendapatkan kata berawalan K, tapi kemungkinan besar banyak yang akan mencari kata dengan awalan K itu dengan cara memulai dari halaman tengah, karena diketahui bahwa K itu berada di tengah-tengah halaman kamus.

Kasus pencarian kata ini, bisa disebut sebagai _search problem_. Salah satu solusinya adalah _binary search_. Binary search ini adalah suatu algoritma yang menerima input berupa suatu list yang berisi sejumlah elemen yang terurut. Untuk kasus kali ini berupa kata-kata yang terurut secara alfabet. Nah, ketika binary search menemukan kata-kata tersebut maka binary search akan mengembalikan posisi dimana kata-kata tersebut, kalau tidak maka akan mengembalikan NULL.

**Simpe Search Way**

Simple search adalah proses pencarian yang dilakukan dengan cara melakukan pemrosesan dari awal hingga batas akhir. Salah satu contohnya adalah ketika disuruh untuk menebak angka dari 1 sampai 100, ia akan memulai dari angka 1 dan terus menuju angka 100. Apabila angkanya adalah 99, maka ini membutuhkan penebakkan sebanyak 99 kali

**Binary Performance**

![image](https://github.com/adisann/Rangkuman-Algoritma-Struktur-Data/assets/153612481/5b23b00a-5668-4e18-ad91-3359eb68322b)

Performa dari binary search ini terlihat ketika mencari kata dari ribuan kata lainnya, contohnya saja ketika melakukan pencarian di 240.000 kata, kalau menggunakan simple search, maka kondisi terburuknya ketika kata yang dicari berada di urutan 240.000 kita memerlukan 240.000 tahapan. Berbeda dengan binary search, dimana kita bisa terus menerus membagi 2 di setiap tahapannya, sehingga hanya membutuhkan 18 tahapan di kondisi terburuknya. Dimana artinya ketika menggunakan simple search membutuhkan n langkah, sedangkan ketika menggunakan binary search membutuhkan log2 n langkah ketika kondisi terburuknya.
 
**Logaritma**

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
    mid = (low+high)/2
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
