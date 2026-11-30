# MENGGAMBAR KURVA DAN GRAFIK 3D DENGAN EMT
Nama: Afa'iz Raditya Kharisna Ilham


NIM: 25030630102


Notebook ini membahas teori dan praktik visualisasi tiga dimensi (3D)
menggunakan EMT (Euler Mathematical Toolbox). Semua penjelasan dalam
notebook ini menggunakan bahasa Indonesia. Jalankan setiap blok kode
secara berurutan. Perintah plot3d menghasilkan grafik pada jendela
keluaran EMT.


================================================================ 1.
TUJUAN PEMBELAJARAN
================================================================
Setelah mempelajari notebook ini, mahasiswa diharapkan mampu: 1.
Menjelaskan perbedaan kurva ruang, permukaan, dan permukaan implisit.
2. Menggambar grafik fungsi dua variabel z=f(x,y). 3. Mengatur domain,
kerapatan kisi, sudut pandang, warna, dan garis kontur. 4. Menggambar
kurva parametrik dan permukaan parametrik. 5. Memahami permukaan hasil
rotasi serta menerapkan visualisasi pada    contoh aljabar, kalkulus,
dan trigonometri.


================================================================ 2.
LANDASAN TEORI: OBJEK GEOMETRI 3D
================================================================ Dalam
koordinat Kartesius ruang, sebuah titik ditulis (x,y,z). Kurva ruang
biasanya dinyatakan secara parametrik:     x=x(t), y=y(t), z=z(t),   t
dalam suatu interval. Permukaan dapat dinyatakan sebagai grafik fungsi
dua variabel:     z=f(x,y),   (x,y) dalam D subset R^2. Permukaan juga
dapat dinyatakan secara parametrik:     X=X(u,v), Y=Y(u,v), Z=Z(u,v).
Bentuk implisit dinyatakan dengan persamaan:     F(x,y,z)=0.


Grafik z=f(x,y) memetakan setiap pasangan (x,y) pada domain D ke
ketinggian z. Domain, rentang nilai, skala sumbu, dan sudut pandang
memengaruhi tampilan. Grafik komputer menghitung nilai pada
titik-titik kisi; nilai-nilai itu kemudian dihubungkan menjadi jaring
poligon. Nilai n yang lebih besar biasanya membuat permukaan lebih
halus, tetapi waktu komputasi juga bertambah.


Garis kontur adalah himpunan titik pada bidang xy yang memenuhi
f(x,y)=k untuk suatu konstanta k. Kontur membantu memperlihatkan
ketinggian tanpa hanya mengandalkan perspektif tiga dimensi.


================================================================ 3.
PENGENALAN PERINTAH plot3d
================================================================
Bentuk dasar untuk menggambar z=f(x,y):     plot3d("ekspresi", xmin,
xmax, ymin, ymax) atau gunakan r untuk domain persegi simetris [-r,r]
x [-r,r]. Parameter penting: - a,b,c,d: batas domain x dan y; - r:
setengah panjang domain persegi yang berpusat di (0,0); - n: jumlah
subinterval/perincian komputasi; - grid: jumlah garis kisi yang
terlihat; - angle dan height: sudut pandang; - zoom dan distance:
pembesaran dan jarak pandang; - &gt;hue: pewarnaan permukaan dengan
pencahayaan; - &gt;contour: menambahkan garis kontur; - &gt;spectral:
pewarnaan spektral untuk membedakan ketinggian; - frame=false atau
&lt;frame: menyembunyikan bingkai (bergantung sintaks).


CONTOH 1. Grafik paraboloid z=x^2+y^2. Soal: Gambarkan permukaan
z=x^2+y^2 pada -3&lt;=x&lt;=3 dan -3&lt;=y&lt;=3. Penjelasan: Karena z merupakan
jumlah dua kuadrat, z&gt;=0 dan nilai minimumnya 0 di titik (0,0,0).
Permukaan membuka ke atas dan memiliki kontur berupa lingkaran
x^2+y^2=k.


\>plot3d("x^2+y^2",a=-3,b=3,c=-3,d=3,\>spectral,\>contour,n=60):


