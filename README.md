# 📊 Algoritma Pengurutan & Pencarian dengan JavaScript

Materi belajar tentang algoritma **sorting** dan **searching**, lengkap dengan implementasi JavaScript dan visualisasi interaktif (`demo.html`).

Dari puluhan algoritma yang ada, hanya segelintir yang benar-benar "wajib" dipahami siswa atau developer modern — baik karena efisiensinya di dunia nyata, maupun karena logikanya melatih cara berpikir terhadap *array manipulation*.

🔗 **Coba langsung:** buka [`demo.html`](./demo.html) di browser untuk melihat setiap algoritma berjalan langkah demi langkah, lengkap dengan kode yang ter-highlight secara live.

---

## 📚 Daftar Isi

- [Algoritma Pengurutan](#-algoritma-pengurutan-sorting)
  - [Bubble Sort](#1-bubble-sort)
  - [Selection Sort](#2-selection-sort)
  - [Insertion Sort](#3-insertion-sort)
  - [Quick Sort](#4-quick-sort)
  - [Merge Sort](#5-merge-sort)
  - [Timsort — Sang Juara Dunia Nyata](#-timsort--sang-juara-dunia-nyata)
- [Algoritma Pencarian](#-algoritma-pencarian-searching)
  - [Linear Search](#1-linear-search)
  - [Binary Search](#2-binary-search)
  - [Interpolation Search](#3-interpolation-search)
  - [Hash Map Lookup](#-hash-map-lookup--sang-juara-dunia-nyata)
- [Perbandingan dengan `Array.prototype.sort()`](#️-perbandingan-dengan-arrayprototypesort)
- [Ringkasan Kompleksitas](#-ringkasan-kompleksitas)

---

## 🔢 Algoritma Pengurutan (Sorting)

### The Logic Builders
Jarang dipakai di aplikasi besar karena lambat pada data besar, tapi penting untuk memahami konsep *looping* dan manipulasi array.

#### 1. Bubble Sort
Paling intuitif: dua angka bersebelahan terus dibandingkan, yang lebih besar "naik" seperti gelembung sabun ke permukaan.

```js
function bubbleSort(arr) {
  const n = arr.length;
  for (let i = 0; i < n - 1; i++) {
    let swapped = false;
    for (let j = 0; j < n - i - 1; j++) {
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
        swapped = true;
      }
    }
    if (!swapped) break; // sudah terurut, berhenti lebih awal
  }
  return arr;
}
```

#### 2. Selection Sort
Seperti mencari barang termurah di tumpukan, lalu memindahkannya ke depan. Sangat mudah divisualisasikan.

```js
function selectionSort(arr) {
  const n = arr.length;
  for (let i = 0; i < n - 1; i++) {
    let min = i;
    for (let j = i + 1; j < n; j++) {
      if (arr[j] < arr[min]) min = j;
    }
    if (min !== i) [arr[i], arr[min]] = [arr[min], arr[i]];
  }
  return arr;
}
```

#### 3. Insertion Sort
Si **"Pemain Kartu"**: ambil satu kartu dari tumpukan, lalu sisipkan ke posisi yang tepat di antara kartu yang sudah dipegang.

```js
function insertionSort(arr) {
  for (let i = 1; i < arr.length; i++) {
    const key = arr[i];
    let j = i - 1;
    while (j >= 0 && arr[j] > key) {
      arr[j + 1] = arr[j];
      j--;
    }
    arr[j + 1] = key;
  }
  return arr;
}
```

### The Efficiency Kings
Digunakan untuk menangani ribuan hingga jutaan data di dunia nyata.

#### 4. Quick Sort
Menggunakan logika **Divide and Conquer**: memilih satu angka sebagai "pivot", lalu memisahkan elemen yang lebih kecil ke kiri dan lebih besar ke kanan.

```js
function quickSort(arr, lo = 0, hi = arr.length - 1) {
  if (lo >= hi) return arr;
  const pivot = arr[hi];
  let i = lo;
  for (let j = lo; j < hi; j++) {
    if (arr[j] < pivot) {
      [arr[i], arr[j]] = [arr[j], arr[i]];
      i++;
    }
  }
  [arr[i], arr[hi]] = [arr[hi], arr[i]];
  quickSort(arr, lo, i - 1);
  quickSort(arr, i + 1, hi);
  return arr;
}
```

#### 5. Merge Sort
Sangat stabil: array dibelah menjadi bagian-bagian kecil, diurutkan, lalu digabung kembali. Andal untuk data yang sangat besar.

```js
function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  const mid = Math.floor(arr.length / 2);
  const left = mergeSort(arr.slice(0, mid));
  const right = mergeSort(arr.slice(mid));
  return merge(left, right);
}

function merge(left, right) {
  const result = [];
  let i = 0, j = 0;
  while (i < left.length && j < right.length) {
    result.push(left[i] <= right[j] ? left[i++] : right[j++]);
  }
  return [...result, ...left.slice(i), ...right.slice(j)];
}
```

### 🏆 Timsort — Sang Juara Dunia Nyata
Ini adalah "senjata rahasia" di balik layar. JavaScript (mesin V8 di Chrome/Node), Python, dan Java menggunakan kombinasi **Merge Sort + Insertion Sort** yang disebut **Timsort**. Algoritma ini cerdas karena bisa mendeteksi jika sebagian data sudah terurut, lalu memanfaatkannya untuk mempercepat proses. Inilah algoritma di balik `Array.prototype.sort()` bawaan JavaScript.

---

## 🔍 Algoritma Pencarian (Searching)

Pencarian adalah tentang menemukan "harta karun" di dalam tumpukan data dengan cara paling efisien sesuai kondisinya.

### The Logic Builders

#### 1. Linear Search
Logikanya: mengecek elemen satu per satu dari awal sampai akhir. Seperti mencari kaos kaki warna tertentu di lemari yang berantakan — harus ditarik satu per satu sampai ketemu. Ini adalah logika di balik method bawaan seperti `.indexOf()`, `.includes()`, atau `.find()`.

```js
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) return i;
  }
  return -1;
}
```

⚠️ Lambat jika datanya jutaan, karena skenario terburuk harus mengecek setiap elemen — **O(n)**.

### The Efficiency Kings

#### 2. Binary Search
Menggunakan strategi **Divide and Conquer**. Syarat utama: data harus sudah terurut. Algoritma membelah data tepat di tengah; jika target lebih besar dari nilai tengah, sisi kiri dibuang, dan sebaliknya.

```js
function binarySearch(arr, target) {
  let lo = 0, hi = arr.length - 1;
  while (lo <= hi) {
    const mid = Math.floor((lo + hi) / 2);
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return -1;
}
```

Analoginya seperti membuka kamus atau buku telepon — bukan dari halaman 1, tapi langsung ke bagian tengah, lalu memutuskan maju atau mundur. Sangat cepat: **O(log n)** — mencari di antara 1 juta data hanya butuh maksimal ±20 langkah.

#### 3. Interpolation Search
Versi lebih "cerdas" dari Binary Search: alih-alih selalu membelah di tengah, algoritma ini **menebak** posisi berdasarkan nilai data menggunakan rumus matematika.

```js
function interpolationSearch(arr, target) {
  let lo = 0, hi = arr.length - 1;
  while (lo <= hi && target >= arr[lo] && target <= arr[hi]) {
    if (lo === hi) return arr[lo] === target ? lo : -1;
    const pos = lo + Math.floor(
      ((hi - lo) / (arr[hi] - arr[lo])) * (target - arr[lo])
    );
    if (arr[pos] === target) return pos;
    if (arr[pos] < target) lo = pos + 1;
    else hi = pos - 1;
  }
  return -1;
}
```

Analoginya seperti mencari kata "Abjad" di kamus — langsung membuka bagian paling depan, bukan tengah-tengah.

**Keunggulan:** pada data yang tersebar merata, kompleksitas rata-ratanya **O(log log n)** — jauh lebih cepat dari Binary Search. Pada 1 miliar data, Binary Search butuh ±30 langkah, sementara Interpolation Search bisa hanya 5–6 langkah.

**Kekurangan:**
- Sangat bergantung pada distribusi data — jika datanya melompat tidak merata (misal `[1, 2, 4, 8, 1000, 1000000]`), performanya bisa hancur.
- *Worst-case* bisa melambat menjadi **O(n)**, jauh lebih buruk daripada Binary Search yang konsisten di O(log n).
- Rumus per-iterasi lebih berat untuk prosesor dibanding pembagian sederhana ala Binary Search.
- Sama seperti Binary Search, data wajib terurut — dan idealnya terdistribusi secara numerik dengan pola yang konsisten.

### 🏆 Hash Map Lookup — Sang Juara Dunia Nyata
Di dunia nyata, kita sering menghindari "mencari" dengan mengubah cara menyimpan data. Alih-alih menyimpan dalam list biasa (array), data disimpan dalam bentuk `Object` atau `Map` dengan sebuah *key*, sehingga bisa diambil secara instan tanpa memutar atau membelah data.

```js
const data = { id123: { name: 'Budi' } };
// Mencari Budi: instan, tidak perlu loop
const budi = data['id123'];
```

Analoginya seperti laci berpapan nama: untuk mengambil "Kunci Mobil", langsung tarik laci berlabel "Kunci" tanpa memeriksa laci lain. Kompleksitasnya **O(1)** — instan, tak peduli seberapa banyak datanya.

---

## ⚖️ Perbandingan dengan `Array.prototype.sort()`

JavaScript sudah punya method bawaan `Array.prototype.sort()` yang di mesin V8 (Chrome/Node) diimplementasikan sebagai **Timsort** — gabungan Merge Sort dan Insertion Sort. Untuk kebutuhan produksi, **selalu gunakan method bawaan ini** alih-alih menulis ulang algoritma sendiri, karena sudah teroptimasi, diuji secara luas, dan stabil.

```js
const data = [9, 3, 7, 1, 8, 2];

// Default: urutan berdasarkan string (hasil tak terduga untuk angka!)
console.log([...data].sort());           // [1, 2, 3, 7, 8, 9] -- aman untuk 1 digit

// Untuk angka, SELALU sediakan compare function:
console.log([...data].sort((a, b) => a - b)); // ascending
console.log([...data].sort((a, b) => b - a)); // descending
```

Kapan implementasi manual (Bubble/Selection/Insertion/Quick/Merge) masih relevan?

| Situasi | Gunakan |
|---|---|
| Aplikasi produksi sehari-hari | `Array.prototype.sort()` (Timsort) |
| Belajar konsep dasar algoritma & kompleksitas | Bubble / Selection / Insertion Sort |
| Wawancara kerja / ujian struktur data | Quick Sort & Merge Sort (paham cara kerja & kompleksitasnya) |
| Sistem dengan batasan memori ekstrem (embedded) | Insertion Sort (in-place, *overhead* kecil) |
| Mengurutkan struktur data kustom (linked list dsb.) | Merge Sort (tidak butuh akses acak/*random access*) |

Benchmark sederhana untuk membandingkan kecepatan implementasi sendiri vs bawaan:

```js
const big = Array.from({ length: 5000 }, () => Math.floor(Math.random() * 10000));

console.time('Manual Quick Sort');
quickSort([...big]);
console.timeEnd('Manual Quick Sort');

console.time('Array.prototype.sort()');
[...big].sort((a, b) => a - b);
console.timeEnd('Array.prototype.sort()');
```

Pada kebanyakan mesin, `Array.prototype.sort()` akan menang karena diimplementasikan di level engine (C++ di V8), bukan ditulis ulang di level JavaScript.

---

## 📐 Ringkasan Kompleksitas

| Algoritma | Rata-rata | Worst Case | Catatan |
|---|---|---|---|
| Bubble Sort | O(n²) | O(n²) | Mudah dipahami, lambat di produksi |
| Selection Sort | O(n²) | O(n²) | Penukaran minimal (maks. n kali) |
| Insertion Sort | O(n²) | O(n²) | Cepat untuk data yang nyaris terurut |
| Quick Sort | O(n log n) | O(n²) | Tercepat secara praktik, tergantung pivot |
| Merge Sort | O(n log n) | O(n log n) | Stabil, cocok untuk data besar |
| Timsort (`Array.sort`) | O(n log n) | O(n log n) | Default JavaScript/Python/Java |
| Linear Search | O(n) | O(n) | Tidak butuh data terurut |
| Binary Search | O(log n) | O(log n) | Wajib data terurut |
| Interpolation Search | O(log log n) | O(n) | Wajib data terurut & terdistribusi merata |
| Hash Map Lookup | O(1) | O(1)* | *Bisa O(n) jika banyak collision |

---

## 🖥️ Demo Interaktif

Buka [`demo.html`](./demo.html) langsung di browser (tidak perlu server atau instalasi apa pun). Fitur:

- Visualisasi *bar chart* untuk setiap algoritma pengurutan & pencarian
- Panel kode yang ter-*highlight* baris-per-baris sesuai langkah yang berjalan
- Kontrol ukuran array, kecepatan animasi, play/pause/step
- Mode khusus untuk membandingkan Hash Map Lookup vs Linear Search secara visual

---

## 📁 Struktur Repo

```
.
├── README.md     # dokumentasi ini
└── demo.html     # visualisasi interaktif (HTML + vanilla JS, tanpa dependency)
```
