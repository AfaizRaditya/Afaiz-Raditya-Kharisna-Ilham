# EMT untuk Perhitungan Aljabar
Nama: Afa'iz Raditya Kharisna Ilham


NIM: 25030630102


## Contoh pertama

Menyederhanakan bentuk aljabar:


$$6x^{-3}y^5\times -7x^2y^{-9}$$\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


Menjabarkan:


$$(6x^{-3}+y^5)(-7x^2-y^{-9})$$\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


## Baris Perintah

Satu baris perintah Euler terdiri atas satu atau beberapa perintah Euler yang diikuti oleh
tanda titik koma ";" atau koma ",". Titik koma mencegah pencetakan
hasil. Koma setelah perintah terakhir boleh dihilangkan.


Baris perintah berikut hanya akan mencetak hasil ekspresi, bukan
penetapan variabel atau perintah pemformatan.


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Perintah harus dipisahkan dengan spasi. Baris perintah berikut mencetak
dua hasilnya.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Baris perintah dijalankan sesuai urutan saat tombol Enter ditekan. Jadi, Anda memperoleh
nilai baru setiap kali menjalankan baris kedua.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

Jika dua baris dihubungkan dengan "...", kedua baris akan selalu dijalankan
secara bersamaan.


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Cara ini juga berguna untuk membagi perintah panjang menjadi dua baris atau lebih. Anda
dapat menekan Ctrl+Enter untuk membagi baris menjadi dua pada posisi kursor saat ini,
atau Ctrl+Back untuk menggabungkan baris.


Untuk melipat semua baris majemuk, tekan Ctrl+L. Setelah itu, baris-baris berikutnya hanya akan
terlihat jika salah satunya sedang aktif. Untuk melipat satu baris majemuk, awali
baris pertamanya dengan "%+ ".


\>%+ x=4+5; ...  
\>    // This line will not be visible once the cursor is off the line


Baris yang diawali dengan %% tidak akan terlihat sama sekali.


    81

Euler mendukung perulangan pada baris perintah selama perulangan tersebut muat dalam satu
baris atau beberapa baris. Dalam program, batasan ini tentu tidak berlaku.
Untuk informasi lebih lanjut, baca pengantar berikut.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Anda boleh menggunakan beberapa baris. Pastikan baris tersebut diakhiri dengan " ...".


\>x := 1.5; // comments go here before the ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Struktur kondisi juga dapat digunakan.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Saat menjalankan perintah, kursor dapat berada di posisi mana pun pada baris
perintah. Anda dapat kembali ke perintah sebelumnya atau beralih ke perintah berikutnya dengan
tombol panah. Anda juga dapat mengeklik bagian komentar di atas perintah
untuk menuju perintah tersebut.


Saat kursor digerakkan sepanjang baris, pasangan tanda buka dan tutup
kurung siku atau kurung biasa akan disorot. Perhatikan juga baris status. Setelah
tanda kurung buka pada fungsi sqrt(), baris status akan menampilkan
teks bantuan untuk fungsi tersebut. Jalankan perintah dengan menekan Enter.


\>sqrt(sin(10°)/cos(20°))


    0.429875017772

Untuk melihat bantuan perintah terakhir, buka jendela bantuan dengan F1. Di sana,
Anda dapat memasukkan teks untuk dicari. Pada baris kosong, bantuan tentang jendela bantuan
akan ditampilkan. Tekan Escape untuk mengosongkan baris atau menutup
jendela bantuan.


Anda dapat mengeklik dua kali perintah apa pun untuk membuka bantuan perintah tersebut. Cobalah
mengeklik dua kali perintah exp pada baris perintah di bawah ini.


\>exp(log(2.5))


    2.5

Anda juga dapat menyalin dan menempel di Euler. Gunakan Ctrl+C dan Ctrl+V. Untuk memilih
teks, seret tetikus atau gunakan Shift bersama tombol panah. Selain itu,
Anda juga dapat menyalin tanda kurung yang disorot.


## Sintaks Dasar

Euler mengenali fungsi-fungsi matematika yang umum. Seperti yang telah Anda lihat di atas, fungsi trigonometri
dapat menggunakan satuan radian atau derajat. Untuk mengubah ke derajat, tambahkan simbol derajat
(dengan tombol F7) pada nilai tersebut, atau gunakan fungsi rad(x). Fungsi akar kuadrat
disebut sqrt dalam Euler. Tentu saja, x^(1/2) juga dapat digunakan.


Untuk menetapkan variabel, gunakan "=" atau ":=". Agar lebih jelas, pengantar ini
menggunakan bentuk yang kedua. Spasi di dalam ekspresi tidak berpengaruh. Namun, antarperintah perlu diberi spasi.


Beberapa perintah dalam satu baris dipisahkan dengan "," atau ";". Titik koma menyembunyikan
keluaran perintah. Jika tanda ";" tidak dicantumkan, pada akhir baris perintah akan dianggap ada tanda ",".
missing.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk menuliskan ekspresi. Untuk memasukkan


Anda harus menggunakan tanda kurung yang tepat dan menggunakan / untuk pecahan. Perhatikan tanda kurung yang disorot
sebagai panduan. Perhatikan bahwa konstanta Euler e ditulis sebagai E dalam EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi rumit seperti


Anda perlu memasukkannya dalam bentuk satu baris perintah.


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Gunakan tanda kurung dengan cermat pada subekspresi yang harus dihitung terlebih dahulu. 
EMT membantu dengan menyorot bagian ekspresi yang diakhiri oleh tanda kurung tutup. 
Anda juga perlu mengetikkan "pi" untuk menyatakan huruf Yunani pi.


Hasil perhitungan ini berupa bilangan titik mengambang. Secara
bawaan, hasil ditampilkan dengan ketelitian sekitar 12 digit.
Pada baris perintah berikut, kita juga mempelajari cara merujuk pada
hasil sebelumnya dalam baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Perintah Euler dapat berupa ekspresi atau perintah dasar. Ekspresi
terdiri atas operator dan fungsi. Jika diperlukan, ekspresi harus menggunakan tanda kurung untuk
memastikan urutan pengerjaan yang benar. Jika ragu, penggunaan tanda kurung merupakan pilihan yang baik.
Perhatikan bahwa EMT menampilkan pasangan tanda kurung buka dan tutup saat Anda mengedit
baris perintah.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik dalam Euler meliputi


 + tanda plus sebagai operator atau tanda positif  
 - tanda minus sebagai operator atau tanda negatif  
 *, /  
 . perkalian matriks  
 a^b perpangkatan untuk a positif atau b bilangan bulat (a**b juga dapat digunakan)  
 n! operator faktorial  

dan masih banyak lagi.


Berikut beberapa fungsi yang mungkin diperlukan. Masih banyak fungsi lainnya.


 sin,cos,tan,atan,asin,acos,rad,deg  
 log,exp,log10,sqrt,logbase  
 bin,logbin,logfac,mod,floor,ceil,round,abs,sign  
 conj,re,im,arg,conj,real,complex  
 beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle  
 bitand,bitor,bitxor,bitnot  

Beberapa perintah memiliki nama alias, misalnya ln untuk log.


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30°)


    0.5

Pastikan menggunakan tanda kurung biasa jika terdapat keraguan mengenai
urutan pengerjaan! Bentuk berikut tidak sama dengan (2^3)^4, yang merupakan
urutan bawaan untuk 2^3^4 di EMT (beberapa sistem numerik menggunakan urutan berbeda).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Bilangan Real

Tipe data utama dalam Euler adalah bilangan real. Bilangan real
direpresentasikan dalam format IEEE dengan ketelitian sekitar 16 digit desimal.


\>longest 1/3


         0.3333333333333333 

Representasi internal bilangan tersebut menggunakan 8 bita.


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## String (Teks)

String dalam Euler ditulis menggunakan tanda "...".


\>"A string can contain anything."


    A string can contain anything.

String (teks) dapat digabungkan dengan | atau +. Hal ini juga berlaku untuk bilangan,
yang akan diubah menjadi string dalam proses tersebut.


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi print juga mengubah bilangan menjadi string. Fungsi ini dapat menerima
jumlah digit dan jumlah tempat desimal (0 untuk keluaran rapat), serta secara opsional
unit.


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Ada string khusus none yang tidak dicetak. Nilai ini dikembalikan oleh beberapa
fungsi ketika hasilnya tidak diperlukan. (Nilai ini dikembalikan secara otomatis jika
fungsi tidak memiliki pernyataan return.)


\>none