CONTOH 2. Gelombang yang dipadukan dengan parabola.
Soal: Gambarkan z=x^2+sin(y) untuk -3&lt;=x&lt;=3 dan 0&lt;=y&lt;=6*pi.
Penjelasan: Komponen x^2 menaikkan permukaan saat |x| membesar,
sedangkan sin(y) menghasilkan gelombang periodik sepanjang arah y.


\>plot3d("x^2+sin(y)",-3,3,0,6\*pi,n=70,\>hue,\>contour):


CONTOH 3. Permukaan bergelombang dengan amplitudo yang berubah.
Soal: Gambarkan z=x^2+x sin(y).
Penjelasan: Faktor x di depan sin(y) membuat amplitudo gelombang
berubah terhadap x. Untuk x=0, suku gelombang lenyap.


\>plot3d("x^2+x\*sin(y)",-3,3,0,6\*pi,n=70,\>spectral):


================================================================
4. MEMILIH DOMAIN, KERAPATAN, DAN SUDUT PANDANG
================================================================
Domain menentukan bagian permukaan yang terlihat. Jangan memilih domain
terlalu sempit sehingga bentuk penting terpotong, atau terlalu luas
sehingga detail sulit diamati. Parameter n menentukan perincian hitung,
sedangkan grid mengatur garis kisi yang ditampilkan.


CONTOH 4. Lonceng Gauss.
Soal: Gambarkan z=exp(-(x^2+y^2)/5) pada domain [-4,4] x [-4,4].
Penjelasan: Nilai maksimum z=1 terjadi di pusat; nilai mendekati nol
ketika jarak dari pusat bertambah. Permukaan simetris terhadap sumbu z.


\>plot3d("exp(-(x^2+y^2)/5)",r=4,n=80,grid=12,\>hue,\>contour,angle=35°,height=25°):


CONTOH 5. Mengubah orientasi tampilan.
Soal: Tampilkan z=x^2+y dengan sudut pandang berbeda.
Penjelasan: Mengubah angle dan height hanya mengubah sudut kamera,
bukan persamaan matematis permukaan.


\>plot3d("x^2+y",r=3,angle=pi/2,height=0,zoom=2.5):


================================================================
5. GARIS KONTUR DAN PETA KETINGGIAN
================================================================
Kontur untuk ketinggian k memenuhi f(x,y)=k. Jika kontur berdekatan,
permukaan berubah cepat; jika berjauhan, perubahan ketinggian lebih
lambat. EMT dapat menentukan level secara otomatis atau memakai daftar
level tertentu melalui parameter level.


CONTOH 6. Kontur paraboloid hiperbolik.
Soal: Gambarkan z=x^2-y^2 beserta kontur pada [-3,3] x [-3,3].
Penjelasan: Titik asal adalah titik pelana: sepanjang sumbu x permukaan
naik, sedangkan sepanjang sumbu y permukaan turun.


\>plot3d("x^2-y^2",r=3,level=-6:1:6,\>contour,\>spectral,n=80):


CONTOH 7. Permukaan eksponensial.
Soal: Gambarkan z=exp(x*y) pada domain [-2,2] x [-2,2].
Penjelasan: Ketika xy positif, nilai fungsi lebih besar dari 1; ketika
xy negatif, nilainya antara 0 dan 1. Perhatikan perbedaan pada kuadran.


\>plot3d("exp(x\*y)",r=2,n=70,\>contour,color=green):


================================================================
6. GRAFIK POLAR UNTUK FUNGSI DUA VARIABEL
================================================================
Pada plot polar EMT, fungsi tetap ditulis dalam variabel x dan y,
tetapi tampilan menggunakan susunan radial. Hal ini berguna untuk
fungsi yang hanya bergantung pada x^2+y^2, yakni jarak kuadrat dari pusat.


CONTOH 8. Permukaan radial yang menurun.
Soal: Gambarkan z=1/(x^2+y^2+1).
Penjelasan: Fungsi mencapai 1 di pusat dan menurun secara radial menuju
nol. Kesimetrian radial tampak jelas dalam mode polar.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar,\>hue,\>contour,n=100,zoom=3):


