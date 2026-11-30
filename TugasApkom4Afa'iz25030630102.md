# Pengantar EMT dan Penyelesaian Latihan Aljabar
Nama: Afa'iz Raditya Kharisna Ilham


Nim: 25030630102


*


Notebook ini menjelaskan penggunaan EMT untuk menghitung ekspresi,
menyelesaikan latihan aljabar, dan menggambar grafik fungsi.
Penjelasan dibuat dalam bahasa Indonesia agar setiap langkah lebih
mudah dipahami. Nama fungsi dan sintaks perintah EMT tetap mengikuti
bahasa perintah program sehingga dapat dikenali oleh aplikasi.


Catatan penting: Tanda % digunakan untuk menulis penjelasan atau
komentar. Baris yang diawali tanda &gt; merupakan perintah yang
dijalankan oleh EMT. Jalankan perintah secara berurutan dari bagian
atas ke bagian bawah.


1. Pengenalan EMT


EMT adalah perangkat lunak matematika yang dapat membantu melakukan
perhitungan simbolik dan numerik, serta menampilkan grafik fungsi.
Dalam tugas ini, EMT digunakan untuk memperlihatkan hubungan antara
bentuk aljabar, penyelesaian persamaan, dan bentuk grafiknya.


Pada baris perintah EMT, kita dapat memasukkan ekspresi matematika
secara langsung. Contohnya, penjumlahan, perkalian, pangkat, dan akar.


Contoh perhitungan dasar:


\>2+3


    5

\>12-7


    5

\>4\*6


    24

\>3^4


    81

\>sqrt(81)


    9

Perhatikan bahwa tanda * digunakan untuk perkalian, sedangkan tanda ^
digunakan untuk menyatakan pangkat. Fungsi sqrt() digunakan untuk
menghitung akar kuadrat.


Contoh perhitungan dengan variabel:


\>a=5;

\>b=3;

\>a+b


    8

\>a\*b


    15

\>a^2+b^2


    34

Tanda titik koma di akhir baris digunakan agar pemberian nilai variabel
tidak langsung menampilkan hasil pada baris tersebut. Nilai variabel
tetap dapat digunakan pada perintah berikutnya.


**2. Menggambar grafik fungsi**


Grafik membantu kita melihat perilaku suatu fungsi. Perintah plot2d()
digunakan untuk menggambar fungsi pada bidang koordinat dua dimensi.
Bentuk umum yang digunakan dalam contoh ini adalah:
plot2d("ekspresi fungsi", batas kiri, batas kanan, batas bawah, batas atas)


Contoh pertama adalah fungsi kuadrat y = x^2. Grafiknya berbentuk
parabola yang terbuka ke atas karena koefisien x^2 bernilai positif.


\>reset;

\>plot2d("x^2", -5, 5, -1, 26, xl="Nilai x", yl="Nilai y", title="Grafik fungsi y = x^2"):


Contoh kedua adalah fungsi kubik y = x^3 - x. Berbeda dengan fungsi
kuadrat, grafik fungsi kubik dapat berubah arah dan memotong sumbu-x
pada lebih dari satu titik.


\>plot2d("x^3-x", -3, 3, -10, 10, xl="Nilai x", yl="Nilai y", title="Grafik fungsi y = x^3 - x"):


Kita juga dapat membandingkan dua fungsi pada bidang koordinat yang sama.
Perintah &gt;add menambahkan kurva berikutnya pada grafik yang sudah dibuat.


\>plot2d("sin(x)", -2\*pi, 2\*pi, -1.5, 1.5, xl="Nilai x", yl="Nilai y", title="Grafik sinus dan kosinus");

\>plot2d("cos(x)", \>add, color=red):


Parameter grid mengatur kisi koordinat, color mengatur warna kurva,
dan thickness mengatur ketebalan garis.


\>plot2d("x^2-4", -4, 4, -5, 13, grid=3, color=blue, thickness=2, xl="Nilai x", yl="Nilai y", title="Grafik y = x^2 - 4"):


**3. Cara membaca grafik**


