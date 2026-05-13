# Praktikum KB - Pertemuan 6
## Perceptron & Backpropagation

Folder ini isinya tugas praktikum Kecerdasan Buatan pertemuan ke-6. Di sini ada dua program utama:
- **Perceptron** buat ngerjain gerbang logika OR
- **Backpropagation** buat ngerjain gerbang logika XOR

Dua-duanya pakai representasi bipolar (1 dan -1, bukan 1 dan 0).

---

## Daftar File

| File | Isinya apa |
|---|---|
| `perceptron.py` | Class Perceptron (kode utamanya) |
| `perceptron_or.py` | Jalanin Perceptron buat masalah OR |
| `backpropagation.py` | Class Backpropagation (kode utamanya) |
| `backpropagation_xor.py` | Jalanin Backpropagation buat masalah XOR |
| `HasilPerceptron.txt` | Log hasil training Perceptron |
| `hasilBackpropagation.txt` | Log hasil training Backpropagation |

---

## Perceptron (Gerbang OR)

### Apa itu Perceptron?

Perceptron itu jaringan saraf tiruan yang paling simpel, cuma punya satu layer. Cocok buat masalah yang datanya bisa dipisah pakai garis lurus (linearly separable), kayak gerbang OR.

### Gimana cara kerjanya (`perceptron.py`)

1. **Awalnya** semua bobot dan bias diset 0
2. **Tiap epoch**, program ngecek satu-satu data input:
   - Hitung `y_in = input × bobot + bias`
   - Kalau `y_in >= 0` hasilnya 1, kalau kurang dari 0 hasilnya -1
   - Hitung error = target - prediksi
   - Kalau ada error, update bobot dan bias pakai rumus:
     - `bobot baru = bobot lama + learning_rate × error × input`
     - `bias baru = bias lama + learning_rate × error`
3. **Berhenti** kalau SSE (Sum Square Error) udah 0 atau udah sampai epoch maksimum
4. Tiap epoch juga nampilin **grafik decision boundary** biar keliatan gimana garis pemisahnya berubah

### Data yang dipakai (`perceptron_or.py`)

Tabel kebenaran OR (bipolar):

| X1 | X2 | Target |
|:---:|:---:|:---:|
| 1 | 1 | 1 |
| 1 | -1 | 1 |
| -1 | 1 | 1 |
| -1 | -1 | -1 |

Setting: learning rate = 0.1, max epoch = 10

### Hasilnya

Dari file `HasilPerceptron.txt`, Perceptron cuma butuh **3 epoch** buat dapet SSE = 0. Bobot akhirnya `[0.2, 0.2]` dan bias `0.2`. Cepet banget karena OR emang gampang dipisah pakai garis lurus.

---

## Backpropagation (Gerbang XOR)

### Kenapa perlu Backpropagation?

Gerbang XOR itu nggak bisa diselesaiin pakai Perceptron biasa karena datanya nggak bisa dipisah pakai satu garis lurus aja. Makanya butuh jaringan yang lebih kompleks, yaitu pakai **hidden layer**. Di sinilah Backpropagation berperan.

### Arsitektur jaringan

```
Input (2 neuron) → Hidden Layer (2 neuron) → Output (1 neuron)
```

Fungsi aktivasinya pakai **tanh** (sigmoid bipolar), turunannya `1 - x²`.

### Gimana cara kerjanya (`backpropagation.py`)

**Forward (maju):**
1. Input dikalikan bobot hidden layer, ditambah bias, terus diaktivasi pakai tanh
2. Hasil hidden layer dikalikan bobot output layer, ditambah bias, diaktivasi lagi pakai tanh
3. Dapat deh outputnya

**Backward (mundur):**
1. Hitung error = target - output
2. Dari error itu, hitung delta output (error × turunan aktivasi)
3. Terus error-nya dipropagasi balik ke hidden layer
4. Update semua bobot dan bias dari output layer sampai hidden layer

Jadi intinya: maju dulu buat dapet prediksi, terus mundur buat benerin bobot berdasarkan error-nya.

Bobot awalnya **digenerate random**, beda sama Perceptron yang mulai dari 0.

### Data yang dipakai (`backpropagation_xor.py`)

Tabel kebenaran XOR (bipolar):

| X1 | X2 | Target |
|:---:|:---:|:---:|
| 1 | 1 | -1 |
| 1 | -1 | 1 |
| -1 | 1 | 1 |
| -1 | -1 | -1 |

Setting: learning rate = 0.3, max epoch = 1000, target error = 0.001

---

## Cara Jalanin

Install dulu library yang dibutuhin (kalau belum):

```bash
pip install numpy matplotlib
```

Jalanin Perceptron:
```bash
python perceptron_or.py
```

Jalanin Backpropagation:
```bash
python backpropagation_xor.py
```

Nanti hasilnya otomatis kesimpan di file `.txt` dan grafik bakal muncul di layar.

---

## Bedanya Perceptron sama Backpropagation

| | Perceptron | Backpropagation |
|---|---|---|
| Layer | Cuma 1 | Ada hidden layer |
| Aktivasi | Step function (1 atau -1) | tanh |
| Bobot awal | Mulai dari 0 | Random |
| Cara update | Langsung dari error | Pakai gradient (chain rule) |
| Cocok buat | Masalah simpel (OR) | Masalah kompleks (XOR) |
| Kecepatan | Cepet (3 epoch) | Lebih lama (bisa sampai 1000 epoch) |

---

## Library

- **NumPy** — buat operasi matriks dan hitung-hitungan angka
- **Matplotlib** — buat nampilin grafik (decision boundary & error)
