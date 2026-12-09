* EULER MATH TOOLBOX (EMT) UNTUK STATISTIKA
  Nama : Naifa Calya Ramadhani
  NIM  : 25030630058

* BAGIAN I: TERJEMAHAN NOTEBOOK EMT UNTUK STATISTIKA & PENJELASAN PERINTAH
  // Pada notebook ini, didemonstrasikan plot statistik utama, uji hipotesis, dan distribusi probabilitas
  // dalam Euler Math Toolbox (EMT).

* 1. Statistika Deskriptif Dasar dan Distribusi Normal
     // - median(M) : menghitung nilai tengah data setelah diurutkan (hasil = 999).
     // - mean(M)   : menghitung rata-rata aritmetika dari 10 data pada vektor M (hasil = 999.9).
     // - dev(M)    : menghitung simpangan baku sampel dengan pembagi n-1 (hasil = 2.7264).

> M=\[1000,1004,998,997,1002,1001,998,1004,998,997\]; ...
> median(M), mean(M), dev(M),
> aspect(1.75); boxplot(M):
>
> // Peluang suatu nilai lebih besar dari 1005 pada distribusi normal: P(X > 1005) = 1 - normaldis(...)
> print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")
>
> // Data tinggi badan pria: membuat histogram, tabel frekuensi, dan kurva normal berkelompok
> r=155.5:4:187.5; v=\[22,71,136,169,139,71,32,8\];
> plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\/"):
> T:=r\[1:8\]' | r\[2:9\]' | v'; writetable(T,labc=\["BB","BA","Frek"\])
> M=fold(r,\[0.5,0.5\])
> {m,d}=meandev(M,v); m, d,
> plot2d("qnormal(x,m,d)\*sum(v)\*4", xmin=min(r),xmax=max(r),thickness=3,add=1):

* 2. Pengolahan Tabel Data (Tables)
     // - readtable()    : membaca berkas teks dan menerjemahkan string kategorik menjadi kode numerik.
     // - tablecol()     : mengekstrak kolom sekaligus membuang baris yang mengandung nilai kosong (NAN).
     // - getstatistics(): menghitung frekuensi kemunculan tiap kategori unik / tabulasi silang.

> printfile("table.dat",4);
> mf:=\["m","f"\]; yn:=\["y","n"\]; ev:=strtokens("g vg m b vb");
> {MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);
> load over statistics;
> writetable(MT\[1:10\],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);
>
> ctok=\[2,4,5,7\]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);
> mean(tablecol(MT,6))
> {xu,count}=getstatistics(tablecol(MT,2)); xu, count,
> MT24=tablecol(MT,\[2,4\]); {xu1,xu2,count}=getstatistics(MT24\[1\],MT24\[2\]);
> writetable(count,labr=tok\[xu1\],labc=tok\[xu2\])

* 3. Distribusi Probabilitas Kontinu dan Diskrit
     // Penamaan fungsi distribusi di EMT:
     // - '...dis'    : CDF (misal chidis, bindis, normaldis)
     // - 'inv...dis' : invers CDF / kuantil (misal invchidis, invbindis)
     // - 'q...dis'   : fungsi densitas / PDF (misal qchidis, qnormal)
     // - '...cdis'   : komplemen ekor atas (misal chicdis)

> p=normal(1,1000); plot2d(p,distribution=20,style="\/"); plot2d("qnormal(x,0,1)",add=1):
> randpint(1,1000,\[0.4,0.1,0.5\]); getmultiplicities(1:3,%)
> normaldis(5,1,1.5)-normaldis(2,1,1.5)
> gauss("qnormal(x,1,1.5)",2,5)
> invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5*sqrt(1000))
> chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)
>
> // Simulasi dadu tidak setimbang (wrongdice), binomial, Clopper-Pearson, dan hipergeometrik
> wd = 0|((1:6)+\[-0.01,0.01,0,0,0,0\])/6
> function wrongdice (n,m) := find(wd,random(n,m))
> checkrandom(wrongdice(1,1000000))
> checkrandom(intrandom(1,1000000,6))
> bindis(410,1000,0.4)
> clopperpearson(410,1000)
> 2\*hypergeomsum(1,5,13,26)