Untuk mengubah string menjadi bilangan, cukup evaluasi string tersebut. Cara ini juga berlaku untuk
ekspresi (lihat bagian berikutnya).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor string, gunakan notasi vektor [...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong ditulis sebagai [none]. Vektor string dapat
concatenated.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String (teks) dapat memuat karakter Unicode. Secara internal, string tersebut berisi
kode UTF-8. Untuk membuat string seperti itu, gunakan u"..." dan salah satu entitas HTML
entities.


String Unicode dapat digabungkan seperti string lainnya.


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    Î± = 45Â°

I


Dalam komentar, entitas seperti α, β, dan sebagainya juga dapat digunakan. Ini bisa menjadi
alternatif cepat untuk LaTeX. (Penjelasan lebih lanjut tentang komentar ada di bawah.)


Ada beberapa fungsi untuk membuat atau menganalisis string Unicode. Fungsi
strtochar() mengenali string Unicode dan menerjemahkannya dengan benar.


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

Hasilnya berupa vektor angka Unicode. Fungsi kebalikannya adalah
chartoutf().


\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ãœ is a German letter

Fungsi utf() dapat mengubah string yang berisi entitas dalam variabel menjadi
string Unicode.


\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have Î±=Î².

Entitas numerik juga dapat digunakan.


\>u"&#196;hnliches"


    Ã„hnliches

## Nilai Boolean

Nilai Boolean direpresentasikan dengan 1=true atau 0=false dalam Euler.
String (teks) dapat dibandingkan seperti halnya bilangan.


\>2<1, "apel"<"banana"


    0
    1

Operator "and" adalah "&amp;&amp;" dan operator "or" adalah "||", seperti pada bahasa C
(kata "and" dan "or" hanya dapat digunakan dalam kondisi pada "if").


\>2<E && E<3


    1

Operator Boolean mengikuti aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Anda dapat menggunakan fungsi nonzeros() untuk mengambil elemen tertentu dari
vektor. Pada contoh ini, kita menggunakan kondisi isprime(n).


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Format Keluaran

Format keluaran bawaan EMT mencetak 12 digit. Untuk memastikan bahwa
format bawaan digunakan, kita mengatur ulang formatnya.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan presisi ganda dengan sekitar 16
digit desimal. Untuk melihat seluruh digit, gunakan perintah
"longestformat", atau gunakan operator "longest" untuk menampilkan hasil dalam
format terpanjang.


\>longest pi


          3.141592653589793 

Berikut representasi heksadesimal internal dari bilangan presisi ganda.


\>printhex(pi)


    3.243F6A8885A30*16^0

Format keluaran dapat diubah secara permanen menggunakan perintah format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Pengaturan bawaannya adalah format(12).


\>format(12); 1/3


         0.333333333333 

Fungsi seperti "shortestformat", "shortformat", dan "longformat" bekerja pada vektor
dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format bawaan untuk skalar adalah format(12), tetapi dapat diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi "longestformat" juga mengatur format skalar.


\>longestformat; pi


    3.141592653589793

Sebagai referensi, berikut daftar format keluaran yang paling penting.


 shortestformat shortformat longformat, longestformat  
 format(length,digits) goodformat(length)  
 fracformat(length)  
 defformat  

Ketelitian internal EMT sekitar 16 angka desimal, sesuai dengan standar IEEE.
Bilangan disimpan dalam format internal ini.


Namun, format keluaran EMT dapat diatur secara fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Pengaturan bawaannya adalah defformat().


\>defformat; // default


Ada operator singkat yang hanya mencetak satu nilai. Operator "longest"
akan mencetak semua digit valid dari suatu bilangan.


\>longest pi^2/2


          4.934802200544679 

Ada juga operator singkat untuk mencetak hasil dalam bentuk pecahan. Kita
sudah menggunakannya di atas.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menyimpan bilangan dalam bentuk biner, nilai 0,1
tidak dapat direpresentasikan secara tepat. Galatnya sedikit terakumulasi, seperti terlihat pada
perhitungan berikut.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Namun, dengan format bawaan "longformat", hal ini tidak akan terlihat. Untuk kemudahan,
keluaran bilangan yang sangat kecil ditampilkan sebagai 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Expressions

String (teks) atau nama dapat digunakan untuk menyimpan ekspresi matematika yang dapat dievaluasi
oleh EMT. Untuk itu, gunakan tanda kurung setelah ekspresi. Jika ingin menggunakan string
sebagai ekspresi, gunakan konvensi nama seperti "fx" atau "fxy". Ekspresi memiliki
prioritas dibandingkan fungsi.


Variabel global dapat digunakan dalam evaluasi.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter ditetapkan ke x, y, dan z secara berurutan. Parameter tambahan
dapat ditambahkan menggunakan parameter yang ditetapkan.


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perhatikan bahwa ekspresi akan selalu menggunakan variabel global, meskipun terdapat
variabel dalam fungsi dengan nama yang sama. (Jika tidak, evaluasi
ekspresi di dalam fungsi dapat menghasilkan keluaran yang membingungkan bagi pengguna yang
memanggil fungsi tersebut.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // computes 4\*3^2 not 5\*3^2


    36

Jika ingin menggunakan nilai "at" yang berbeda dari nilai global, Anda perlu
add "at=value".


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai catatan, kumpulan pemanggilan (dibahas di bagian lain) dapat
memuat ekspresi. Dengan demikian, contoh di atas dapat ditulis sebagai berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam x sering digunakan seperti fungsi.


Perhatikan bahwa mendefinisikan fungsi dengan nama yang sama seperti ekspresi simbolik global
akan menghapus variabel tersebut untuk menghindari kebingungan antara ekspresi simbolik
dan fungsi.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Sesuai konvensi, ekspresi simbolik atau numerik sebaiknya diberi nama fx,
fxy, dan sebagainya. Pola penamaan ini tidak digunakan untuk fungsi.


\>fx &= diff(x^x,x); $&fx


Bentuk khusus suatu ekspresi memungkinkan variabel apa pun digunakan sebagai parameter tanpa nama
dalam evaluasi ekspresi, tidak hanya "x", "y", dan sebagainya. Untuk itu, awali
ekspresi dengan "@(variables) ...".


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Hal ini memungkinkan manipulasi ekspresi dalam variabel lain untuk fungsi EMT
yang membutuhkan ekspresi dalam "x".


Cara paling sederhana untuk mendefinisikan fungsi adalah menyimpan rumusnya
dalam ekspresi simbolik atau numerik. Jika variabel utamanya x,
ekspresi tersebut dapat dievaluasi seperti fungsi.


Seperti terlihat pada contoh berikut, variabel global dapat diakses selama
evaluation.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Variabel lain dalam ekspresi dapat ditentukan saat evaluasi
dengan menggunakan parameter yang ditetapkan.


\>fx(0.5,a=1.1)


    -0.425

Ekspresi needs not be symbolic. This is necessary, if the expression
memuat fungsi yang hanya dikenal oleh mesin numerik, bukan oleh
Maxima.


# Matematika Simbolik

EMT melakukan perhitungan matematika simbolik dengan bantuan Maxima. Untuk detailnya, mulailah dengan
tutorial berikut atau lihat dokumentasi Maxima. Pengguna yang ahli dalam Maxima
perlu memperhatikan bahwa terdapat perbedaan sintaks antara
sintaks asli Maxima dan sintaks bawaan ekspresi simbolik di EMT.


Matematika simbolik terintegrasi langsung ke dalam Euler menggunakan &amp;. Setiap ekspresi
yang diawali dengan &amp; merupakan ekspresi simbolik. Ekspresi ini dievaluasi dan ditampilkan oleh
Maxima.


Pertama, Maxima memiliki aritmetika "tak terbatas" yang dapat menangani
bilangan yang sangat besar.


\>$&44!


Dengan cara ini, hasil yang besar dapat dihitung secara eksak. Mari kita hitung


\>$& 44!/(34!\*10!) // nilai C(44,10)


Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk ini (demikian pula
bagian numerik EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


Untuk mempelajari fungsi tertentu, klik dua kali fungsi tersebut. Misalnya, coba klik dua kali
on "&amp;binomial" in the previous baris perintah. This opens the documentation of Maxima as
disediakan oleh pembuat program tersebut.


Anda akan mengetahui bahwa perintah berikut juga dapat digunakan.


\>$binomial(x,3) // C(x,3)


Jika ingin mengganti x dengan nilai tertentu, gunakan "with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


Dengan cara tersebut, penyelesaian suatu persamaan dapat digunakan dalam persamaan lain.


Ekspresi simbolik ditampilkan Maxima dalam bentuk dua dimensi. Hal ini disebabkan oleh
penanda simbolik khusus dalam string.


Seperti terlihat pada contoh sebelumnya dan berikutnya, jika LaTeX terpasang,
Anda dapat menampilkan ekspresi simbolik dengan LaTeX. Jika tidak, perintah berikut akan
menampilkan pesan kesalahan.


Untuk menampilkan ekspresi simbolik dengan LaTeX, gunakan $ sebelum &amp; (atau &amp; dapat dihilangkan)
sebelum perintah. Jangan jalankan perintah Maxima dengan $, jika LaTeX tidak
terpasang.


\>$(3+x)/(x^2+1)


Ekspresi simbolik diurai oleh Euler. Jika Anda memerlukan sintaks yang rumit dalam satu
ekspresi, Anda dapat mengapit ekspresi tersebut dengan "...". Penggunaan lebih dari
ekspresi sederhana memang memungkinkan, tetapi sangat tidak disarankan.


\>&"v := 5; v^2"


    
                                      25
    

Sebagai tambahan, ekspresi simbolik dapat digunakan dalam
program, tetapi harus diapit tanda kutip. Selain itu, jauh lebih
efisien memanggil Maxima pada waktu kompilasi jika memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


Sekali lagi, % merujuk pada hasil sebelumnya.


Agar lebih mudah, kita menyimpan penyelesaian ke dalam variabel simbolik.
Variabel simbolik didefinisikan dengan "&amp;=".


\>fx &= (x+1)/(x^4+1); $&fx


Ekspresi simbolik dapat digunakan dalam ekspresi simbolik lainnya.


\>$&factor(diff(fx,x))


Perintah Maxima juga dapat dimasukkan secara langsung. Awali baris perintah
dengan "::". Sintaks Maxima disesuaikan dengan sintaks EMT (disebut
"mode kompatibilitas").


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda ahli dalam Maxima, Anda mungkin ingin menggunakan sintaks asli
Maxima. Anda dapat melakukannya dengan ":::".


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

Variabel seperti itu dapat digunakan dalam ekspresi simbolik lainnya. Perhatikan bahwa pada
perintah berikut, ruas kanan dari &amp;= dievaluasi sebelum
assignment to Fx.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    
    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk mengevaluasi ekspresi dengan nilai variabel tertentu,
Anda dapat menggunakan operator "with".


Baris perintah berikut juga menunjukkan bahwa Maxima dapat mengevaluasi
ekspresi secara numerik menggunakan float().


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


Untuk memperoleh kode LaTeX dari suatu ekspresi, gunakan perintah tex.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi seperti ekspresi numerik.


\>fx(0.5)


    0.206090158838

In symbolic expressions, this does not work, since Maxima does not support
it. Instead, use the "with" syntax (a nicer form of the at(...) command of
Maxima).


\>$&fx with x=1/2


Penetapan variabel juga dapat dilakukan secara simbolik.


\>$&fx with x=1+t


Perintah solve digunakan untuk menyelesaikan ekspresi simbolik terhadap suatu variabel di Maxima. Perintah
result is a vector of solutions.


\>$&solve(x^2+x=4,x)


Bandingkan dengan perintah numerik "solve" di Euler, yang memerlukan nilai awal
dan, secara opsional, nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari penyelesaian simbolik dapat dihitung dengan mengevaluasi
hasil simboliknya. Euler akan membaca penetapan seperti x= dan seterusnya. Jika Anda
tidak memerlukan hasil numerik untuk perhitungan berikutnya, Anda juga dapat meminta
Maxima mencari nilai numeriknya.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


    [-3.23607,  1.23607]

Untuk memperoleh penyelesaian simbolik tertentu, gunakan "with" dan indeks.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


Untuk menyelesaikan sistem persamaan, gunakan vektor yang berisi persamaan. Hasilnya berupa
vector of solutions.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


Ekspresi simbolik dapat memiliki penanda (flag) yang menunjukkan perlakuan khusus di
Maxima. Sebagian penanda juga dapat digunakan sebagai perintah, sedangkan yang lain tidak. Penanda
ditambahkan dengan "|" (bentuk yang lebih praktis dari "ev(...,flags)").


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan

\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan

\>$&factor(%)


# Functions

Dalam EMT, fungsi adalah program yang didefinisikan dengan perintah "function". Fungsi dapat berupa
fungsi satu baris atau beberapa baris.


Fungsi satu baris dapat bersifat numerik atau simbolik. Fungsi numerik satu baris
defined by ":=".


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran, berikut semua bentuk definisi fungsi satu baris. Sebuah
fungsi dapat dievaluasi seperti fungsi bawaan Euler lainnya.


\>f(2)


    4.472135955

Fungsi ini juga dapat digunakan pada vektor, mengikuti aturan bahasa matriks
Euler karena ekspresi yang digunakan di dalam fungsi telah mendukung operasi vektor.


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat digambarkan. Alih-alih memberikan ekspresi, kita cukup memberikan
nama fungsi.


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus
provided in a string.


\>solve("f",1,y=1)


    0.786151377757

Secara bawaan, jika ingin mengganti fungsi bawaan, Anda harus menambahkan kata kunci
"overwrite". Mengganti fungsi bawaan berisiko dan dapat
menimbulkan masalah pada fungsi lain yang bergantung padanya.


Anda tetap dapat memanggil fungsi bawaan dengan awalan "_..." jika fungsi tersebut berada di
inti Euler.


\>function overwrite sin (x) := \_sin(x°) // redine sine in degrees

\>sin(45)


    0.707106781187

Sebaiknya kita menghapus pendefinisian ulang fungsi sin ini.


\>forget sin; sin(pi/4)


    0.707106781187

## Parameter Bawaan

Fungsi numerik dapat memiliki parameter bawaan.


\>function f(x,a=1) := a\*x^2


Jika parameter ini tidak dicantumkan, nilai bawaan akan digunakan.


\>f(4)


    16

Jika parameter ditetapkan, nilai bawaan akan diganti.


\>f(4,5)


    80

Parameter yang diberikan secara langsung juga akan menggantinya. Hal ini digunakan oleh banyak fungsi Euler
seperti plot2d dan plot3d.


\>f(4,a=1)


    16

Jika suatu variabel bukan parameter, variabel tersebut harus bersifat global. Fungsi satu baris dapat
mengakses variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Namun, parameter yang diberikan secara langsung akan menggantikan nilai global.


Jika argumen tidak terdapat dalam daftar parameter yang telah ditentukan, argumen tersebut harus
dideklarasikan dengan ":="!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan dengan "&amp;=". Fungsi ini didefinisikan di Euler dan
Maxima serta dapat digunakan pada keduanya. Ekspresi definisinya diproses oleh
Maxima sebelum fungsi ditetapkan.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


Fungsi tersebut juga dapat digunakan dalam ekspresi numerik. Namun, hal ini hanya
dapat dilakukan jika EMT dapat menafsirkan seluruh isi fungsi.


\>g(5+g(1))


    178.635099908

Fungsi tersebut dapat digunakan untuk mendefinisikan fungsi atau ekspresi simbolik lainnya.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


\>solve(&g(x),0.5)


    0.703467422498

The following works too, since Euler uses the symbolic expression in the
function g, if it does not find a symbolic variable g, and if there is a
symbolic function g.


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)

\>function Q(x,n) &= (x+2)^n; $&Q(x,n)

\>$&P(x,4), $&expand(%)

\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)

\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)

