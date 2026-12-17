# Praktikum Pertemuan 14 – Optimasi Database dengan Index dan EXPLAIN

## Deskripsi
Praktikum Pertemuan 14 membahas penggunaan indeks (Index) pada database MariaDB untuk membantu mengoptimalkan proses pencarian data. Praktikum dilakukan menggunakan database `akademik_p10`.

## Tujuan Praktikum
1. Memeriksa indeks yang terdapat pada tabel database.
2. Memahami penggunaan perintah `EXPLAIN`.
3. Menambahkan indeks pada tabel mahasiswa.
4. Memeriksa perubahan indeks setelah ditambahkan.
5. Mengecek hasil query dan laporan database.

## Tools yang Digunakan
- XAMPP
- MariaDB
- Command Prompt (CMD)
- GitHub

## Langkah-Langkah Praktikum

### 1. Memilih Database
```sql
USE akademik_p10;
```

### 2. Memeriksa Tabel
```sql
SHOW TABLES;
```

### 3. Memeriksa Struktur Tabel
```sql
DESCRIBE mahasiswa;
```

### 4. Memeriksa Indeks
```sql
SHOW INDEX FROM mahasiswa;
```

### 5. Menggunakan EXPLAIN
```sql
EXPLAIN SELECT * FROM mahasiswa;
```

### 6. Menambahkan Indeks
```sql
CREATE INDEX idx_nama_mahasiswa
ON mahasiswa(nama_mahasiswa);
```

### 7. Memeriksa Indeks Setelah Ditambahkan
```sql
SHOW INDEX FROM mahasiswa;
```

### 8. Menguji EXPLAIN Setelah Penambahan Indeks
```sql
EXPLAIN SELECT *
FROM mahasiswa
WHERE nama_mahasiswa = 'Andi';
```

### 9. Mengecek Data Mahasiswa
```sql
SELECT * FROM mahasiswa;
```

### 10. Mengecek Jumlah Mahasiswa
```sql
SELECT COUNT(*) AS total_mahasiswa
FROM mahasiswa;
```

## Hasil Praktikum
- Berhasil memeriksa indeks pada tabel mahasiswa.
- Berhasil menggunakan perintah EXPLAIN.
- Berhasil menambahkan indeks `idx_nama_mahasiswa` pada kolom `nama_mahasiswa`.
- Berhasil memeriksa kembali indeks yang telah dibuat.
- Berhasil menampilkan data dan menghitung jumlah mahasiswa.

## Kesimpulan
Berdasarkan praktikum yang dilakukan, indeks dapat membantu proses pencarian data pada database. Perintah EXPLAIN digunakan untuk melihat rencana eksekusi query sehingga penggunaan indeks dapat diperiksa.

## File Pengumpulan
- `akademik_p10.sql` – File database dan query praktikum.
- Video Praktikum (Google Drive): [https://drive.google.com/drive/folders/16gqkFVcbkWDID-vs0IGdPkqBgGY6ilxh?usp=sharing]

---
**Mata Kuliah:** Praktikum Basis Data  
**Pertemuan:** 14  
**Database:** akademik_p10
