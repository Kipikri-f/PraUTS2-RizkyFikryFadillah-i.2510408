# Praktikum Pra UTS — Java OOP (Sesi 2)

Repositori ini berisi kode Java hasil praktikum Pra UTS sesi kedua, mata kuliah Pemrograman Berorientasi Objek (OOP). Materi mencakup lanjutan konsep OOP: polimorfisme lanjut, method overriding, method overloading, dan abstraksi (abstract class).

---

## Struktur Folder

```
PraUTS2/
├── G2T2/               → Tugas 2    : Class Matematika dengan Parameter
├── G3T3/               → Tugas 3    : Class MobilLengkap
├── G4P7/               → Praktik 7  : Polimorfisme
├── H1Overriding/       → Tugas H1   : Method Overriding
├── H2Overloading/      → Tugas H2   : Method Overloading
├── I1TugasAbstraksi/   → Tugas I1   : Abstract Class — MakhlukHidup
└── I2TugasAbstraksi2/  → Tugas I2   : Abstract Class — Kendaraan
```

---

## Daftar Praktikum

### G2T2 — Tugas 2: Class Matematika dengan Parameter

**File:** `Matematika.java`, `MatematikaBeraksi.java` | **Package:** `Pra2.G2T2`

Class `Matematika` menyediakan empat method operasi aritmatika, masing-masing menerima dua parameter: `pertambahan`, `pengurangan`, `perkalian`, dan `pembagian`. Method `pembagian` menggunakan return type `double` dengan explicit cast `(double)` untuk menghindari truncation hasil pembagian integer.

**Konsep:** Parameter Method, Return Value, Type Casting, Tipe Data `double`

**Output:**
```
Pertambahan: 40
Pengurangan: 5
Perkalian: 200
Pembagian: 10.5
```

---

### G3T3 — Tugas 3: Class MobilLengkap

**File:** `MobilLengkap.java`, `MobilLengkapBeraksi.java` | **Package:** `Pra2.G3T3`

Class `MobilLengkap` memodelkan perilaku mobil melalui tiga method `void` tanpa parameter: `hidupkanMobil()`, `matikanMobil()`, dan `ubahGigi()`. Mendemonstrasikan bagaimana perilaku objek dunia nyata dapat direpresentasikan sebagai method Java.

**Konsep:** Method `void`, Pemodelan Perilaku Objek, Pemanggilan Method Berurutan

**Output:**
```
Mobil dihidupkan
Gigi mobil diubah
Mobil dimatikan
```

---

### G4P7 — Praktik 7: Polimorfisme

**File:** `HewanPolimor.java` | **Package:** `Pra2.G4P7`

Implementasi ulang konsep polimorfisme menggunakan hierarki class yang sama seperti sesi 1 (F3P7). Semua class ditulis dalam satu file dengan struktur dan indentasi yang lebih rapi.

**Hierarki Class:**
```
Hewan
├── Herbivora
│   └── Kelinci
└── Karnivora
```

**Konsep:** Polimorfisme, Method Overriding, Upcasting

**Output:**
```
Suara hewan
Suara herbivora
Suara karnivora
Suara kelinci
```

---

### H1Overriding — Method Overriding dengan `@Override`

**File:** `BentukBeraksi.java` | **Package:** `Pra2.H1Overriding`

Semua class ditulis dalam satu file. Class `Bentuk` mendefinisikan method `gambar()`. Subclass `Segitiga` dan `Persegi` meng-override method tersebut menggunakan anotasi `@Override`, yang secara eksplisit menandakan bahwa method ini menggantikan versi milik parent. Variabel bertipe `Bentuk` menyimpan objek subclass — output berbeda sesuai tipe runtime.

**Konsep:** Method Overriding, Anotasi `@Override`, Polimorfisme

**Output:**
```
Menggambar bentuk
Menggambar segitiga
Menggambar persegi
```

---

### H2Overloading — Method Overloading

**File:** `Hitung.java`, `HitungBeraksi.java` | **Package:** `Pra2.H2Overloading`