\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)

\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)

\>function f(x) &= x^3-x; $&f(x)


Dengan &amp;=, fungsi bersifat simbolik dan dapat digunakan dalam ekspresi simbolik lainnya.
expressions.


\>$&integrate(f(x),x)


Dengan :=, fungsi bersifat numerik. Contoh yang baik adalah integral tentu seperti


yang tidak dapat dievaluasi secara simbolik.


Jika fungsi didefinisikan ulang dengan kata kunci "map", fungsi tersebut dapat digunakan pada vektor
x. Secara internal, fungsi dipanggil untuk setiap nilai x, lalu
hasilnya disimpan dalam sebuah vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai bawaan untuk parameternya.


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi dapat dipanggil dengan atau tanpa parameter "base".


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, parameter yang ditetapkan juga dapat digunakan.


\>mylog(E^2,base=E)


    2

Sering kali kita ingin menggunakan fungsi untuk vektor pada satu bagian dan untuk elemen
satu per satu pada bagian lain. Hal ini dapat dilakukan dengan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


Fungsi simbolik seperti ini dapat digunakan untuk variabel simbolik.


Namun, fungsi ini juga dapat digunakan untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Ada pula fungsi yang sepenuhnya simbolik sehingga tidak dapat digunakan secara numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


Namun, tentu saja fungsi tersebut dapat digunakan dalam ekspresi simbolik atau dalam definisi
fungsi simbolik.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


To summarize


* 
&amp;= mendefinisikan fungsi simbolik,

* 
:= mendefinisikan fungsi numerik,