Sumbu mendatar disebut sumbu-x, sedangkan sumbu tegak disebut sumbu-y.
Titik potong dengan sumbu-x terjadi ketika nilai fungsi sama dengan nol.
Titik potong dengan sumbu-y diperoleh dengan memasukkan x = 0 ke fungsi.
Untuk fungsi kuadrat, tanda koefisien x^2 menentukan arah buka parabola:
koefisien positif membuat parabola terbuka ke atas, sedangkan koefisien
negatif membuat parabola terbuka ke bawah.


Contoh fungsi y = x^2 - 4 memiliki titik potong sumbu-x saat
x^2 - 4 = 0, yaitu x = -2 dan x = 2. Titik potong sumbu-y diperoleh
dengan memasukkan x = 0 sehingga y = -4.


\>0^2-4


    -4

\>(-2)^2-4


    0

\>2^2-4


    0

================================================================
**4. Latihan Aljabar**


Pada bagian ini dibahas lima latihan aljabar. Setiap latihan memuat
pernyataan soal, urutan penyelesaian, pemeriksaan hasil, dan penjelasan
singkat mengenai grafik jika fungsi tersebut berbentuk kuadrat.


**Soal 1 â€” Persamaan linear**


Soal: Selesaikan x - 5 = 7.


Langkah 1. Tujuan kita adalah membuat x berdiri sendiri di salah satu
ruas. Karena pada ruas kiri terdapat pengurangan 5, tambahkan 5 pada
kedua ruas persamaan.


x - 5 + 5 = 7 + 5


Langkah 2. Pada ruas kiri, -5 dan +5 saling menghilangkan. Dengan demikian,
diperoleh x = 12.


Langkah 3. Periksa jawaban dengan memasukkan x = 12 ke persamaan awal.
Hasil ruas kiri adalah 12 - 5 = 7, sama dengan ruas kanan. Jadi jawaban
memenuhi persamaan.


\>x1=7+5;

\>x1


    12

\>x1-5


    7

Pemeriksaan: nilai berikut seharusnya sama dengan 7.


\>x1-5


    7

Persamaan linear ini juga dapat ditampilkan sebagai perpotongan dua garis,
yaitu y = x - 5 dan y = 7. Titik perpotongannya memiliki absis x = 12.


\>plot2d(["x-5","7"], 0, 16, -6, 10, grid=3, xl="Nilai x", yl="Nilai y", title="Pemeriksaan grafik soal 1"):


Kesimpulan soal 1:
Penyelesaian persamaan linear dilakukan dengan melakukan operasi yang
sama pada kedua ruas. Nilai yang memenuhi persamaan adalah x = 12.
Pada grafik, jawaban ditunjukkan oleh titik perpotongan kedua garis.


**Soal 2 â€” Persamaan linear dengan koefisien**


Soal: Selesaikan 3x + 4 = -8.


Langkah 1. Kurangi kedua ruas dengan 4 agar suku yang memuat x berada
sendiri di ruas kiri.


3x + 4 - 4 = -8 - 4


Maka diperoleh 3x = -12.


Langkah 2. Bagi kedua ruas dengan 3. Operasi pembagian dilakukan pada
kedua ruas agar kesetaraan persamaan tetap terjaga.


x = -12/3 = -4


Langkah 3. Periksa hasil dengan memasukkan x = -4 ke persamaan awal.
Nilai 3(-4) + 4 = -12 + 4 = -8, sehingga persamaan benar.


\>x2=(-8-4)/3;

\>x2


    -4

\>3\*x2+4


    -8

Grafik berikut memperlihatkan garis y = 3x + 4 dan garis y = -8.
Koordinat-x titik perpotongan kedua garis adalah solusi persamaan.


\>plot2d(["3\*x+4","-8"], -8, 3, -15, 8, grid=3, xl="Nilai x", yl="Nilai y", title="Pemeriksaan grafik soal 2"):


Kesimpulan soal 2:
Persamaan 3x + 4 = -8 mempunyai solusi x = -4. Pemeriksaan dengan
substitusi menghasilkan -8, sama dengan ruas kanan persamaan awal.