* 4. Visualisasi dan Plotting Data Statistik
     // Demonstrasi beragam teknik visualisasi menggunakan data perolehan kursi pemilu Jerman (Bundestag) 1990-2013.

> tahun=\[1990,1994,1998,2002,2005,2009,2013\];
> partai=\["CDU/CSU","SPD","FDP","Gruene","Linke/PDS"\];
> A=\[319,239,79,8,17; 294,252,47,49,30; 245,298,43,47,36; 248,251,47,55,2; 226,222,61,51,54; 239,146,93,68,76; 311,193,0,63,64\];
> total=sum(A)'
>
> // statplot: grafik garis dan titik
> statplot(tahun,A\[,1\]',"b");
>
> // Diagram batang (columnsplot)
> columnsplot(A\[7\],partai);
> title("Kursi per partai, tiap seri = satu pemilu");
>
> // Plot multivariat (dataplot)
> plot2d(tahun,A',color=1:5,style="-",xl="Tahun",yl="Kursi",title="Plot multivariat kursi Bundestag");
> plot2d(tahun,A',>points,>add,color=1:5);
> labelbox(partai,styles="-",colors=1:5);
>
> // Batang 3D (columnsplot3d)
> columnsplot3d(A);
>
> // Diagram mosaik (mosaicplot)
> mosaicplot(A);
> title("Mosaik proporsi kursi per pemilu");
>
> // Diagram lingkaran (piechart)
> piechart(A\[7\],partai);
> title("Komposisi kursi Bundestag 2013");
> piechart(A\[6\],partai);
> title("Komposisi kursi Bundestag 2009");
>
> // Diagram pencar (scatter plot) dan garis regresi
> x=A\[,1\]'; y=A\[,2\]';
> plot2d(x,y,>points,style="o#",xl="Kursi CDU/CSU",yl="Kursi SPD",title="Scatter plot CDU/CSU vs SPD");
> p=polyfit(x,y,1)
> plot2d("polyval(p,x)",xmin=min(x),xmax=max(x),>add,color=blue);
> correl(x,y)

* 5. Regresi Linear dan Korelasi
     // Regresi linear menggunakan polyfit(x,y,1) tak terbobot maupun berbobot (weighted fit).

> x=1:10; y=\[2,3,1,5,6,3,7,8,9,8\];
> p=polyfit(x,y,1)
> w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))
> {MS,hd}:=readtable("table1.dat",tok2:=\["m","f"\]);
> cs:=MS\[,4:5\]'; ps:=polyfit(cs\[1\],cs\[2\],1)
> da:=mean(cs\[2\]-cs\[1\])
> correl(cs\[1\],cs\[2\]), rankcorrel(cs\[1\],cs\[2\])

* 6. Pembuatan Fungsi Baru & Simulasi Monte Carlo
     // Verifikasi distribusi jumlah mata 3 dadu (countways) dan galat baku rata-rata sampel 1/sqrt(n).

> cw=countways(3:18,3,6)
> longformat; 1/sqrt(10)
> M=normal(10000,10); dev(mean(M)')
> dev(median(M)')

* 7. Pengujian Hipotesis Statistik (Tests)
     // Semua fungsi pengujian statistik di EMT mengembalikan nilai-p (p-value).
     // Jika p-value < 0.05 (taraf signifikansi 5%), maka H0 ditolak.

> chitest(\[90,103,114,101,103,89\],dup(100,6)')
> s=200+normal(\[1,100\])*10; ttest(mean(s),dev(s),100,200)
> tcomparedata(normal(1,10),normal(1,10)+2)
> A=\[23,37,43,52,64,74;27,39,41,49,63,76\]; tabletest(A), contingency(A)
> varanalysis(x1,x2,x3)
> mediantest(a,b), ranktest(a,b)
> signtest(a,b), wilcoxon(a,b)

* 8. Perbandingan EMT dengan R serta Input/Output Berkas Data
     // Perbedaan sintaks R dan EMT: operator ':', penugasan '=' atau ':=', indeks negatif dari belakang vektor,
     // tipe data collection {{...}}, serta fungsi writematrix, readmatrix, strxfind, urlopen, dan writevar.

* BAGIAN II: URAIAN MATERI DAN LANDASAN TEORI STATISTIKA
  // 1. Statistika Deskriptif:
  //    - Mean: x_bar = (1/n) \* sum(x_i)
  //    - Median: nilai tengah data terurut (robust terhadap pencilan)
  //    - Simpangan Baku Sampel: s = sqrt( sum((x_i - x_bar)^2) / (n - 1) )
  //    - Boxplot & IQR: IQR = Q3 - Q1; pencilan jika < Q1 - 1.5*IQR atau > Q3 + 1.5*IQR
  // 2. Distribusi Probabilitas Kontinu dan Diskrit:
  //    - Normal N(mu, sigma^2), Eksponensial, Khi-Kuadrat (chi^2), Binomial B(n, p), dan Hipergeometrik.
  // 3. Analisis Regresi Linear dan Korelasi:
  //    - Model OLS Y_topi = b0 + b1*X, Korelasi Pearson r, dan Korelasi Peringkat Spearman rho.
  // 4. Pengujian Hipotesis Parametrik dan Nonparametrik:
  //    - ttest, tcomparedata, varanalysis (ANOVA), chitest, tabletest, mediantest, ranktest, signtest, wilcoxon.

* BAGIAN III: CONTOH PENYELESAIAN SOAL STATISTIKA MENGGUNAKAN EMT

* Soal 1: Statistika Deskriptif, Boxplot, dan Peluang Distribusi Normal
  // Data hambatan listrik (dalam Ohm) dari 12 sampel resistor:
  // a. Hitung median, rata-rata (mean), dan simpangan baku sampel.
  // b. Plot diagram kotak-garis (boxplot).
  // c. Peluang hambatan resistor lebih dari 102 Ohm: P(X > 102).

> R=\[98.5, 100.2, 99.8, 101.5, 100.0, 99.2, 102.1, 100.4, 98.9, 100.8, 99.5, 101.1\];
> med=median(R), ratarata=mean(R), sb=dev(R),
> aspect(1.75); boxplot(R):
> peluang=(1-normaldis(102,ratarata,sb))*100;
> print(peluang, 2, unit=" %")

* Soal 2: Distribusi Binomial dan Selang Kepercayaan Proporsi
  // Tingkat kelulusan historis p = 0.35 pada n = 200 peserta:
  // a. Peluang paling banyak 60 peserta lulus: P(X <= 60).
  // b. Selang kepercayaan 95% Clopper-Pearson jika 82 peserta lulus dari 200 peserta.

> p_maks60 = bindis(60, 200, 0.35)
> sk_95 = clopperpearson(82, 200)

* Soal 3: Analisis Regresi Linear dan Korelasi
  // Data lama waktu belajar per minggu (X) dan nilai ujian akhir Statistika (Y) dari 8 mahasiswa:
  // a. Persamaan garis regresi linear Y terhadap X menggunakan polyfit.
  // b. Koefisien korelasi Pearson, korelasi Spearman, dan diagram pencar beserta garis regresinya.

> X=\[4, 6, 7, 10, 12, 14, 15, 18\];
> Y=\[55, 62, 65, 74, 78, 85, 88, 94\];
> koef = polyfit(X, Y, 1)
> r_pearson = correl(X, Y), r_spearman = rankcorrel(X, Y)
> plot2d(X, Y, >points, xl="Jam Belajar (X)", yl="Nilai Ujian (Y)");
> plot2d("evalpoly(x, koef)", color=red, >add):

* Soal 4: Pengujian Hipotesis (ANOVA Satu Arah & Uji Tabel Kontingensi)
  // a. Uji ANOVA satu arah (varanalysis) membandingkan tiga metode pembelajaran (Metode A, B, dan C).
  // b. Uji independensi tabel kontingensi (tabletest & contingency) pada matriks K.

> A=\[72, 75, 70, 74, 71\]; B=\[82, 85, 80, 84, 83\]; C=\[76, 78, 75, 79, 77\];
> mean(A), mean(B), mean(C)
> p_anova = varanalysis(A, B, C)
> K=\[30, 15, 25; 10, 25, 15\];
> p_tabel = tabletest(K), koef_kont = contingency(K)