* 
&amp;&amp;= mendefinisikan fungsi yang sepenuhnya simbolik.


# Menyelesaikan Ekspresi

Ekspresi dapat diselesaikan secara numerik maupun simbolik.


Untuk menyelesaikan ekspresi sederhana dengan satu variabel, kita dapat menggunakan fungsi solve().
Fungsi ini memerlukan nilai awal untuk memulai pencarian. Secara internal,
solve() menggunakan metode secant.


\>solve("x^2-2",1)


    1.41421356237

Cara ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi berikut.


\>$&solve(x^2=2,x)

\>$&solve(x^2-2,x)

\>$&solve(a\*x^2+b\*x+c=0,x)

\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


\>px &= 4\*x^8+x^7-x^4-x; $&px


Sekarang kita mencari titik ketika nilai polinomial adalah 2. Dalam solve(), nilai target bawaan
y=0 dapat diubah dengan variabel yang ditetapkan.


Kita menggunakan y=2 dan memeriksanya dengan mengevaluasi polinomial pada hasil sebelumnya.


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Penyelesaian ekspresi simbolik dalam bentuk simbolik menghasilkan daftar solusi.
Kita menggunakan pemecah simbolik solve() yang disediakan oleh Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


Cara termudah untuk memperoleh nilai numerik adalah mengevaluasi solusi
secara numerik seperti ekspresi biasa.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Cara termudah untuk menggunakan solusi secara simbolik dalam ekspresi lain adalah
"with".


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


Sistem persamaan dapat diselesaikan secara simbolik menggunakan vektor yang berisi
persamaan dan pemecah simbolik solve(). Jawabannya berupa daftar dari daftar
equations.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


Fungsi f() dapat mengakses variabel global. Namun, sering kali kita ingin menggunakan
parameter lokal.


with a=3.


\>function f(x,a) := x^a-a^x;


Salah satu cara memberikan parameter tambahan kepada f() adalah menggunakan daftar yang berisi
nama fungsi dan parameternya (cara lainnya adalah parameter yang dipisahkan titik koma).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Cara ini juga berlaku untuk ekspresi. Namun, elemen daftar harus diberi nama
(pembahasan lebih lanjut tentang daftar tersedia dalam tutorial sintaks EMT).


\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

# Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya,
melainkan dengan bantuan Maxima, artinya secara eksak (simbolik).
Perintah Maxima yang digunakan adalah fourier_elim(), yang harus
dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0

\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0

\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0

\>$&fourier\_elim([x # 6],[x])

\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian

\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R

\>$&fourier\_elim([x^3 - 1 \> 0],[x])

\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan

\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])

\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])

\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])

\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


# Bahasa Matriks

Dokumentasi inti EMT memuat pembahasan terperinci mengenai bahasa
matriks Euler.


Vektor dan matriks dimasukkan menggunakan tanda kurung siku;
elemen-elemennya dipisahkan oleh koma, sedangkan baris-barisnya
dipisahkan oleh titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Hasil kali matriks dilambangkan dengan sebuah titik.


\>b=[3;4]


                3 
                4 

\>b' // transpose b


    [3,  4]

\>inv(A) //inverse A


               -2             1 
              1.5          -0.5 

\>A.b //perkalian matriks


               11 
               25 

\>A.inv(A)


                1             0 
                0             1 

Inti dari bahasa matriks adalah bahwa semua fungsi dan operator
bekerja elemen demi elemen.


\>A.A


                7            10 
               15            22 

\>A^2 //perpangkatan elemen2 A


                1             4 
                9            16 

\>A.A.A


               37            54 
               81           118 

\>power(A,3) //perpangkatan matriks


               37            54 
               81           118 

\>A/A //pembagian elemen-elemen matriks yang seletak


                1             1 
                1             1 

\>A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)


         0.333333      0.666667 
             0.75             1 

\>A\\b // hasilkali invers A dan b, A^(-1)b 


               -2 
              2.5 

\>inv(A).b


               -2 
              2.5 

\>A\\A   //A^(-1)A


                1             0 
                0             1 

\>inv(A).A


                1             0 
                0             1 

\>A\*A //perkalin elemen-elemen matriks seletak


                1             4 
                9            16 

Ini bukan perkalian matriks, melainkan perkalian elemen demi elemen.
Hal yang sama juga berlaku untuk vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operan berupa vektor atau skalar, maka operan tersebut
diperluas dengan cara yang wajar.


\>2\*A


                2             4 
                6             8 

Sebagai contoh, jika operan berupa vektor kolom, elemen-elemennya
diterapkan pada semua baris A.


\>[1,2]\*A


                1             4 
                3             8 

Jika berupa vektor baris, maka vektor tersebut diterapkan pada semua
kolom A.


\>A\*[2,3]


                2             6 
                6            12 

Perkalian ini dapat dibayangkan seolah-olah vektor baris v telah
digandakan untuk membentuk suatu matriks dengan ukuran yang sama
dengan A.


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Hal ini juga berlaku untuk dua vektor, di mana salah satunya merupakan
vektor baris dan yang lainnya merupakan vektor kolom. Kita menghitung
$i \times j$ untuk $i, j$ dari 1 sampai 5. Caranya adalah dengan
mengalikan $1:5$ dengan transposnya. Bahasa matriks Euler secara
otomatis akan menghasilkan tabel nilai.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

Sekali lagi, ingatlah bahwa ini bukan perkalian matriks!


\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

Bahkan operator seperti &lt; atau == pun bekerja dengan cara yang sama.


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

Sebagai contoh, kita dapat menghitung jumlah elemen yang memenuhi
kondisi tertentu dengan fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator perbandingan, seperti "==", yang memeriksa
kesetaraan.


Kita memperoleh vektor berisi 0 dan 1, dengan 1 menyatakan benar.


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor seperti itu, "bukan nol" memilih elemen bukan nol.


Dalam kasus ini, kita memperoleh indeks semua elemen yang lebih besar
dari 50.


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, kita dapat menggunakan vektor indeks ini untuk memperoleh
nilai yang bersesuaian pada t.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, mari kita cari semua kuadrat dari bilangan 1 sampai
1000 yang bernilai 5 modulo 11 dan 3 modulo 13.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya efektif untuk komputasi bilangan bulat. Secara
internal, EMT menggunakan bilangan titik mengambang (floating point)
presisi ganda. Meskipun demikian, perangkat ini sering kali sangat
berguna.


Kita dapat memeriksa apakah suatu bilangan merupakan bilangan prima.
Mari kita cari tahu ada berapa banyak bilangan berbentuk kuadrat
ditambah 1 yang merupakan bilangan prima.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya berfungsi untuk vektor. Untuk matriks,
tersedia mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

Ini mengembalikan indeks elemen-elemen yang bukan nol.


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks ini dapat digunakan untuk menetapkan elemen-elemen
tersebut ke suatu nilai.


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi mset() juga dapat menetapkan elemen-elemen pada indeks-indeks
tersebut agar bernilai sama dengan entri-entri dari matriks lain.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Dan dimungkinkan untuk mendapatkan elemen-elemen di dalam sebuah
vektor.


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi lain yang berguna adalah *extrema*, yang mengembalikan nilai
minimum dan maksimum pada setiap baris matriks beserta posisinya.


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

Kita dapat menggunakan ini untuk mengekstrak nilai-nilai maksimal di
setiap baris.


\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Hal ini, tentu saja, sama dengan fungsi max().


\>max(A)'


    [0.765761,  0.952814,  0.548138]

Namun dengan mget(), kita dapat mengekstrak indeks-indeks tersebut dan
menggunakan informasi ini untuk mengambil elemen-elemen pada posisi
yang sama dari matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Fungsi Matriks Lainnya (Membangun Matriks)

Untuk membangun matriks, kita dapat menumpuk satu matriks di atas
matriks lainnya. Jika keduanya tidak memiliki jumlah kolom yang sama,
maka kolom yang lebih pendek akan diisi dengan 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Demikian pula, kita dapat menyandingkan satu matriks dengan matriks
lainnya, asalkan keduanya memiliki jumlah baris yang sama.


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika jumlah barisnya tidak sama, matriks yang lebih pendek akan diisi
dengan angka 0.


Terdapat pengecualian untuk aturan ini. Suatu bilangan riil yang
dikaitkan dengan sebuah matriks akan diperlakukan sebagai kolom yang
seluruh isinya adalah bilangan riil tersebut.


\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

Dimungkinkan untuk membuat matriks dari vektor-vektor baris dan kolom.


\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

Tujuan utama dari hal ini adalah untuk menafsirkan suatu vektor
ekspresi sebagai vektor kolom.


\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

