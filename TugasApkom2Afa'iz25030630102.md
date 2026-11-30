# Penggunaan EMT Pada Aljabar


NIM: 25030630102


## Pendahuluan



Euler Math Toolbox (EMT) merupakan perangkat lunak komputasi
matematika yang menggabungkan dua kekuatan utama: mesin numerik Euler
dan Sistem Aljabar Komputer (CAS) Maxima. Kombinasi ini menjadikan EMT
sebagai sarana yang sangat efektif untuk mempelajari, mengeksplorasi,
dan menyelesaikan berbagai permasalahan aljabar—mulai dari
penyederhanaan bentuk aljabar dasar, penyelesaian persamaan, hingga
operasi matriks pada aljabar linier.


Rangkuman materi ini disusun sebagai panduan praktis untuk memahami
sintaks, fungsi, serta penerapan langsung EMT dalam topik-topik utama
aljabar.


## Fungsi Utama EMT dalam Aljabar

1. Komputasi Simbolik (Sistem Aljabar Komputer / CAS)


Menggunakan integrasi Maxima untuk menyederhanakan bentuk aljabar,
mengekspansi perkalian suku, dan melakukan faktorisasi polinomial.


2. Penyelesaian Persamaan &amp; Pertidaksamaan


Menentukan akar-akar persamaan aljabar (linier, kuadrat, polinomial
derajat tinggi, maupun non-linier) secara eksak maupun numerik.


3. Operasi Vektor dan Matriks (Aljabar Linier)


Menghitung operasi matriks dasar (penjumlahan, perkalian), determinan,
invers, nilai eigen/vektor eigen, hingga penyelesaian Sistem Persamaan
Linier (SPL).


4. Visualisasi Grafik


Membuat plot kurva 2D dan permukaan 3D dari fungsi aljabar secara
presisi.


## 1. Komputasi Simbolik (Sistem Aljabar Komputer / CAS)



Pada modul ini, Euler Math Toolbox (EMT) memanfaatkan integrasi penuh
mesin Maxima untuk melakukan manipulasi bentuk aljabar secara presisi
tanpa pembulatan desimal.


Fungsi Utama


* 
Menyederhanakan Ekspresi (Simplify): Menggabungkan suku-suku
* sejenis, memfaktorkan penyebut/pembilang, serta membatalkan faktor
* yang sama pada pecahan aljabar.


* 
Mengekspansi Suku (Expand): Mengalikan kurung atau menjabarkan
* perpangkatan suku aljabar.


* 
Memfaktorkan Polinomial (Factor): Mengubah bentuk penjumlahan
* polinomial menjadi bentuk perkalian faktor-faktor primanya.


* 
Substitusi Nilai (Substitute): Mengganti variabel tertentu dalam
* ekspresi aljabar dengan nilai atau variabel lain.


## Sintaks dan Contoh Perintah



Catatan: Untuk menjalankan perintah simbolik Maxima di EMT, karakter
pembuka &gt;&amp; digunakan pada baris perintah.


a. Menyederhanakan Pecahan


\>&ratsimp((x^2 - 1)/(x - 1))


    
                                    x + 1
    

b. Ekspansi Suku


\>&expand((a + b)^3)


    
                           3        2      2      3
                          b  + 3 a b  + 3 a  b + a
    

c. Faktorisasi Polinomial


\>&factor(x^2 - 5\*x + 6)


    
                               (x - 3) (x - 2)
    

d. Substitusi Variabel


\>&subst(x=2, x^2 + 3\*x + 1)


    
                                      11
    

e. Pemfaktoran Bentuk Khusus &amp; Pecahan Parsial


\>&partfrac((x + 2)/(x^2 - 1), x)


    
                                3           1
                            --------- - ---------
                            2 (x - 1)   2 (x + 1)
    

f. Penyelesaian Matriks Secara Simbolik


\>&matrix([a, b], [c, d])^--1


    
                                   [ a  b ]
                                   [      ]
                                   [ c  d ]
    

g. Limit Aljabar


\>&limit((x^2 - 4)/(x - 2), x, 2)


    
                                      4
    

h. Turunan Aljabar


\>&diff(x^3 - 2\*x + 5, x)


    
                                      2
                                   3 x  - 2
    

## 2. Penyelesaian Persamaan & Pertidaksamaan



Di samping manipulasi ekspresi, EMT dapat menemukan solusi dari
berbagai bentuk persamaan matematika—mulai dari nilai eksak
(menggunakan Maxima/CAS) hingga pendekatan numerik presisi tinggi
(menggunakan mesin Euler).


Fungsi Utama


* 
Penyelesaian Eksak (solve): Mencari solusi variabel dalam bentuk
* pecahan, pecahan radikal (akar), atau simbolik.