**Soal 3 â€” Persamaan kuadrat dengan faktorisasi**


Soal: Selesaikan x^2 + 3x - 28 = 0.


Langkah 1. Bentuk persamaan ini merupakan persamaan kuadrat karena
pangkat tertinggi variabel x adalah dua. Untuk memfaktorkan bentuk
x^2 + 3x - 28, carilah dua bilangan yang hasil kalinya -28 dan jumlahnya 3.


Bilangan tersebut adalah 7 dan -4, sebab 7(-4) = -28 dan 7 + (-4) = 3.
Oleh karena itu,


x^2 + 3x - 28 = (x + 7)(x - 4).


Langkah 2. Karena hasil perkalian sama dengan nol, setidaknya salah
satu faktor harus bernilai nol.


x + 7 = 0  atau  x - 4 = 0


Dari faktor pertama diperoleh x = -7. Dari faktor kedua diperoleh x = 4.
Jadi terdapat dua akar real yang berbeda.


Langkah 3. Periksa kedua akar dengan memasukkannya ke fungsi awal.


\>x31=-7;

\>x32=4;

\>x31


    -7

\>x32


    4

\>x31^2+3\*x31-28


    0

\>x32^2+3\*x32-28


    0

Hasil kedua pemeriksaan seharusnya nol. Grafik fungsi kuadrat akan
memotong sumbu-x pada x = -7 dan x = 4. Karena koefisien x^2 positif,
parabola terbuka ke atas.


\>plot2d("x^2+3\*x-28", -10, 10, -40, 80, grid=3, xl="Nilai x", yl="Nilai fungsi", title="Grafik y = x^2 + 3x - 28"):


Titik potong sumbu-y dapat diperoleh dengan memasukkan x = 0:


\>0^2+3\*0-28


    -28

Kesimpulan soal 3:
Persamaan kuadrat tersebut dapat difaktorkan menjadi (x + 7)(x - 4) = 0.
Akarnya adalah x = -7 dan x = 4. Grafik parabola memotong sumbu-x pada
kedua akar tersebut dan memotong sumbu-y di titik (0, -28).


**Soal 4 â€” Persamaan kuadrat dengan akar kembar**


Soal: Selesaikan y^2 + 6y + 9 = 0.


Langkah 1. Perhatikan bahwa 9 adalah kuadrat dari 3 dan suku tengah
6y dapat ditulis sebagai 2(3)(y). Maka bentuk tersebut merupakan
kuadrat sempurna:


y^2 + 6y + 9 = (y + 3)^2.


Langkah 2. Samakan faktor dengan nol:


(y + 3)^2 = 0


Hal ini hanya terjadi ketika y + 3 = 0, sehingga y = -3.
Karena faktor yang sama muncul dua kali, y = -3 disebut akar kembar.


Langkah 3. Periksa dengan substitusi y = -3 ke persamaan awal.


\>y4=-3;

\>y4


    -3

\>y4^2+6\*y4+9


    0

Hasil pemeriksaan harus sama dengan nol. Pada grafik fungsi
f(y) = y^2 + 6y + 9, parabola menyentuh sumbu mendatar di y = -3,
tetapi tidak melintasi sumbu tersebut karena akar tersebut berulang.


\>plot2d("x^2+6\*x+9", -8, 2, -2, 30, grid=3, xl="Nilai y", yl="Nilai fungsi", title="Grafik fungsi kuadrat dengan akar kembar"):


Kesimpulan soal 4:
Persamaan y^2 + 6y + 9 = 0 dapat ditulis sebagai (y + 3)^2 = 0.
Oleh karena itu, satu-satunya akar adalah y = -3 dengan multiplicity
atau kelipatan akar dua. Grafik menyentuh sumbu-x pada titik tersebut.


**Soal 5 â€” Faktorisasi trinom**


Soal: Faktorkan w^2 - 7w + 10.