CONTOH 9. Riak radial teredam.
Soal: Gambarkan z=e^(-r/2) cos(r), dengan r=x^2+y^2.
Penjelasan: Amplitudo mengecil saat r membesar. Dalam contoh ini,
variabel fungsi didefinisikan sebagai f(r), kemudian dipanggil dengan
r=x^2+y^2. Jika riak ingin berjarak menurut radius biasa, gunakan
sqrt(x^2+y^2) sebagai argumen.


\>function f(r) := exp(-r/2)\*cos(r);

\>plot3d("f(sqrt(x^2+y^2))",r=5,\>polar,\>contour,n=100,zoom=3):


================================================================
7. KURVA RUANG PARAMETRIK
================================================================
Kurva ruang ditentukan oleh tiga fungsi parameter:
    x=x(t), y=y(t), z=z(t).
Parameter t bergerak pada interval tertentu dan menghasilkan titik-titik
yang membentuk kurva. Dalam EMT, hitung vektor koordinat lalu gunakan
plot3d(x,y,z,&gt;wire) agar titik-titik dihubungkan menjadi kurva.


CONTOH 10. Heliks.
Soal: Gambarkan x=cos(t), y=sin(t), z=t/(2*pi), 0&lt;=t&lt;=4*pi.
Penjelasan: Proyeksi kurva pada bidang xy adalah lingkaran satuan.
Sementara z meningkat secara linear, kurva naik membentuk heliks.


\>t=linspace(0,4\*pi,800);

\>plot3d(cos(t),sin(t),t/(2\*pi),\>wire,linewidth=3,wirecolor=blue,zoom=3):


CONTOH 11. Kurva ruang bergelombang.
Soal: Gambarkan x=sin(t), y=cos(t), z=t/10 untuk 0&lt;=t&lt;=8*pi.
Penjelasan: Kurva berputar mengelilingi sumbu z sambil naik perlahan.


\>t=linspace(0,8\*pi,600);

\>plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


================================================================
8. PERMUKAAN PARAMETRIK
================================================================
Permukaan parametrik ditentukan oleh X(u,v), Y(u,v), dan Z(u,v).
Dua parameter menyapu suatu daerah parameter; hasilnya adalah permukaan
dalam ruang. Metode ini dapat menggambar bola, torus, dan permukaan yang
tidak dapat dituliskan secara sederhana sebagai z=f(x,y).


CONTOH 12. Bola satuan.
Soal: Parametrisasi bola menggunakan
x=cos(s)cos(t), y=cos(s)sin(t), z=sin(s),
dengan 0&lt;=t&lt;=2*pi dan -pi/2&lt;=s&lt;=pi/2.
Penjelasan: Semua titik memenuhi x^2+y^2+z^2=1. Parameter t adalah
sudut mengelilingi sumbu z, sedangkan s menentukan lintang.


\>t=linspace(0,2\*pi,180); s=linspace(-pi/2,pi/2,90)';

\>x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s);

\>plot3d(x,y,z,\>hue,<frame,grid=[10,20],zoom=3):


CONTOH 13. Torus.
Soal: Gambarkan torus dengan jari-jari utama 3 dan jari-jari tabung 1:
X=(3+u cos(v))cos(v), Y=(3+u cos(v))sin(v), Z=u sin(v),
dengan u dalam [-1,1] dan v dalam [0,2*pi].
Penjelasan: Permukaan menyerupai donat. Parameter u bergerak melintasi
penampang tabung, sedangkan v mengelilingi pusat torus.


\>u=linspace(-1,1,50); v=linspace(0,2\*pi,100)';

\>X=(3+u\*cos(v))\*cos(v); Y=(3+u\*cos(v))\*sin(v); Z=u\*sin(v);

\>plot3d(X,Y,Z,\>hue,<frame,zoom=2.5):


================================================================
9. PERMUKAAN IMPLISIT
================================================================
Permukaan implisit adalah himpunan semua titik yang memenuhi F(x,y,z)=0.
Berbeda dari z=f(x,y), permukaan implisit dapat memiliki beberapa nilai
z untuk pasangan (x,y) yang sama. Opsi implicit pada EMT memvisualisasikan
irisan-irisan permukaan pada bidang koordinat.