* 
Penyelesaian Numerik (solve / fsolve): Mencari akar-akar nilai riil
* atau desimal dari persamaan kompleks/transendental yang sulit
* diselesaikan secara analitik.


* 
Penyelesaian Sistem Persamaan (solve): Menemukan himpunan
* penyelesaian dari dua atau lebih persamaan aljabar secara serentak.


* 
Pertidaksamaan: Menentukan interval nilai variabel yang memenuhi
* kondisi pertidaksamaan.


## Sintaks dan Contoh Perintah



Catatan: Untuk menjalankan perintah simbolik Maxima di EMT, karakter
pembuka &gt;&amp; digunakan pada baris perintah.


a. Persamaan Kuadrat (Eksak)


\>&solve(x^2 - 4\*x + 3 = 0, x)


    
                                [x = 3, x = 1]
    

b. Persamaan Polinomial Berderajat Tinggi


\>&solve(x^3 - 6\*x^2 + 11\*x - 6 = 0, x)


    
                            [x = 1, x = 2, x = 3]
    

c. Penyelesaian Numerik (Desimal)


\>p &= x^3 - x - 1;

\>solve(p, 1)


    1.32471795724

d. Sistem Persamaan Linear Dua Variabel (SPLDV)


\>&solve([2\*x + y = 7, x - y = 2], [x, y])


    
                               [[x = 3, y = 1]]
    

## 3. Operasi Vektor dan Matriks (Aljabar Linier)

Dalam Aljabar Linier, EMT dapat mengolah vektor dan matriks secara
numerik maupun simbolik. Perangkat lunak ini mendukung pembuatan
matriks, operasi aritmatika matriks, hingga transformasi dan analisis
nilai matriks tingkat lanjut.


## 3.1. Membuat dan Menampilkan Matriks/Vektor

a. Baris Vektor / Matriks: Elemen dipisahkan dengan koma (,),
sedangkan baris dipisahkan dengan titik koma (;).


b. Sintaks Dasar:


b.1 Membuat Matriks A


\>A = [1, 2; 3, 4]


                1             2 
                3             4 

b.2 Membuat Vektor Baris v


\>v = [1, 3, 5]


    [1,  3,  5]

b.3 Membuat Vektor Kolom v


\>v = [1; 3; 5]


                1 
                3 
                5 

c. Matriks Khusus


c.1 Membuat matriks identitas ordo n*n


\>eye(3)


                1             0             0 
                0             1             0 
                0             0             1 

c.2 Membuat matriks nol ukuran m*n


\>zeros(3,3)


                0             0             0 
                0             0             0 
                0             0             0 

## 3.2 Operasi Dasar Vektor dan Matriks



a. Penjumlahan atau Pengurangan


\>& A + B


    
                                    B + A
    

\>& A - B


    
                                    A - B
    

b. Perkalian Matriks


\>& A . B


    
                                    A . B
    

c. Transpose Matriks


\>& transpose(A)


    
                                 transpose(A)
    

d. Determinan Matriks


\>& det(A)


    
                               %determinant(A)
    

e. Invers Matriks


\>& A^--1


    
                                      A
    

## 3.3 Penyelesaian Sistem Persamaan Linier (SPL)



EMT menyediakan cara yang sangat ringkas untuk menyelesaikan SPL
bentuk Ax=b:


a. Pendekatan Numerik (Operator Pembagian Kiri \):


   Contoh:


\>A = [2, 3; 1, -2];

\>b = [8; -3];

\>x = A \\ b


                1 
                2 

b. Pendekatan Simbolik (Eliminasi Gauss-Jordan):


\>&linsolve([x+2\*y+3\*z=9, 2\*x-y+z=8, 3\*x+y-z=3], [x,y,z])


    
    
                               11        4      14
                          [x = --, y = - -, z = --]
                               5         5      5
    

## 4. Visualisasi Grafik Fungsi Aljabar

EMT memiliki mesin grafik bawaan yang memungkinkan representasi visual
ekspresi aljabar dalam 2D maupun 3D secara presisi, baik secara
numerik maupun simbolik.


a. Plot Grafik 2D


   Fungsi (plot2d) digunakan untuk menggambar kurva aljabar pada 


   bidang Kartesius dua dimensi.


Contoh:


\>plot2d(["x^2", "2\*x + 1"], -2, 2)


b. Plot Grafik 3D (plot3d)


   Fungsi plot3d digunakan untuk memvisualisasikan permukaan aljabar 


   dua variabel z = f(x, y).


Contoh:


\>plot3d("x^2 + y^2", xmin=-2, xmax=2, ymin=-2, ymax=2)