Class `Hitung` mendemonstrasikan method overloading melalui tiga versi method `tambah()`: dua parameter `int`, dua parameter `double`, dan tiga parameter `int`. Compiler memilih versi yang tepat saat compile time berdasarkan jumlah dan tipe argumen yang diberikan.

**Konsep:** Method Overloading, Polimorfisme Compile-time, Method Signature

**Output:**
```
Pertambahan 2 angka (int): 8
Pertambahan 2 angka (double): 8.8
Pertambahan 3 angka (int): 6
```

---

### I1TugasAbstraksi — Tugas Abstraksi 1: MakhlukHidup

**File:** `MakhlukHidup.java`, `MakhlukHidupBeraksi.java` | **Package:** `Pra2.I1TugasAbstraksi`

`MakhlukHidup` dideklarasikan sebagai `abstract class` dengan satu abstract method `bernapas()`. Class `Manusia` dan `Hewan` masing-masing memberikan implementasi konkretnya. Karena abstract class tidak bisa diinstansiasi langsung, variabel dideklarasikan bertipe `MakhlukHidup` dan diisi objek subclass (upcasting).

**Konsep:** Abstract Class, Abstract Method, Implementasi Konkret, Upcasting

**Output:**
```
Manusia bernapas dengan paru-paru
Hewan bernapas dengan berbagai cara
```

---

### I2TugasAbstraksi2 — Tugas Abstraksi 2: Kendaraan

**File:** `Kendaraan.java`, `Mobil.java`, `Sepeda.java`, `KendaraanBeraksi.java` | **Package:** `Pra2.I2TugasAbstraksi2`

Berbeda dari I1, setiap class ditulis dalam file terpisah masing-masing. `Kendaraan` adalah abstract class dengan satu abstract method `bergerak()`. Class `Mobil` dan `Sepeda` masing-masing mengimplementasikannya. Di `KendaraanBeraksi`, variabel bertipe abstract `Kendaraan` digunakan untuk menyimpan objek konkret.

**Konsep:** Abstract Class, File Terpisah per Class, Upcasting ke Tipe Abstrak

**Output:**
```
Mobil bergerak dengan roda
Sepeda bergerak dengan pedal
```

---

## Ringkasan Konsep OOP

| Konsep | Lokasi |
|---|---|
| Parameter & Return Value | G2T2 |
| Method `void` | G3T3 |
| Polimorfisme | G4P7 |
| Method Overriding + `@Override` | H1Overriding |
| Method Overloading | H2Overloading |
| Abstract Class & Abstract Method | I1TugasAbstraksi, I2TugasAbstraksi2 |
| Upcasting ke Tipe Abstrak | I1TugasAbstraksi, I2TugasAbstraksi2 |

---

## Cara Menjalankan

Semua file menggunakan deklarasi `package`, sehingga harus dikompilasi dari **folder root** `PraUTS2/`.

**1. Compile:**
```bash
javac Pra2/G2T2/*.java
javac Pra2/G3T3/*.java
javac Pra2/G4P7/*.java
javac Pra2/H1Overriding/*.java
javac Pra2/H2Overloading/*.java
javac Pra2/I1TugasAbstraksi/*.java
javac Pra2/I2TugasAbstraksi2/*.java
```

**2. Run:**
```bash
java Pra2.G2T2.MatematikaBeraksi
java Pra2.G3T3.MobilLengkapBeraksi
java Pra2.G4P7.HewanPolimor
java Pra2.H1Overriding.BentukBeraksi
java Pra2.H2Overloading.HitungBeraksi
java Pra2.I1TugasAbstraksi.MakhlukHidupBeraksi
java Pra2.I2TugasAbstraksi2.KendaraanBeraksi
```

> Atau buka project di **NetBeans** dan jalankan file `*Beraksi.java` di masing-masing folder.

---

## Info Mata Kuliah

| Info | Detail |
|---|---|
| Mata Kuliah | Pemrograman Berorientasi Objek |
| Fakultas | FILKOM |
| Bahasa | Java |
| Tipe | Praktikum Pra UTS Sesi 2 |