Untuk mendapatkan ukuran A, kita dapat menggunakan fungsi-fungsi
berikut.


\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

Untuk vektor, tersedia length().


\>length(2:10)


    9

Terdapat banyak fungsi lain yang menghasilkan matriks.


\>ones(2,2)


                1             1 
                1             1 

Ini juga dapat digunakan dengan satu parameter. Untuk mendapatkan
vektor dengan angka selain 1, gunakan cara berikut.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Selain itu, matriks bilangan acak dapat dibuat dengan menggunakan
distribusi seragam (uniform) atau distribusi normal (distribusi
Gauss).


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Berikut adalah fungsi lain yang berguna, yang menyusun ulang
elemen-elemen suatu matriks menjadi matriks lain.


\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 

Dengan fungsi berikut, kita dapat menggunakan fungsi ini serta fungsi
`dup` untuk menulis fungsi `rep()`, yang mengulang suatu vektor
sebanyak `n` kali.


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita uji.


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi multdup() menduplikasi elemen-elemen suatu vektor.


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi flipx() dan flipy() membalik urutan baris atau kolom suatu
matriks. Dengan kata lain, fungsi flipx() melakukan pembalikan secara
horizontal.


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk rotasi, Euler menyediakan rotleft() dan rotright().


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Sebuah fungsi khusus adalah drop(v,i), yang menghapus elemen-elemen
dengan indeks yang terdapat dalam i dari vektor v.


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Perlu dicatat bahwa vektor i dalam drop(v,i) merujuk pada indeks
elemen-elemen dalam v, bukan nilai dari elemen-elemen tersebut. Jika
Anda ingin menghapus elemen tertentu, Anda harus menemukan elemen
tersebut terlebih dahulu. Fungsi indexof(v,x) dapat digunakan untuk
menemukan elemen x di dalam vektor v yang telah diurutkan.


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti yang Anda lihat, tidak masalah untuk menyertakan indeks di
luar rentang (seperti 0), indeks ganda, atau indeks yang tidak
berurutan.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Terdapat beberapa fungsi khusus untuk mengatur diagonal atau untuk
menghasilkan matriks diagonal.


Kita mulai dengan matriks identitas.


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Kemudian, kita menetapkan diagonal bawah (-1) menjadi 1:4.


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perhatikan bahwa kami tidak mengubah matriks A. Kami memperoleh
matriks baru sebagai hasil dari setdiag().


Berikut adalah fungsi yang mengembalikan matriks tri-diagonal.


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal suatu matriks juga dapat diambil dari matriks tersebut. Untuk
mendemonstrasikannya, kami menyusun ulang vektor 1:9 menjadi matriks
3x3.


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita bisa mengekstrak diagonalnya.


\>d=getdiag(A,0)


    [1,  5,  9]

Contohnya, kita dapat membagi matriks tersebut dengan diagonalnya.
Bahasa matriks memastikan bahwa vektor kolom d diterapkan pada matriks
tersebut baris demi baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vektorisasi

Hampir semua fungsi di Euler juga dapat digunakan untuk masukan
matriks dan vektor, selama penggunaannya sesuai.


Misalnya, fungsi sqrt() menghitung akar kuadrat dari semua elemen
vektor atau matriks.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Dengan demikian, Anda dapat dengan mudah membuat tabel nilai. Ini
adalah salah satu cara untuk memplot suatu fungsi (cara lainnya adalah
dengan menggunakan ekspresi).


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan menggunakan ini serta operator titik dua `a:delta:b`, vektor
nilai-nilai fungsi dapat dibuat dengan mudah.


Pada contoh berikut, kita membuat vektor nilai `t[i]` dengan jarak 0,1
dari -1 hingga 1. Kemudian, kita membuat vektor nilai dari fungsi


\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT memperluas operator untuk skalar, vektor, dan matriks dengan cara
yang intuitif.


Sebagai contoh, perkalian antara vektor kolom dan vektor baris akan
menghasilkan matriks jika suatu operator diterapkan. Dalam contoh
berikut, v' merupakan vektor yang telah ditranspos (berupa vektor
kolom).


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perhatikan bahwa hal ini cukup berbeda dengan perkalian matriks.
Perkalian matriks dilambangkan dengan tanda titik "." di dalam EMT.


\>(1:5).(1:5)'


    55

Secara bawaan, vektor baris dicetak dalam format ringkas.


\>[1,2,3,4]


    [1,  2,  3,  4]

Untuk matriks, operator khusus . menyatakan perkalian matriks,
sedangkan A' menyatakan transpose. Matriks 1x1 dapat digunakan seperti
bilangan real.


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk mentransposisi matriks, kita menggunakan tanda apostrof.


\>v=1:4; v'


                1 
                2 
                3 
                4 

Jadi, kita dapat menghitung matriks A dikalikan dengan vektor b.


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perhatikan bahwa v tetap merupakan vektor baris. Jadi, v'.v berbeda
dengan v.v'.


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

v.v' menghitung norma v yang dikuadratkan untuk vektor baris v.
Hasilnya adalah vektor berukuran 1x1, yang berfungsi layaknya sebuah
bilangan riil.


\>v.v'


    30

Terdapat pula fungsi norma (beserta banyak fungsi lainnya dalam
Aljabar Linear).


\>norm(v)^2


    30

Operator dan fungsi mengikuti bahasa matriks Euler.


Berikut adalah ringkasan aturannya.


* 
Suatu fungsi yang diterapkan pada vektor atau matriks akan
* diterapkan pada setiap elemennya.


* 
Suatu operator yang bekerja pada dua matriks dengan ukuran yang sama
* akan diterapkan secara berpasangan pada elemen-elemen matriks
* tersebut.


* 
Jika kedua matriks memiliki dimensi yang berbeda, keduanya akan
* diperluas dengan cara yang logis sehingga memiliki ukuran yang sama.


Sebagai contoh, nilai skalar yang dikalikan dengan vektor berarti
nilai tersebut dikalikan dengan setiap elemen dalam vektor. Atau,
matriks yang dikalikan dengan vektor (menggunakan simbol *, bukan .)
akan menyebabkan vektor tersebut diperluas hingga seukuran matriksnya
melalui penggandaan (duplikasi).


Berikut ini adalah contoh sederhana yang menggunakan operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut adalah kasus yang lebih rumit. Perkalian antara vektor baris
dan vektor kolom akan memperluas kedua vektor tersebut melalui
penggandaan.


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perhatikan bahwa perkalian skalar menggunakan perkalian matriks, bukan
tanda *!


\>v.v'


    14

Terdapat banyak fungsi untuk matriks. Berikut adalah daftar
singkatnya. Anda disarankan untuk merujuk pada dokumentasi untuk
informasi lebih lanjut mengenai perintah-perintah ini.


  sum, prod menghitung jumlah dan hasil kali dari baris-baris matriks  
  cumsum, cumprod melakukan hal yang sama secara kumulatif  
  menghitung nilai ekstrem dari setiap baris  
  extrema mengembalikan vektor yang berisi informasi mengenai  

nilai-nilai ekstrem


  diag(A, i) mengembalikan diagonal ke-i


  setdiag(A, i, v) menetapkan nilai pada diagonal ke-i


  id(n) matriks identitas


  det(A) determinan


  charpoly(A) polinomial karakteristik


  eigenvalues(A) nilai-nilai eigen


\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

Operator : menghasilkan vektor baris dengan jarak yang sama, dan dapat menggunakan langkah tertentu.
size.


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor, terdapat operator "|" dan "_".


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen matriks diakses menggunakan "A[i,j]".


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

Untuk vektor baris atau kolom, v[i] merupakan elemen ke-i dari vektor
tersebut. Untuk matriks, operasi ini menghasilkan keseluruhan baris
ke-i dari matriks tersebut.


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks-indeks tersebut juga dapat berupa vektor baris indeks. :
melambangkan semua indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkatnya adalah dengan menghilangkan indeks tersebut
sepenuhnya.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk keperluan vektorisasi, elemen-elemen suatu matriks dapat diakses
seolah-olah elemen-elemen tersebut merupakan vektor.


\>A{4}


    4

Matriks juga dapat diratakan (diubah menjadi bentuk datar) menggunakan
fungsi redim(). Hal ini diimplementasikan dalam fungsi flatten().


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk menggunakan matriks sebagai tabel, mari kita kembalikan ke
format awal, lalu hitung tabel nilai sinus dan kosinus. Perlu dicatat
bahwa sudut dinyatakan dalam radian secara bawaan.


\>defformat; w=0°:45°:360°; w=w'; deg(w)


                0 
               45 
               90 
              135 
              180 
              225 
              270 
              315 
              360 

Sekarang kita menambahkan kolom-kolom ke suatu matriks.


