# ANALISIS RESPONS TERMAL BATERAI LITHIUM-ION
## Tugas Kelompok Metode Numerik – Kelompok 5

**Universitas Esa Unggul**

---

## 1. Identitas Kelompok

**Mata Kuliah:** Metode Numerik  
**Kelompok:** 5  
**Topik:** Analisis Respons Termal Komponen Mesin atau Elektronik

**Anggota Kelompok:**

1. Irfan Kamal Saputra
2. Rizky Alamsyah Tanjung
3. Habiby
4. Revangga Dwi Surya Kharisma Putra

---

## 2. Latar Belakang

Komponen elektronik seperti baterai lithium-ion dapat mengalami kenaikan suhu ketika beroperasi. Perubahan suhu tersebut dipengaruhi oleh panas yang dihasilkan di dalam komponen dan proses pelepasan panas ke lingkungan.

Analisis respons termal diperlukan untuk memahami perubahan suhu terhadap waktu. Dengan mengetahui karakteristik termal suatu komponen, perubahan suhu selama proses pemanasan dapat diperkirakan melalui model matematis dan metode numerik.

Pada proyek ini dilakukan simulasi respons termal baterai lithium-ion dalam kondisi pemanasan untuk menganalisis perubahan suhu selama periode waktu tertentu.

## 3. Tujuan Proyek

Tujuan dari proyek ini adalah:

1. Menentukan komponen elektronik yang akan dianalisis, yaitu baterai lithium-ion.
2. Menganalisis perubahan suhu baterai terhadap waktu selama proses pemanasan.
3. Menyusun model matematis yang menggambarkan respons termal baterai.
4. Menentukan parameter model menggunakan regresi nonlinear.
5. Menyelesaikan persamaan diferensial menggunakan metode numerik.
6. Membandingkan hasil metode Euler, Runge-Kutta Orde 4, dan solusi analitik.
7. Menentukan perkiraan waktu ketika suhu mencapai target 40°C menggunakan metode Bisection.

## 4. Komponen dan Kondisi Operasi

**Komponen:** Baterai Lithium-Ion

**Kondisi operasi:** Pemanasan.

**Waktu simulasi:** 600 detik.

**Suhu awal:** 25°C.

**Target suhu analisis:** 40°C.

Simulasi dilakukan untuk mengetahui perubahan suhu baterai dari kondisi awal hingga akhir waktu pengamatan.

Catatan: Target 40°C digunakan sebagai ambang analisis dalam simulasi, bukan sebagai batas aman universal untuk seluruh jenis baterai lithium-ion.

## 5. Data dan Model Matematis

Data yang digunakan berupa data ilustrasi hubungan antara waktu dan suhu baterai untuk keperluan simulasi komputasi.

Model matematis yang digunakan berdasarkan keseimbangan energi termal adalah:

\[
C_{th}\frac{dT}{dt}=Q_{gen}-hA(T-T_a)
\]

Persamaan tersebut dapat ditulis menjadi:

\[
\frac{dT}{dt}=
\frac{Q_{gen}-hA(T-T_a)}{C_{th}}
\]

Keterangan:

- \(T\) = suhu baterai (°C).
- \(T_a\) = suhu lingkungan (°C).
- \(Q_{gen}\) = laju panas yang dihasilkan (W).
- \(hA\) = koefisien perpindahan panas total (W/°C).
- \(C_{th}\) = kapasitas termal (J/°C).

### Model Regresi Nonlinear

Untuk menyesuaikan model dengan data suhu, digunakan persamaan:

\[
T(t)=T_a+\Δ T(1-e^{-t/\tau})
\]

Keterangan:

- \(\Delta T\) = perubahan suhu berdasarkan model.
- \(\tau\) = konstanta waktu termal (detik).

Regresi nonlinear digunakan untuk menentukan parameter model berdasarkan data waktu dan suhu.

Hubungan parameter yang digunakan:

\[
hA=\frac{C_{th}}{\tau}
\]

\[
Q_{gen}=hA\Delta T
\]