Langkah 1. Koefisien suku kuadrat adalah 1, sedangkan konstanta adalah 10.
Kita mencari dua bilangan yang hasil kalinya 10 dan jumlahnya -7.
Kedua bilangan tersebut adalah -5 dan -2 karena (-5)(-2) = 10 dan
(-5) + (-2) = -7.


Langkah 2. Gunakan kedua bilangan tersebut untuk memfaktorkan trinom:


w^2 - 7w + 10 = (w - 5)(w - 2).


Langkah 3. Jika ekspresi disamakan dengan nol, prinsip hasil kali nol
memberikan w - 5 = 0 atau w - 2 = 0. Dengan demikian, akar-akarnya
adalah w = 5 dan w = 2.


\>w51=5;

\>w52=2;

\>w51


    5

\>w52


    2

\>w51^2-7\*w51+10


    0

\>w52^2-7\*w52+10


    0

Grafik fungsi w^2 - 7w + 10 memotong sumbu-x pada w = 2 dan w = 5.
Karena koefisien w^2 positif, parabola terbuka ke atas.


\>plot2d("x^2-7\*x+10", -1, 8, -3, 20, grid=3, xl="Nilai w", yl="Nilai fungsi", title="Grafik y = w^2 - 7w + 10"):


Kesimpulan soal 5:
Faktorisasi dari w^2 - 7w + 10 adalah (w - 5)(w - 2). Jika disamakan
dengan nol, diperoleh dua akar, yaitu w = 2 dan w = 5. Kedua akar
ditunjukkan sebagai titik potong grafik dengan sumbu-x.


================================================================
**5. Perbandingan metode penyelesaian**


Persamaan linear seperti soal 1 dan 2 diselesaikan dengan melakukan
operasi yang sama pada kedua ruas sampai variabel berdiri sendiri.
Sementara itu, persamaan kuadrat seperti soal 3, 4, dan 5 dapat
diselesaikan dengan faktorisasi apabila bentuknya dapat difaktorkan.


Pada persamaan kuadrat, akar-akar persamaan adalah nilai variabel yang
membuat fungsi bernilai nol. Karena itu, akar-akar juga merupakan
koordinat-x titik potong grafik dengan sumbu-x. Jika terdapat akar kembar,
grafik menyentuh sumbu-x di titik tersebut dan tidak menyeberanginya.


**6. Pemeriksaan hasil**


Salah satu cara memastikan jawaban persamaan adalah substitusi. Nilai
solusi dimasukkan kembali ke persamaan awal. Jika kedua ruas bernilai
sama, maka nilai tersebut memenuhi persamaan. Untuk persamaan kuadrat
yang ditulis dalam bentuk f(x) = 0, nilai f(x) pada akar harus sama
dengan nol.


Perintah berikut merangkum hasil pemeriksaan persamaan kuadrat.


\>x31^2+3\*x31-28


    0

\>x32^2+3\*x32-28


    0

\>y4^2+6\*y4+9


    0

\>w51^2-7\*w51+10


    0

\>w52^2-7\*w52+10


    0

Jika hasil-hasil di atas semuanya nol, berarti nilai akar yang digunakan
telah memenuhi fungsi kuadrat yang diperiksa.


**7. Kesimpulan umum**


Berdasarkan latihan yang dibahas, EMT dapat digunakan untuk melakukan
perhitungan, menyimpan nilai dalam variabel, memeriksa hasil substitusi,
dan menggambar grafik fungsi. Penyelesaian persamaan linear dilakukan
melalui operasi aljabar pada kedua ruas, sedangkan persamaan kuadrat
diselesaikan dengan mencari faktor-faktornya.


Visualisasi grafik melengkapi perhitungan simbolik atau numerik. Titik
potong grafik dengan sumbu-x memperlihatkan akar fungsi, sedangkan bentuk
parabola memberi gambaran tentang perilaku fungsi kuadrat. Dengan
menggabungkan langkah hitung dan grafik, penyelesaian dapat diperiksa
dari dua sudut pandang: secara aljabar dan secara visual.


Akhir notebook.


\>reset;