\>M = deg(w)|w|cos(w)|sin(w)


                0             0             1             0 
               45      0.785398      0.707107      0.707107 
               90        1.5708             0             1 
              135       2.35619     -0.707107      0.707107 
              180       3.14159            -1             0 
              225       3.92699     -0.707107     -0.707107 
              270       4.71239             0            -1 
              315       5.49779      0.707107     -0.707107 
              360       6.28319             1             0 

Dengan menggunakan bahasa matriks, kita dapat menghasilkan beberapa
tabel untuk sejumlah fungsi sekaligus.


Dalam contoh berikut, kita menghitung $t_j^i$ untuk $i$ dari 1 hingga
$n$. Kita memperoleh sebuah matriks yang setiap barisnya merupakan
tabel $t^i$ untuk suatu nilai $i$ tertentu. Dengan kata lain, matriks
tersebut memiliki elemen-elemen $a_{i,j} = t_j^i$, dengan $1 \le j \le
101$ dan $1 \le i \le n$.


Fungsi yang tidak dapat memproses input berupa vektor perlu
"divektorisasi". Hal ini dapat dilakukan dengan menggunakan kata kunci
"map" dalam definisi fungsi tersebut. Dengan demikian, fungsi akan
dievaluasi untuk setiap elemen dari parameter vektor yang diberikan.


Fungsi integrasi numerik `integrate()` hanya dapat bekerja dengan
batas interval berupa skalar. Oleh karena itu, fungsi ini perlu
divektorisasi.


\>function map f(x) := integrate("x^x",1,x)


Kata kunci "map" melakukan vektorisasi terhadap fungsi tersebut. Kini,
fungsi itu dapat digunakan untuk vektor yang berisi angka-angka.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Submatriks dan Elemen Matriks

Untuk mengakses elemen matriks, gunakan notasi kurung siku.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses satu baris lengkap dari suatu matriks.


\>A[2]


    [4,  5,  6]

Dalam kasus vektor baris atau kolom, ini mengembalikan suatu elemen
dari vektor tersebut.


\>v=1:3; v[2]


    2

Untuk memastikan Anda mendapatkan baris pertama pada matriks 1xn
maupun mxn, tentukan semua kolom dengan menggunakan indeks kedua yang
kosong.


\>A[2,]


    [4,  5,  6]

Jika indeks berupa vektor indeks, Euler akan mengembalikan baris-baris
yang bersesuaian dari matriks tersebut.


Di sini, kita menginginkan baris pertama dan kedua dari A.


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat menyusun ulang A menggunakan vektor indeks. Lebih
tepatnya, di sini kita tidak mengubah A, melainkan menghitung versi A
yang telah disusun ulang.


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Trik indeks ini juga dapat diterapkan pada kolom.


Contoh ini memilih semua baris dari A serta kolom kedua dan ketiga.


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Untuk penyingkatan, ":" melambangkan semua indeks baris atau kolom.


\>A[:,3]


                3 
                6 
                9 

Sebagai alternatif, biarkan indeks pertama kosong.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga bisa mendapatkan baris terakhir dari A.


\>A[-1]


    [7,  8,  9]

Sekarang, mari kita ubah elemen-elemen A dengan menetapkan suatu
submatriks dari A ke nilai tertentu. Tindakan ini memang mengubah
matriks A yang tersimpan.


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat menetapkan suatu nilai ke sebuah baris dari A.


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan dapat melakukan penugasan ke submatriks jika ukurannya
sesuai.


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa jalan pintas diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Peringatan: Indeks yang berada di luar batas akan menghasilkan matriks
kosong atau pesan kesalahan, tergantung pada pengaturan sistem.
Pengaturan bawaannya adalah pesan kesalahan. Namun, perlu diingat
bahwa indeks negatif dapat digunakan untuk mengakses elemen-elemen
matriks dengan menghitung dari bagian akhir.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4]... A[4]... A[4]... A[4]... A[4] ...
        ^

# Sorting and Shuffling

Fungsi sort() mengurutkan vektor baris.


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Sering kali kita perlu mengetahui indeks dari vektor yang telah
diurutkan dalam kaitannya dengan vektor aslinya. Informasi ini dapat
digunakan untuk menyusun ulang vektor lain dengan cara yang sama.


Mari kita acak sebuah vektor.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks-indeks tersebut memuat urutan yang tepat dari v.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Ini juga berlaku untuk vektor string.


\>s=["a","d","e","a","aa","e"]


    a
    d
    e
    a
    aa
    e

\>{ss,ind}=sort(s); ss


    a
    a
    aa
    d
    e
    e

Seperti yang Anda lihat, posisi entri ganda tersebut agak acak.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi `unique` mengembalikan daftar elemen unik dari suatu vektor
yang telah diurutkan.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Ini juga berlaku untuk vektor string.


\>unique(s)


    a
    aa
    d
    e

# Aljabar Linear

EMT memiliki banyak fungsi untuk menyelesaikan sistem linear, sistem
jarang (sparse systems), atau masalah regresi.


Untuk sistem linear Ax=b, Anda dapat menggunakan algoritma Gauss,
matriks invers, atau pendekatan linear (linear fit). Operator A\b
menggunakan salah satu versi dari algoritma Gauss.


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

Sebagai contoh lain, kita membuat matriks berukuran 200x200 beserta
jumlah dari setiap barisnya. Kemudian, kita menyelesaikan persamaan
Ax=b dengan menggunakan matriks invers. Kita mengukur galat sebagai
penyimpangan maksimum seluruh elemen dari angka 1, yang tentu saja
merupakan solusi yang tepat.


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

Jika sistem tersebut tidak memiliki solusi, pendekatan linear akan
meminimalkan norma galat Ax-b.


\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Determinan matriks ini adalah 0.


\>det(A)


    0

# Matriks Simbolik

Maxima memiliki matriks simbolik. Tentu saja, Maxima dapat digunakan
untuk persoalan aljabar linear sederhana semacam itu. Kita dapat
mendefinisikan matriks untuk Euler dan Maxima menggunakan `&amp;:=`, lalu
menggunakannya dalam ekspresi simbolik. Format `[...]` yang lazim
digunakan untuk mendefinisikan matriks di Euler juga dapat dipakai
untuk mendefinisikan matriks simbolik.


\>A &= [a,1,1;1,a,1;1,1,a]; $A

\>$&det(A), $&factor(%)

\>$&invert(A) with a=0

\>A &= [1,a;b,2]; $A


Seperti semua variabel simbolik, matriks-matriks ini dapat digunakan
dalam ekspresi simbolik lainnya.


\>$&det(A-x\*ident(2)), $&solve(%,x)


Nilai-nilai eigen juga dapat dihitung secara otomatis. Hasilnya berupa
sebuah vektor yang memuat dua vektor: nilai-nilai eigen dan
multiplisitasnya.


\>$&eigenvalues([a,1;1,a])


Untuk mengekstrak vektor eigen tertentu, diperlukan pengindeksan yang
cermat.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


    
                                   [1, - 1]
    

Matriks simbolik dapat dievaluasi secara numerik di Euler, sama
seperti ekspresi simbolik lainnya.


\>A(a=4,b=5)


                1             4 
                5             2 

Dalam ekspresi simbolis, gunakan with.


\>$&A with [a=4,b=5]


Akses ke baris-baris matriks simbolik bekerja persis seperti pada
matriks numerik.


\>$&A[1]


Sebuah ekspresi simbolik dapat memuat penugasan. Dan hal itu mengubah
matriks A.


\>&A[1,1]:=t+1; $&A


Terdapat fungsi-fungsi simbolik di dalam Maxima untuk membuat vektor
dan matriks. Untuk hal ini, silakan merujuk pada dokumentasi Maxima
atau tutorial mengenai Maxima di dalam EMT.


\>v &= makelist(1/(i+j),i,1,3); $v


\>B &:= [1,2;3,4]; $B, $&invert(B)


Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi
lebih lanjut mengenai Maxima, silakan lihat pengantar tentang Maxima.


\>$&invert(B)()


               -2             1 
              1.5          -0.5 

Euler juga memiliki fungsi yang ampuh, yaitu xinv(), yang bekerja
lebih intensif dan menghasilkan hasil yang lebih akurat.


Perhatikan bahwa dengan menggunakan &amp;:=, matriks B telah didefinisikan
sebagai simbolik dalam ekspresi simbolik dan sebagai numerik dalam
ekspresi numerik. Dengan demikian, kita dapat menggunakannya di sini.


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Contohnya, nilai-nilai eigen dari A dapat dihitung secara numerik.


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

Atau secara simbolis. Lihat tutorial mengenai Maxima untuk perincian
lebih lanjut mengenai hal ini.