CONTOH 14. Bola sebagai permukaan implisit.
Soal: Gambarkan x^2+y^2+z^2=1, atau F=x^2+y^2+z^2-1=0.
Penjelasan: Himpunan penyelesaian adalah bola berjari-jari satu berpusat
di titik asal. Pengaturan rentang setiap sumbu membantu menampilkan bola.


\>plot3d("x^2+y^2+z^2-1",xmin=-1.2,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.2,\>implicit,zoom=2.5):


CONTOH 15. Permukaan implisit campuran.
Soal: Visualisasikan x^2+y^3+zy=1, yakni F=x^2+y^3+zy-1=0.
Penjelasan: Karena terdapat suku z*y, hubungan z terhadap x dan y tidak
harus tunggal. Tampilan implisit memperlihatkan bagian permukaan yang
memenuhi persamaan di dalam kotak domain yang dipilih.


\>plot3d("x^2+y^3+z\*y-1",r=3,implicit=3,zoom=2.5):


================================================================
10. PERMUKAAN HASIL ROTASI
================================================================
Jika kurva diputar terhadap suatu sumbu, kurva tersebut menyapu permukaan.
Sebagai contoh, memutar z=f(x) terhadap sumbu x dapat menghasilkan
permukaan dengan penampang melingkar. Dalam EMT, parameter rotate
menyediakan cara ringkas untuk memutar grafik satu variabel.


CONTOH 16. Parabola diputar menjadi paraboloid.
Soal: Putar kurva z=x^2+1 pada interval -2&lt;=x&lt;=2.
Penjelasan: Rotasi kurva terhadap sumbu yang dipilih menghasilkan
permukaan putar; perhatikan bahwa pilihan sumbu rotasi menentukan
bentuk geometrisnya.


\>plot3d("x^2+1",a=-2,b=2,rotate=1,grid=10):


CONTOH 17. Setengah lingkaran diputar.
Soal: Gambarkan z=sqrt(25-x^2), 0&lt;=x&lt;=5, lalu rotasikan.
Penjelasan: Persamaan asal memenuhi x^2+z^2=25 pada setengah lingkaran.
Rotasi terhadap sumbu yang sesuai menghasilkan permukaan bola atau
bagian bola, bergantung pada interval dan sumbu rotasi.


\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


================================================================
11. CONTOH KALKULUS: TITIK KUNCI DAN BENTUK PERMUKAAN
================================================================
Turunan parsial f_x dan f_y dapat digunakan untuk mencari titik stasioner.
Titik stasioner memenuhi f_x=0 dan f_y=0. Namun, bentuk grafik perlu
diperiksa bersama turunan kedua atau dengan mengamati irisan permukaan.


CONTOH 18. Minimum fungsi kuadrat.
Soal: Gambarkan f(x,y)=x^2+2*y^2 dan tentukan titik minimumnya.
Teori: f_x=2x dan f_y=4y; keduanya nol pada (0,0). Karena
f(x,y)&gt;=0, nilai minimum adalah f(0,0)=0. Grafik adalah paraboloid
eliptik yang lebih curam pada arah y.


\>plot3d("x^2+2\*y^2",r=3,\>spectral,\>contour,n=80):


CONTOH 19. Titik pelana. Soal: Gambarkan f(x,y)=x^2-y^2. Teori:
Gradien nol di titik asal, tetapi f(x,0)=x^2 naik dan f(0,y)=-y^2
turun. Karena itu titik asal bukan maksimum atau minimum, melainkan
titik pelana.


\>plot3d("x^2-y^2",r=3,\>hue,\>contour,n=80):


CONTOH 20. Fungsi trigonometri dua variabel.
Soal: Gambarkan f(x,y)=sin(x)cos(y) untuk -2*pi&lt;=x,y&lt;=2*pi.
Penjelasan: Fungsi periodik pada kedua arah. Nilai fungsi berada pada
interval [-1,1], sehingga permukaan membentuk pola gelombang berulang.


\>plot3d("sin(x)\*cos(y)",a=-2\*pi,b=2\*pi,c=-2\*pi,d=2\*pi,n=100,\>spectral,\>contour):


