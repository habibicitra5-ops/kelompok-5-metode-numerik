# ANALISIS RESPONS TERMAL BATERAI LITHIUM-ION
## Tugas Kelompok Metode Numerik – Kelompok 5

### 1. Identitas Kelompok

**Universitas:** Universitas Esa Unggul  
**Mata Kuliah:** Metode Numerik  
**Kelompok:** 5

**Anggota Kelompok:**
1. Irfan Kamal Saputra
2. Rizky Alamsyah Tanjung
3. Habiby
4. Revangga Dwi Surya Kharisma Putra

### 2. Deskripsi Proyek

Proyek ini membahas simulasi respons termal pada baterai lithium-ion untuk menganalisis perubahan suhu terhadap waktu selama proses pemanasan.

Simulasi dilakukan menggunakan model matematika perpindahan panas dengan pendekatan metode numerik dan solusi analitik.

### 3. Tujuan Proyek

- Memahami perubahan suhu baterai terhadap waktu.
- Menerapkan metode numerik dalam penyelesaian persamaan diferensial.
- Membandingkan hasil metode Euler dan Runge-Kutta Orde 4 (RK4).
- Menggunakan metode Bisection untuk mencari waktu ketika suhu mencapai target 40°C.
- Membandingkan hasil numerik dengan solusi analitik.

### 4. Metode yang Digunakan

1. Metode Regresi Nonlinear
2. Metode Euler
3. Metode Runge-Kutta Orde 4 (RK4)
4. Metode Bisection
5. Solusi Analitik

### 5. Hasil Simulasi

Hasil simulasi selama 600 detik:

| Metode | Suhu Akhir |
|---|---:|
| Euler | 42,6892°C |
| RK4 | 42,6803°C |
| Analitik | 42,6803°C |

Hasil metode Bisection menunjukkan bahwa suhu mencapai target 40°C pada sekitar 384,9839 detik.

### 6. Teknologi yang Digunakan

- Python
- Google Colab
- NumPy
- Matplotlib
- SciPy

### 7. Struktur Repository

```text
kelompok-5-metode-numerik/
│
├── README.md
│
└── Simulasi_Termal_Baterai_Kelompok_5.ipynb
```

### 8. Cara Menjalankan Program

1. Buka file notebook `.ipynb`.
2. Pilih Open in Google Colab.
3. Jalankan seluruh cell secara berurutan.
4. Amati hasil perhitungan dan grafik simulasi.

### 9. Kesimpulan

Berdasarkan simulasi, metode RK4 menghasilkan nilai suhu akhir yang lebih dekat dengan solusi analitik dibandingkan metode Euler. Metode Bisection juga berhasil memperkirakan waktu pencapaian suhu target 40°C.

**Catatan:** Data yang digunakan dalam proyek ini merupakan data ilustrasi untuk simulasi komputasi, bukan hasil pengukuran langsung pada baterai fisik.

---

**Kelompok 5 – Metode Numerik**  
Universitas Esa Unggul