\>$&eigenvalues(@A)


# Nilai Numerik dalam Ekspresi Simbolik

Ekspresi simbolik hanyalah sebuah deret karakter yang memuat suatu
ekspresi. Jika kita ingin menetapkan nilai baik untuk ekspresi
simbolik maupun ekspresi numerik, kita harus menggunakan "&amp;:=".


\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

Masih terdapat perbedaan antara bentuk numerik dan bentuk simbolik.
Saat mengubah matriks ke dalam bentuk simbolik, pendekatan pecahan
akan digunakan untuk bilangan riil.


\>$&A


Untuk menghindari hal ini, tersedia fungsi "mxmset(variable)".


\>mxmset(A); $&A


Maxima juga dapat melakukan perhitungan dengan bilangan titik
mengambang (floating-point), bahkan dengan bilangan titik mengambang
presisi tinggi yang memiliki 32 digit. Akan tetapi, proses evaluasinya
jauh lebih lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


Presisi bilangan titik mengambang (floating point) yang besar dapat
diubah.


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Variabel numerik dapat digunakan dalam ekspresi simbolik apa pun
dengan menggunakan "@var".


Perlu dicatat bahwa hal ini hanya diperlukan jika variabel tersebut
telah didefinisikan menggunakan ":=" atau "=" sebagai variabel
numerik.


\>B:=[1,pi;3,4]; $&det(@B)


# Demo - Suku Bunga

Di bawah ini, kita menggunakan Euler Math Toolbox (EMT) untuk
menghitung suku bunga. Kita melakukannya secara numerik dan simbolik
untuk menunjukkan bagaimana Euler dapat digunakan untuk menyelesaikan
masalah dalam kehidupan nyata.


Misalkan modal awal yang dimiliki adalah 5000 (misalnya dalam dolar).


\>K=5000


    5000

Saat ini, misalkan suku bunga sebesar 3% per tahun. Mari kita
tambahkan satu tarif sederhana dan hitung hasilnya.


\>K\*1.03


    5150

Euler juga akan memahami sintaks berikut.


\>K+K\*3%


    5150

Namun, lebih mudah untuk menggunakan faktor tersebut


\>q=1+3%, K\*q


    1.03
    5150

Untuk jangka waktu 10 tahun, kita cukup mengalikan faktor-faktor
tersebut dan memperoleh nilai akhir dengan suku bunga majemuk.


\>K\*q^10


    6719.58189672

Untuk keperluan kita, kita dapat mengatur formatnya menjadi 2 digit di
belakang tanda titik desimal.


\>format(12,2); K\*q^10


        6719.58 

Mari kita cetak hasil tersebut, yang telah dibulatkan hingga 2 digit,
dalam sebuah kalimat lengkap.


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil antara dari tahun ke-1
hingga tahun ke-9? Untuk keperluan ini, bahasa matriks Euler sangatlah
membantu. Anda tidak perlu menulis perulangan, cukup masukkan saja


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana keajaiban ini bekerja? Pertama, ekspresi 0:10 menghasilkan
sebuah vektor bilangan bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Maka semua operator dan fungsi dalam Euler dapat diterapkan pada
vektor elemen demi elemen. Jadi


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

merupakan vektor faktor q^0 hingga q^10. Ini dikalikan dengan K,
sehingga kita memperoleh vektor nilai.


\>VK=K\*q^(0:10);


Tentu saja, cara yang realistis untuk menghitung suku bunga ini adalah
dengan melakukan pembulatan ke sen terdekat setelah setiap tahun. Mari
kita tambahkan fungsi untuk keperluan ini.


\>function oneyear (K) := round(K\*q,2)


Mari kita bandingkan kedua hasil tersebut, dengan dan tanpa
pembulatan.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Tidak ada rumus sederhana untuk tahun ke-n, sehingga kita harus
melakukan perulangan sepanjang tahun-tahun tersebut. Euler menyediakan
banyak solusi untuk hal ini.


Cara termudah adalah dengan menggunakan fungsi `iterate`, yang
menjalankan suatu fungsi tertentu secara berulang sebanyak jumlah kali
yang ditentukan.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kami dapat mencetaknya dengan cara yang mudah dipahami, menggunakan
format kami dengan jumlah tempat desimal yang tetap.


\>VKr'


        5000.00 
        5150.00 
        5304.50 
        5463.64 
        5627.55 
        5796.38 
        5970.27 
        6149.38 
        6333.86 
        6523.88 
        6719.60 

Untuk mendapatkan elemen tertentu dari vektor, kita menggunakan indeks
di dalam tanda kurung siku.


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

Menariknya, kita juga dapat menggunakan vektor indeks. Ingatlah bahwa
1:3 menghasilkan vektor [1,2,3].


Mari kita bandingkan elemen terakhir dari nilai-nilai yang telah
dibulatkan dengan nilai-nilai aslinya.


\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

Perbedaannya sangat kecil.


# Menyelesaikan Persamaan

Sekarang kita menggunakan fungsi yang lebih lanjut, yang menambahkan
sejumlah uang dengan tingkat tertentu setiap tahunnya.


\>function onepay (K) := K\*q+R


Kita tidak perlu menentukan q atau R untuk definisi fungsi tersebut.
Nilai-nilai ini baru perlu ditetapkan saat kita menjalankan
perintahnya. Kita memilih R=200.


\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Bagaimana jika kita mengeluarkan jumlah yang sama setiap tahun?


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Kita melihat bahwa jumlah uang tersebut berkurang. Jelas, jika kita
hanya memperoleh bunga sebesar 150 pada tahun pertama, namun menarik
keluar 200, maka kita akan mengalami pengurangan dana setiap tahunnya.


Bagaimana cara menentukan berapa tahun uang tersebut akan bertahan?
Untuk itu, kita perlu membuat sebuah perulangan (loop). Cara
termudahnya adalah dengan melakukan iterasi dalam jumlah yang cukup.


\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Dengan menggunakan bahasa matriks, kita dapat menentukan nilai negatif
pertama dengan cara berikut.


\>min(nonzeros(VKR<0))


          48.00 

Alasannya adalah karena `nonzeros(VKR&lt;0)` menghasilkan vektor indeks
`i` yang memenuhi kondisi `VKR[i]&lt;0`, sementara fungsi `min` akan
menentukan indeks terkecil di antaranya.


Karena penomoran indeks pada vektor selalu dimulai dari 1, maka
jawabannya adalah 47 tahun.


Fungsi `iterate()` memiliki satu keunggulan lain: fungsi ini dapat
menerima kondisi akhir sebagai argumen. Jika diberikan, fungsi
tersebut akan mengembalikan nilai akhir beserta jumlah iterasi yang
telah dilakukan.


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

Mari kita coba menjawab pertanyaan yang lebih ambigu. Andaikan kita
mengetahui bahwa nilainya adalah 0 setelah 50 tahun. Berapakah tingkat
bunganya?


Ini adalah pertanyaan yang hanya dapat dijawab secara numerik. Di
bawah ini, kita akan menurunkan rumus-rumus yang diperlukan. Anda akan
melihat bahwa tidak ada rumus sederhana untuk menentukan tingkat bunga
tersebut. Namun untuk saat ini, kita akan mencari solusi secara
numerik.


Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi
sebanyak n kali. Kita menyertakan semua parameter ke dalam fungsi
tersebut.


\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


Iterasinya sama seperti di atas


lateks: x_{n+1} = x_n \cdot \kiri(1+ \frac{P}{100}\kanan) + R


Namun, kita tidak lagi menggunakan nilai global R dalam ekspresi.
Fungsi seperti iterate() memiliki fitur khusus dalam Euler. Anda dapat
memberikan nilai variabel dalam ekspresi sebagai parameter bertitik
koma, dalam hal ini P dan R.


Selain itu, kita hanya tertarik pada nilai terakhir. Jadi, kita
mengambil indeks [-1].


Mari kita coba tes.


\>f(5000,-200,3,47)


         -19.83 

Sekarang kita dapat menyelesaikan masalah tersebut.


\>solve("f(5000,-200,x,50)",3)


           3.15 

Prosedur solve menyelesaikan ekspresi=0 terhadap variabel x. Jawabannya adalah 3,15%
per tahun. Kita menggunakan nilai awal 3% untuk algoritmanya. Fungsi solve()
selalu memerlukan nilai awal.


Kita dapat menggunakan fungsi yang sama untuk menjawab pertanyaan berikut: berapa banyak yang dapat kita
ambil setiap tahun agar modal awal habis setelah 20 tahun, dengan asumsi
suku bunga 3% per tahun?


\>solve("f(5000,x,3,20)",-200)


        -336.08 