Nilai parameter hasil regresi ditampilkan dalam notebook simulasi.

## 6. Metode Numerik yang Digunakan

Dalam proyek ini digunakan beberapa metode numerik yang saling melengkapi.

### A. Regresi Nonlinear

Digunakan untuk menentukan parameter model berdasarkan data suhu terhadap waktu sehingga model matematis dapat disesuaikan dengan data ilustrasi.

### B. Metode Euler

Metode Euler digunakan untuk menyelesaikan persamaan diferensial secara numerik dengan pendekatan bertahap.

Rumus:

\[
T_{n+1}=T_n+\Delta t f(T_n)
\]

Metode ini digunakan untuk memperkirakan perubahan suhu baterai selama 600 detik.

### C. Metode Runge-Kutta Orde 4 (RK4)

Metode RK4 digunakan untuk memperoleh pendekatan numerik dengan memperhitungkan empat estimasi kemiringan pada setiap langkah perhitungan.

Rumus:

\[
T_{n+1}=T_n+\frac{\Delta t}{6}
(k_1+2k_2+2k_3+k_4)
\]

Metode RK4 digunakan sebagai pembanding terhadap hasil metode Euler.

### D. Metode Bisection

Metode Bisection digunakan untuk mencari waktu ketika suhu baterai mencapai target 40°C.

Fungsi yang digunakan:

\[
f(t)=T(t)-40
\]

Proses dilakukan dengan membagi interval waktu secara berulang hingga diperoleh perkiraan waktu yang memenuhi toleransi perhitungan.

### E. Solusi Analitik

Solusi analitik digunakan sebagai pembanding hasil metode numerik untuk mengetahui kedekatan hasil perhitungan Euler dan RK4 terhadap model matematis.

## 7. Hasil Simulasi dan Perbandingan

Berdasarkan hasil simulasi, diperoleh suhu akhir sebagai berikut:

| Metode | Suhu Akhir |
|---|---:|
| Euler | 42,6892°C |
| RK4 | 42,6803°C |
| Solusi Analitik | 42,6803°C |

### Hasil Metode Bisection

Berdasarkan perhitungan metode Bisection diperoleh:

| Keterangan | Hasil |
|---|---:|
| Target suhu | 40°C |
| Waktu pencapaian | 384,9839 detik |
| Jumlah iterasi | 22 |
| Suhu hasil | 40,0000°C |

### Analisis Perbandingan

Selisih suhu akhir metode Euler terhadap solusi analitik:

\[
E=|42,6892-42,6803|
\]

\[
E=0,008855^\circ C
\]

Hasil tersebut menunjukkan bahwa metode RK4 memberikan hasil yang lebih dekat menggunakan solusi analitik dibandingkan dengan metode Euler.

Berdasarkan simulasi, baterai mencapai target suhu 40°C pada waktu sekitar 384,9839 detik.

## 8. Grafik Simulasi

Grafik digunakan untuk memperlihatkan perubahan suhu baterai terhadap waktu serta membandingkan hasil pendekatan numerik dengan model matematis.

Grafik yang dihasilkan dalam notebook meliputi:

1. Grafik data suhu terhadap waktu.
2. Grafik hasil simulasi metode Euler.
3. Grafik hasil simulasi metode RK4.
4. Grafik perbandingan RK4 dengan solusi analitik.
5. Grafik perbandingan suhu akhir ketiga metode.

Seluruh grafik dan hasil perhitungan dapat dilihat pada notebook Google Colab yang tersedia di repository ini.

## 9. Teknologi dan Library

Proyek ini menggunakan:

- Python sebagai bahasa pemrograman.
- Google Colab sebagai lingkungan pemrograman.
- NumPy untuk perhitungan numerik.
- Matplotlib untuk visualisasi grafik.
- SciPy untuk proses regresi nonlinear.

## 10. Struktur Repository

```text
kelompok-5-metode-numerik/
│
├── README.md
│
└── Simulasi_Termal_Baterai_Kelompok_5.ipynb
```

## 11. Cara Menjalankan Program

1. Buka file