================================================================
12. DATA TITIK, KISI, DAN PERMUKAAN DARI DATA
================================================================
plot3d juga dapat menerima tiga vektor koordinat untuk awan titik,
atau tiga matriks X,Y,Z untuk permukaan. Pastikan ukuran matriks
koordinat konsisten. Data hasil pengukuran dapat divisualisasikan dengan
cara yang sama setelah disiapkan sebagai matriks.


CONTOH 21. Awan titik acak dalam ruang.
Soal: Buat 300 titik acak dengan koordinat x,y,z.
Penjelasan: Titik-titik tersebar dalam ruang dan tidak dihubungkan.


\>n=300;

\>plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


CONTOH 22. Permukaan dari kisi data.
Soal: Buat kisi x,y dan hitung z=x*y.
Penjelasan: Nilai z dihitung untuk setiap pasangan titik pada kisi.
Hasilnya adalah permukaan pelana karena tanda xy berubah menurut kuadran.


\>x=-2:0.1:2; y=x'; z=x\*y;

\>plot3d(x,y,z,grid=10,\>hue,\>contour):


================================================================
13. TIPS PEMECAHAN MASALAH
================================================================
1. Jika grafik terlalu kasar, naikkan n, misalnya menjadi 80 atau 100.
2. Jika proses terlalu lambat, kecilkan n atau persempit domain.
3. Jika permukaan terpotong, periksa xmin/xmax, ymin/ymax, zmin/zmax.
4. Jika bentuk sulit dibaca, ubah angle, height, zoom, dan color.
5. Gunakan kontur untuk memahami nilai fungsi dan pola perubahan.
6. Untuk kurva parametrik, pastikan semua vektor koordinat berukuran sama.
7. Untuk permukaan parametrik, perhatikan orientasi vektor baris/kolom
   agar operasi matriks membentuk kisi koordinat yang diharapkan.
8. Fungsi dengan pangkat pecahan atau penyebut nol perlu domain yang
   sesuai agar tidak menghasilkan nilai kompleks atau tak terdefinisi.


================================================================
14. LATIHAN MANDIRI
================================================================
Latihan A. Gambarkan z=x^2-y^2 pada domain [-4,4]^2 dan bandingkan
tampilan dengan dan tanpa garis kontur.
Latihan B. Gambarkan z=sin(sqrt(x^2+y^2)) pada domain [-8,8]^2.
Jelaskan mengapa pola kontur berbentuk lingkaran.
Latihan C. Gambarkan kurva x=cos(t), y=sin(t), z=sin(3t), 0&lt;=t&lt;=4*pi.
Latihan D. Gambarkan permukaan z=xy dengan warna spektral dan jelaskan
perbedaan tanda z di tiap kuadran.
Latihan E. Gambarkan elipsoid x^2/4+y^2/9+z^2=1 sebagai permukaan implisit.


================================================================
15. RINGKASAN
================================================================
Fungsi z=f(x,y) cocok untuk permukaan yang merupakan grafik satu nilai.
Kurva ruang lebih mudah dibuat dari parameter tunggal t, sedangkan
permukaan parametrik menggunakan dua parameter. Persamaan F(x,y,z)=0
digunakan untuk permukaan implisit. Pemilihan domain, resolusi kisi,
kontur, warna, dan sudut pandang merupakan bagian penting dari visualisasi.


Bacaan lanjutan yang disarankan:
- James Stewart, Calculus: Early Transcendentals, bagian fungsi multivariabel
  dan grafik permukaan.
- George B. Thomas dkk., Thomas' Calculus, bagian geometri ruang dan
  kalkulus diferensial multivariabel.
- Howard Anton, Irl Bivens, Stephen Davis, Calculus, bagian fungsi beberapa
  variabel dan permukaan kuadrik.
- Buku aljabar linear/geometri analitik untuk persamaan bola, elipsoid,
  paraboloid, hiperboloid, dan permukaan kuadrik.


Catatan: sintaks tertentu dapat sedikit berbeda menurut versi EMT yang
digunakan. Jika suatu opsi tidak dikenali, periksa bantuan lokal EMT
untuk fungsi plot3d dan sesuaikan parameter tanpa mengubah persamaan.