Perhatikan bahwa jumlah tahun tidak dapat dicari dengan cara ini karena fungsi kita
mengasumsikan n berupa bilangan bulat.


## Penyelesaian Simbolik Masalah Suku Bunga

Kita dapat menggunakan bagian simbolik Euler untuk mempelajari masalah ini. First we define
fungsi onepay() secara simbolik.


\>function op(K) &= K\*q+R; $&op(K)


Sekarang kita dapat melakukan iterasi.


\>$&op(op(op(op(K)))), $&expand(%)


Kami melihat sebuah pola. Setelah n periode yang kita miliki


lateks: K_n = q^n K + R (1+q+\ldots+q^{n-1}) = q^n K +
\frac{q^n-1}{q-1} R


Rumus tersebut merupakan rumus jumlah deret geometri yang dikenalkan
oleh Maxima.


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


Bagian ini sedikit rumit. Jumlah deret dievaluasi dengan penanda "simpsum" untuk menyederhanakan
it to the quotient.


Mari kita buat fungsi untuk hal ini.


\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


Fungsi ini melakukan hal yang sama dengan fungsi f sebelumnya, tetapi lebih
effective.


\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

Sekarang kita dapat menggunakannya untuk mencari waktu n. Kapan modal kita habis? Perkiraan
awal kita adalah 30 tahun.


\>solve("fs(5000,-330,3,x)",30)


          20.51 

Jawaban ini menunjukkan bahwa nilainya menjadi negatif setelah 21 tahun.


Kita juga dapat menggunakan fitur simbolik Euler untuk menghitung rumus
payments.


Misalkan kita meminjam sebesar K dan membayar sebanyak n kali dengan jumlah R (dimulai setelah tahun pertama
) sehingga tersisa utang sebesar Kn pada saat pembayaran terakhir. Rumusnya
adalah sebagai berikut.


\>equ &= fs(K,R,P,n)=Kn; $&equ


Biasanya rumus ini dinyatakan dalam bentuk


\>equ &= (equ with P=100\*i); $&equ


Kita dapat menyelesaikan nilai R secara simbolik.


\>$&solve(equ,R)


Seperti terlihat dari rumusnya, fungsi ini menghasilkan galat titik mengambang
untuk i=0. Meskipun demikian, Euler tetap menggambarkannya.


Tentu saja, kita memiliki limit berikut.


\>$&limit(R(5000,0,x,10),x,0)


Jelas bahwa tanpa bunga, kita harus membayar kembali 10 angsuran masing-masing sebesar 500.


Persamaan tersebut juga dapat diselesaikan terhadap n. Hasilnya tampak lebih rapi jika kita menerapkan
simplification to it.


\>fn &= solve(equ,n) | ratsimp; $&fn


=====================================================================


## Latihan Aljabar dari PDF Algebra Exercises

## Penyelesaian contoh soal dengan EMT

Catatan: PDF berisi banyak sekali latihan (149 halaman). Bagian ini
memuat kumpulan soal representatif dari beberapa topik awal PDF.
Perintah simbolik diawali dengan $&amp; agar hasil ditampilkan dalam LaTeX.
Jalankan setiap baris perintah di EMT dengan menekan Enter.


---

1. Eksponen dan notasi ilmiah (Section R.2)
Soal 1: Sederhanakan x^(-5) * x^5.
Aturan: x^a * x^b = x^(a+b), sehingga hasilnya 1 (untuk x tidak nol).


\>$&ratsimp(x^(-5)\*x^5)


Hasil: 1


Soal 2: Sederhanakan (x^2*y^(-3))^2.


\>$&ratsimp((x^2\*y^(-3))^2)


Hasil: x^4/y^6


Soal 3: Ubah 16.500.000 ke notasi ilmiah.


\>16500000


    16500000.00 

Hasil numerik setara dengan 1.65*10^7.


\>1.65\*10^7


    16500000.00 

Pemeriksaan: kedua nilai sama.


\>16500000 == 1.65\*10^7


           1.00 

Soal 4: Ubah 0.000000437 ke notasi ilmiah.


\>4.37\*10^(-7)


           0.00 

Hasil: 4.37 x 10^(-7)


---

2. Operasi polinomial (Section R.3)
Soal 5: Jumlahkan (3x^2 - 2x + 2) dan (-5x^2 - 8x + 4).


\>$&expand((3\*x^2-2\*x+2)+(-5\*x^2-8\*x+4))


Hasil: -2*x^2 - 10*x + 6


Soal 6: Kalikan (x+3)(x-3).


\>$&expand((x+3)\*(x-3))


Hasil: x^2 - 9


Soal 7: Kalikan (2x+3y)(2x+y).


\>$&expand((2\*x+3\*y)\*(2\*x+y))


Hasil: 4*x^2 + 8*x*y + 3*y^2


---

3. Pemfaktoran (Section R.4)
Soal 8: Faktorkan x^2 - 8x + 12.


\>$&factor(x^2-8\*x+12)


Hasil: (x-6)(x-2)


Soal 9: Faktorkan 16x^2 - 9.


\>$&factor(16\*x^2-9)


Hasil: (4*x-3)(4*x+3)


Soal 10: Faktorkan x^3 - x^2 - 6x + 6.


\>$&factor(x^3-x^2-6\*x+6)


Hasil: (x-1)(x^2-6)


Soal 11: Faktorkan 9z^2 - 24z + 16.


\>$&factor(9\*z^2-24\*z+16)


Hasil: (3*z-4)^2


---

4. Persamaan linear dan kuadrat (Section R.5)
Soal 12: Selesaikan 7y - 1 = 23 - 5y.


\>$&solve(7\*y-1=23-5\*y,y)


Hasil: y = 2


Soal 13: Selesaikan x^2 + 6x + 5 = 0.


\>$&solve(x^2+6\*x+5=0,x)


Hasil: x = -5 atau x = -1


Soal 14: Selesaikan x^2 - 4x - 32 = 0.


\>$&solve(x^2-4\*x-32=0,x)


Hasil: x = -4 atau x = 8


Soal 15: Nyatakan P dari rumus A = P + Prt.
Pindahkan P ke satu ruas: A = P(1+rt), maka P = A/(1+rt).


\>$&solve(A=P+P\*r\*t,P)


Hasil: P = A/(r*t+1)


---

5. Pecahan aljabar (Section R.6)
Soal 16: Sederhanakan (x^2-4)/(x^2-4x+4).


\>$&factor((x^2-4)/(x^2-4\*x+4))


Hasil: (x+2)(x-2)/(x-2)^2 = (x+2)/(x-2), dengan x tidak sama dengan 2.


Soal 17: Sederhanakan (x^2-9)/(x^2+2x-3).


\>$&factor((x^2-9)/(x^2+2\*x-3))


Hasil setelah pemfaktoran: (x-3)(x+3)/((x+3)(x-1)).
Bentuk sederhananya (x-3)/(x-1), dengan x tidak sama dengan -3 atau 1.


---

6. Bentuk akar dan eksponen rasional (Section R.7)
Soal 18: Sederhanakan sqrt(72).


\>$&sqrt(72)


Bentuk akar sederhana: 6*sqrt(2).


Soal 19: Sederhanakan sqrt(x^2) dengan asumsi x real.
Secara umum sqrt(x^2)=abs(x), bukan selalu x.


\>$&sqrt(x^2)


Hasil simbolik dapat bergantung pada asumsi variabel yang digunakan.


Soal 20: Ubah x^(5/6)*x^(2/3) menjadi satu pangkat.


\>$&ratsimp(x^(5/6)\*x^(2/3))


Penjumlahan eksponen: 5/6 + 2/3 = 9/6 = 3/2, jadi x^(3/2).


---

7. Pengecekan hasil
Perintah berikut digunakan untuk memeriksa hasil pemfaktoran dengan
mengembangkan kembali bentuk faktornya.


\>$&expand((x-6)\*(x-2))


Hasilnya kembali menjadi x^2 - 8x + 12.


---

Ringkasan perintah simbolik yang digunakan:
expand(ekspresi)  : menjabarkan bentuk aljabar.
factor(ekspresi)  : memfaktorkan bentuk aljabar.
ratsimp(ekspresi) : menyederhanakan ekspresi rasional.
solve(persamaan,variabel) : mencari penyelesaian persamaan.
sqrt(ekspresi)    : menghitung atau menuliskan bentuk akar.


Catatan akhir:
Contoh-contoh di atas diambil dari topik dan soal yang tampak pada PDF
Algebra Exercises, terutama Section R.2 sampai R.7. Ini belum mencakup
seluruh soal pada PDF 149 halaman; soal lain dapat ditambahkan dengan
pola perintah yang sama sesuai topiknya.


